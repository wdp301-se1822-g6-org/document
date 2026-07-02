# Luồng Nghiệp Vụ Hủy Lịch và Phạt No-Show (Cancellation & No-Show Flow)

Tài liệu này mô tả chi tiết hai quy trình chấm dứt đơn hàng sớm: Khách hàng chủ động hủy lịch (Cancellation) và Hệ thống tự động phạt khách hàng không đến hẹn (No-Show).

## 1. Tổng quan
Hệ thống cung cấp tính năng cho phép khách hàng hủy lịch đặt trước một khoảng thời gian quy định để bảo vệ quyền lợi của họ. Ngược lại, nếu khách hàng đặt lịch nhưng không đến đúng giờ hẹn mà không thực hiện hủy lịch, hệ thống sẽ tự động quét quá hạn bằng Cron Job, chuyển đơn hàng sang trạng thái No-Show và áp dụng hình phạt khấu trừ điểm tích lũy.

---

## 2. Sơ đồ xử lý (Linear Flowchart)

### Luồng Hủy lịch chủ động (Customer Cancellation)
```mermaid
flowchart LR
    Request[Customer Cancel Request] --> Validate[Verify Status PENDING/CONFIRMED]
    Validate --> PayOS[Cancel PayOS Payment Link]
    PayOS --> Cancel[Update Order to CANCELLED]
    Cancel --> Refund[Refund Voucher to UNUSED]
```

### Luồng Phạt No-Show tự động (Auto No-Show Cron)
```mermaid
flowchart LR
    Cron[Cron Job Sweep] --> Query[Find Expired Confirmed Orders]
    Query --> Update[Update Order to NO_SHOW]
    Update --> Loyalty[Deduct 50 Points & Recompute Tier]
    Loyalty --> Loss[Voucher forfeited]
```

---

## 3. Các bước xử lý chi tiết

### 3.1 Luồng Hủy lịch chủ động bởi Khách hàng (Customer Cancellation)
- Khách hàng gửi yêu cầu hủy qua Mobile App bằng cách gọi API `PATCH /me/orders/:id/cancel`.
- **Kiểm tra quyền hủy**: Hệ thống chỉ cho phép khách hàng tự hủy đơn khi đơn hàng đang ở trạng thái `PENDING_PAYMENT` (chờ thanh toán trực tuyến) hoặc `CONFIRMED` (đã xác nhận lịch). Nếu đơn hàng đã chuyển sang `CHECKED_IN`, `IN_PROGRESS` hoặc `COMPLETED`, hệ thống sẽ trả về lỗi `400 Bad Request`.
- **Hủy link thanh toán PayOS**: Nếu phương thức thanh toán là `ONLINE` và đơn hàng đang ở trạng thái `PENDING_PAYMENT` (tức là khách hàng chưa thanh toán thành công), hệ thống sẽ chủ động gửi yêu cầu lên PayOS để hủy link thanh toán hiện tại. Điều này ngăn việc khách hàng thực hiện chuyển tiền sau khi đơn đã hủy.
- **Hoàn trả Voucher (Voucher Refund)**:
  - Nếu đơn hàng có sử dụng voucher (`voucher_id`), hệ thống sẽ gọi `voucherService.refund`.
  - Trạng thái của voucher được chuyển về `UNUSED`, cho phép khách hàng tiếp tục sử dụng voucher này cho các đơn đặt lịch tiếp theo.

### 3.2 Luồng Quét quá hạn thanh toán Online (`expirePendingPayment`)
- Một Cron Job hệ thống sẽ quét định kỳ các đơn hàng chọn phương thức thanh toán `ONLINE` ở trạng thái `PENDING_PAYMENT` nhưng quá thời gian giới hạn thanh toán (mặc định là 15 phút từ lúc tạo đơn).
- Đối với các đơn hàng này:
  - Chuyển trạng thái đơn hàng sang `CANCELLED` với lý do `"Payment timeout"`.
  - Hủy link thanh toán trên PayOS.
  - Thực hiện hoàn trả voucher về trạng thái `UNUSED` nếu đơn hàng có áp dụng voucher.

### 3.3 Luồng Phạt No-Show tự động khi quá hẹn (`expireUnconfirmedCash`)
- Một Cron Job hệ thống (`no-show-check`) chạy định kỳ mỗi 10 phút để quét các đơn hàng thanh toán tiền mặt `CASH` có trạng thái `CONFIRMED` nhưng thời gian hẹn rửa xe (`scheduled_at`) đã trôi qua vượt quá một khoảng thời gian ân hạn (`grace window` cấu hình trong hệ thống) mà khách hàng chưa đến làm thủ tục check-in.
- Đối với từng đơn hàng quá hạn quét được:
  1. **Cập nhật trạng thái**: Chuyển trạng thái đơn hàng sang `NO_SHOW` với lý do ghi nhận `"No arrival within grace window"`.
  2. **Áp dụng hình phạt điểm tích lũy**: Gọi hàm `loyaltyService.applyOrderNoShow` để phạt khách hàng:
     - Khấu trừ `NO_SHOW_PENALTY_POINTS = 50` điểm từ số dư điểm tích lũy của khách hàng (`points_balance` được giới hạn tối thiểu là 0 điểm).
     - Ghi nhận một giao dịch biến động điểm loại `DEDUCT_NO_SHOW` trong bảng lịch sử.
     - Đánh giá lại thứ hạng (Tier) của khách hàng. Nếu số điểm sau khi phạt không còn đáp ứng mức điểm tối thiểu của thứ hạng hiện tại, khách hàng sẽ bị hạ hạng ngay lập tức.
  3. **Ràng buộc Voucher khi No-Show**:
     - **QUY TẮC QUAN TRỌNG**: Hệ thống **KHÔNG** hoàn trả voucher đã áp dụng cho đơn hàng bị phạt No-Show. Khách hàng sẽ bị mất voucher đó (như một phần của hình phạt vi phạm hẹn).

---

## 4. Các Model dữ liệu liên quan
- [Order](file:///f:/WDP/backend/src/modules/order/order.model.ts) (`orders` collection): Cập nhật trạng thái sang `CANCELLED` hoặc `NO_SHOW`.
- [LoyaltyAccount](file:///f:/WDP/backend/src/modules/loyalty/loyalty-account.model.ts) (`loyalty_accounts` collection): Cập nhật giảm số dư điểm và thay đổi thứ hạng.
- [LoyaltyTransaction](file:///f:/WDP/backend/src/modules/loyalty/loyalty-transaction.model.ts) (`loyalty_transactions` collection): Ghi nhận giao dịch phạt `DEDUCT_NO_SHOW` và thay đổi hạng.
- [Voucher](file:///f:/WDP/backend/src/modules/voucher/voucher.model.ts) (`vouchers` collection): Thực hiện hoàn trả hoặc thu hồi voucher.
