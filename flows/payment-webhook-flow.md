# Luồng Nghiệp Vụ Webhook Thanh Toán PayOS (Payment Webhook Flow)

Tài liệu này mô tả chi tiết quy trình xử lý Webhook tự động từ cổng thanh toán PayOS để cập nhật trạng thái thanh toán và đơn hàng.

## 1. Tổng quan
Khi Khách hàng thực hiện thanh toán online qua link PayOS thành công (hoặc thất bại), PayOS sẽ gửi một HTTP POST request (Webhook) về phía Backend tại endpoint `/api/v1/payments/webhook`. Backend cần xác thực thông tin, áp dụng cơ chế chống trùng lặp (Idempotency) ở cấp độ giao dịch và cấp độ đơn hàng, sau đó cập nhật trạng thái đơn hàng tương ứng.

---

## 2. Sơ đồ xử lý Webhook (Linear Flowchart)

```mermaid
flowchart LR
    Webhook[Receive PayOS Webhook] --> Verify[Verify Signature]
    Verify --> Idempotency[Check Idempotency & Lock in Redis]
    Idempotency --> Query[Query Order from MongoDB]
    Query --> Update[Update Status to CONFIRMED / CANCELLED]
    Update --> SaveTxn[Save Payment Transaction]
    SaveTxn --> Unlock[Unlock Order & Return 200 OK]
```

---

## 3. Các bước xử lý chi tiết

### Bước 1: Xác thực chữ ký Webhook (Signature Verification)
- Khi nhận được request payload từ PayOS, hệ thống sử dụng khoá bí mật `PAYOS_WEBHOOK_URL` cấu hình trong môi trường để xác thực tính toàn vẹn của dữ liệu bằng thuật toán mã hóa HMAC-SHA512 (`payosService.verifyWebhookData`).
- Nếu chữ ký không trùng khớp, hệ thống bỏ qua và ghi log cảnh báo (`Invalid PayOS webhook signature`).

### Bước 2: Chống trùng lặp Giao dịch (Transaction Idempotency)
- PayOS cung cấp một mã giao dịch duy nhất trong trường `reference`.
- Backend sử dụng Redis để lưu trữ mã này thông qua lệnh `SET payos:txn:<reference> "1" EX 2592000 NX` (thời gian hết hạn là 30 ngày).
- Nếu lệnh Redis trả về `null` (key đã tồn tại), hệ thống xác định đây là sự kiện gửi lặp (webhook replay) từ PayOS, lập tức trả về `200 OK` mà không xử lý tiếp để tránh lặp nghiệp vụ.

### Bước 3: Khóa phân tán xử lý Đơn hàng (Order Lock)
- Để tránh trường hợp hai webhook hoặc một webhook và một request từ client cùng cập nhật một đơn hàng tại một thời điểm, hệ thống thiết lập khóa lock bằng Redis: `SET lock:order:<orderCode> "1" EX 10 NX` (hạn dùng 10 giây).
- Nếu không lấy được khóa, hệ thống bỏ qua và không trả về lỗi (trả về 200) để PayOS tự động thực hiện retry lại sau. Khóa này sẽ được giải phóng ở khối `finally` sau khi hoàn thành xử lý đơn hàng.

### Bước 4: Kiểm tra trạng thái và cập nhật đơn hàng trong Database
- Hệ thống truy vấn thông tin đơn hàng dựa trên `orderCode` nhận được.
- Đơn hàng chỉ được xử lý cập nhật trạng thái nếu trạng thái hiện tại là `PENDING_PAYMENT`. Nếu đơn hàng đã ở trạng thái khác (ví dụ: đã được cập nhật trước đó), hệ thống sẽ bỏ qua bước này.
- **Trường hợp thanh toán thành công (`code === '00'`)**:
  - Cập nhật trạng thái đơn hàng (`status`) sang `CONFIRMED`.
  - Cập nhật trạng thái thanh toán (`payment_status`) sang `PAID`.
  - Gửi email xác nhận đặt lịch thành công (`sendOrderConfirmationEmail`).
- **Trường hợp thanh toán thất bại**:
  - Cập nhật trạng thái đơn hàng (`status`) sang `CANCELLED`.
  - Ghi nhận lý do hủy đơn: `"Payment failed"`.
  - Nếu đơn hàng có sử dụng voucher (`voucher_id`), hệ thống sẽ gọi `voucherService.refund` để chuyển voucher về lại trạng thái `UNUSED`, cho phép khách hàng sử dụng lại cho đơn sau.

### Bước 5: Ghi nhận lịch sử giao dịch (Payment Transaction Ledger)
- Sau khi xử lý trạng thái đơn hàng, hệ thống lưu toàn bộ thông tin thanh toán gốc từ PayOS vào bảng `payment_transactions` để phục vụ công tác đối soát.
- Các thông tin lưu giữ gồm: `orderId`, `orderCode`, `amount`, `status` (mô tả hoặc mã kết quả), `payosTransactionId` (chính là `reference`), `transactionDatetime` và toàn bộ `rawData` dưới dạng JSON.
- Bộ lọc bắt lỗi trùng khóa (Duplicate Key Error - mã lỗi Mongo `E11000`) trên index `payosTransactionId` được triển khai để tránh lỗi làm crash app nếu có sự cố lưu lặp bản ghi.

---

## 4. Các Model dữ liệu liên quan
- [Order](file:///f:/WDP/backend/src/modules/order/order.model.ts) (`orders` collection): Cập nhật trạng thái và trạng thái thanh toán.
- [PaymentTransaction](file:///f:/WDP/backend/src/modules/order/payment-transaction.model.ts) (`payment_transactions` collection): Lưu thông tin nhật ký giao dịch từ PayOS.
- [Voucher](file:///f:/WDP/backend/src/modules/voucher/voucher.model.ts) (`vouchers` collection): Thực hiện hoàn trả voucher nếu thanh toán thất bại.
