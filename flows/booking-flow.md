# Luồng Nghiệp Vụ Đặt Lịch (Booking Flow)

Tài liệu này mô tả chi tiết luồng nghiệp vụ khi Khách hàng (Customer) thực hiện đặt lịch rửa xe thông qua Mobile App.

## 1. Tổng quan
Khách hàng lên lịch rửa xe bằng cách gửi yêu cầu đặt lịch thông qua API `POST /api/v1/me/orders`. Hệ thống backend (Express + MongoDB + Redis) sẽ kiểm tra các điều kiện ràng buộc về thời gian, thứ hạng thành viên (Tier), ca làm việc của thợ rửa xe (StaffShift), tính toán giá tiền sau chiết khấu (Golden Hour, Tier, Voucher) và tích hợp cổng thanh toán trực tuyến PayOS nếu chọn thanh toán online.

---

## 2. Sơ đồ xử lý đặt lịch (Linear Flowchart)

```mermaid
flowchart LR
    Request[Customer Request Booking] --> Vehicle[Choose Vehicle]
    Vehicle --> Service[Choose Service]
    Service --> Slot[Choose Session Slot]
    Slot --> Discount[Apply Tier & Golden Hour Discount]
    Discount --> Voucher[Apply Voucher if eligible]
    Voucher --> Payment[Choose Payment Method]
    Payment --> Create[Create Order]
    Create --> Settlement{Payment Method?}
    Settlement -- ONLINE --> PayOS[PayOS Redirect Link]
    Settlement -- CASH --> Confirm[Order Confirmed & Email Sent]
```

---

## 3. Các bước xử lý chi tiết

### Bước 1: Validate Xe và Dịch vụ (Vehicle & Service Type)
- Khách hàng có thể cung cấp `vehicleId` (xe đã lưu sẵn) hoặc gửi chi tiết xe mới qua object `vehicle` (được đăng ký inline trong luồng). Hệ thống kiểm tra chỉ được chọn một trong hai phương thức.
- Xác định giá gốc và thời gian rửa xe dự kiến thông qua bảng giá theo loại xe cấu hình trong dịch vụ (`resolvePricingCell`). Nếu dịch vụ không hỗ trợ loại xe đó, hệ thống trả về lỗi `400 Bad Request`.

### Bước 2: Kiểm tra Ràng buộc Thứ hạng (Tier) & Số lượng Booking Active
- Lấy thông tin Loyalty Account và cấu hình Tier của khách hàng.
- **Booking Window**: Thời gian hẹn (`scheduledAt`) phải nhỏ hơn giới hạn tối đa của Tier:
  $$\text{scheduledAt} \le \text{Now} + \text{Tier.booking\_window\_days} \times 24 \text{ giờ}$$
- **Max Active Bookings**: Khách hàng không được phép có số lượng đơn hàng ở trạng thái active (PENDING_PAYMENT, CONFIRMED, IN_PROGRESS) vượt quá giới hạn hệ thống (mặc định là 3).

### Bước 3: Tìm ca làm việc và kiểm tra Capacity (Capacity Model)
- Hệ thống tìm các ca làm việc của thợ rửa xe (`StaffShift` có `shift_type = washer`) bao phủ toàn bộ khoảng thời gian dự kiến thực hiện đơn hàng (từ `scheduledAt` đến `scheduledAt + estimatedMinutes`).
- **Quy tắc Concurrency**: Tại một thời điểm, một ca làm việc (một thợ) chỉ được xử lý tối đa 1 đơn hàng (concurrency limit = 1).
- Nếu không tìm được ca làm việc nào trống lịch trong khung giờ đó, hệ thống trả về lỗi `409 Conflict`.

### Bước 4: Tính toán giá và chiết khấu cộng dồn
- Hệ thống kiểm tra xem khung giờ đặt lịch có nằm trong sự kiện Khung Giờ Vàng (`GoldenHour`) hay không.
- Nếu có, phần trăm giảm giá được tính cộng dồn:
  $$\text{stackedPercent} = \text{GoldenHour.discount\_percent} + \text{Tier.discount\_percent}$$
- Phần trăm này sẽ bị giới hạn (clamp) bởi cấu hình phần trăm giảm giá tối đa trong chính sách giá (`PricingPolicy.maxStackedDiscountPercent`):
  $$\text{discountPercent} = \min(\text{stackedPercent}, \text{maxStackedDiscountPercent})$$
- Số tiền giảm giá:
  $$\text{discountAmount} = \text{originalAmount} \times \text{discountPercent}$$

### Bước 5: Áp dụng và Tiêu dùng Voucher
- Nếu khách hàng áp dụng voucher (`voucherId`), dịch vụ được chọn phải thuộc diện cho phép dùng voucher (`service.is_voucher_eligible = true`).
- Hệ thống gọi `voucherService.consumeFreeWashForOrder` để chuyển trạng thái voucher sang đã sử dụng và gán vào mã đơn hàng tạm thời.
- Số tiền giảm giá từ voucher sẽ được áp dụng sau bước chiết khấu cộng dồn, giới hạn bởi mức trần của voucher (`discount_cap_vnd`):
  $$\text{voucherDiscount} = \min(\text{originalAmount} - \text{discountAmount}, \text{voucher.discount\_cap\_vnd})$$
  $$\text{discountAmount} = \text{discountAmount} + \text{voucherDiscount}$$
- **Quy tắc thanh toán**: Nếu sau khi áp dụng các khuyến mãi, số tiền thanh toán cuối cùng bằng 0 VND, khách hàng **không được phép** chọn phương thức thanh toán ONLINE. Đơn hàng bắt buộc phải chọn thanh toán CASH (trả sau tại quầy).

### Bước 6: Khởi tạo đơn hàng & Tích hợp cổng thanh toán
- Hệ thống lưu thông tin đơn hàng vào collection `orders`.
- **Thanh toán ONLINE**:
  - Tạo mã code thanh toán duy nhất (`payosOrderCode`) dựa trên bộ đếm Redis (`seq:order:code`) kết hợp timestamp.
  - Gọi PayOS SDK để tạo link thanh toán chứa mã đơn, số tiền và thông tin dịch vụ.
  - Lưu link thanh toán vào trường `payos_checkout_url` và link ID vào `payos_payment_link_id`. Trạng thái ban đầu của đơn hàng là `PENDING_PAYMENT`.
- **Thanh toán CASH (Tiền mặt / Chuyển khoản thủ công tại quầy)**:
  - Trạng thái ban đầu của đơn hàng là `CONFIRMED`.
  - Hệ thống tự động gửi mail xác nhận thông tin đặt lịch đến email của khách hàng.

### Luồng Rollback lỗi (Transaction Safe)
- Nếu có bất kỳ lỗi nào xảy ra trong quá trình tạo đơn hàng hoặc tạo link thanh toán PayOS:
  - Rollback việc tạo xe inline (nếu có).
  - Hoàn trả trạng thái sử dụng của voucher (`voucherService.refund`).

---

## 4. Các Model dữ liệu liên quan
- [Order](file:///f:/WDP/backend/src/modules/order/order.model.ts) (`orders` collection): Lưu thông tin đặt lịch, trạng thái thanh toán và số tiền.
- [StaffShift](file:///f:/WDP/backend/src/modules/staff-shift/staff-shift.model.ts) (`staff_shifts` collection): Quản lý ca làm việc của thợ rửa xe.
- [ServiceType](file:///f:/WDP/backend/src/modules/service-type/service-type.model.ts) (`service_types` collection): Thông tin gói dịch vụ và bảng giá theo loại xe.
- [LoyaltyAccount](file:///f:/WDP/backend/src/modules/loyalty/loyalty-account.model.ts) (`loyalty_accounts` collection): Thông tin tích lũy và tier khách hàng.
