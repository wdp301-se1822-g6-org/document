# Luồng Nghiệp Vụ Rửa Xe và Giao Việc (Wash Session & WorkOrder Flow)

Tài liệu này mô tả chi tiết quy trình xử lý thực tế tại tiệm, từ khi khách hàng đưa xe đến check-in cho đến lúc rửa xong và bàn giao xe.

## 1. Tổng quan
Sau khi đơn đặt lịch được xác nhận (`CONFIRMED`), xe của khách hàng sẽ đi qua các giai đoạn rửa xe thực tế. Backend quản lý quy trình này thông qua thực thể `WorkOrder` (ca rửa xe) liên kết với đơn hàng (`Order`). Các đối tượng tương tác gồm Cashier (Tiếp tân/Thu ngân) và Washer (Thợ rửa xe).

---

## 2. Biểu đồ trạng thái (State Transitions)

### Trạng thái của Đơn hàng (Order Status)
```mermaid
stateDiagram-v2
    [*] --> CONFIRMED : Khách đặt lịch thành công
    CONFIRMED --> CHECKED_IN : Cashier Check-in (Tạo WorkOrder)
    CHECKED_IN --> IN_PROGRESS : Washer bắt đầu rửa xe
    IN_PROGRESS --> COMPLETED : Washer hoàn thành rửa (QC Đạt)
```

### Trạng thái của Phiếu rửa xe (WorkOrder Status)
```mermaid
stateDiagram-v2
    [*] --> WAITING : Khởi tạo khi Check-in
    WAITING --> ASSIGNED : Gán cho thợ rửa xe (Auto/Manual)
    ASSIGNED --> IN_PROGRESS : Thợ bắt đầu rửa xe
    IN_PROGRESS --> DONE : Thợ hoàn thành rửa xe + Upload ảnh
```

---

## 3. Sơ đồ xử lý ca rửa xe (Linear Flowchart)

```mermaid
flowchart LR
    CheckIn[Cashier Check-in] --> InspectionBefore[Inspection Before: Photo & Damage Notes]
    InspectionBefore --> WorkOrder[Create WorkOrder & Auto Assign Washer]
    WorkOrder --> StartWash[Washer Starts Washing]
    StartWash --> FinishWash[Washer Finishes Washing & Uploads QC photo]
    FinishWash --> InspectionAfter[Inspection After: Photo & Damage Notes]
    InspectionAfter --> Complete[Complete Order & Apply Loyalty points]
```

---

## 4. Các bước xử lý chi tiết

### Bước 1: Check-in tại quầy (Tạo phiếu rửa xe)
- Cashier tiếp nhận khách hàng, tra cứu mã đơn hàng.
- Tiến hành chụp ảnh hiện trạng xe (Inspection trước) nhằm mục đích phòng tránh tranh chấp hư hại. Ảnh chụp được gửi lên thông qua Cloud Storage dưới dạng danh sách liên kết.
- Gọi API tạo phiếu rửa xe:
  - Hệ thống tạo mã phiếu định dạng `WO-YYYYMMDD-XXX` dựa trên bộ đếm tự tăng Redis theo ngày.
  - Lưu bản ghi snapshot chi tiết xe (`vehicleSnapshot` gồm biển số, loại xe, màu xe) vào `WorkOrder` để tránh việc thông tin xe bị sửa đổi sau khi đã check-in.
  - Ca rửa xe ban đầu có trạng thái là `WAITING`.
  - Cập nhật trạng thái đơn hàng (`Order.status`) từ `CONFIRMED` sang `CHECKED_IN`.
  - **Quy tắc thanh toán Tiền mặt (Cash Settlement)**: Nếu đơn hàng chọn thanh toán bằng CASH và chưa thanh toán (`UNPAID`), hệ thống sẽ tự động cập nhật `payment_status` của đơn hàng sang `PAID` ngay lúc check-in (xác nhận cashier đã thu tiền mặt của khách tại quầy trước khi rửa).

### Bước 2: Phân công thợ rửa xe (Assignment Engine)
- Hệ thống cố gắng tự động gán việc (`tryAutoAssign`) cho thợ rửa xe được lên lịch phục vụ ca làm việc đó (`preferredWasherId`).
- Hoặc Cashier/Manager có thể gán thủ công một thợ rửa xe khác hoạt động trong hệ thống thông qua API `assignWasher`.
- **Quy tắc gán việc**:
  - Thợ rửa xe được gán phải đang ở trạng thái hoạt động (`is_active = true`) và có vai trò thợ rửa (`role = washer`).
  - Thợ rửa xe đó không được có bất kỳ phiếu rửa xe nào đang xử lý dở dang (trạng thái `ASSIGNED` hoặc `IN_PROGRESS`). Mỗi thợ chỉ đảm nhận duy nhất 1 xe tại 1 thời điểm.
  - Khi gán thành công, trạng thái phiếu rửa xe chuyển sang `ASSIGNED`. Hệ thống phát tín hiệu realtime qua Socket (`WASH_ASSIGNED`) để thông báo cho thợ rửa trên Web App của họ.

### Bước 3: Bắt đầu thực hiện (Washer Start)
- Washer nhấn "Bắt đầu rửa" trên Web App của mình.
- Hệ thống cập nhật:
  - Phiếu rửa xe chuyển sang `IN_PROGRESS`, ghi nhận thời gian bắt đầu `startedAt`.
  - Đơn hàng liên kết chuyển sang `IN_PROGRESS`.
  - Gửi thông báo realtime `WASH_STARTED` về thiết bị di động của khách hàng để họ cập nhật tiến độ xe đang được rửa.

### Bước 4: Hoàn thành rửa và Kiểm tra chất lượng (Washer Finish & QC)
- Washer rửa xong xe, chụp hình xe sau khi rửa (Inspection sau) để xác nhận chất lượng (QC).
- Thực hiện gọi API hoàn thành đơn rửa xe.
- **Ràng buộc ảnh QC**: Bắt buộc phải gửi lên ít nhất một tấm ảnh sau khi rửa (`checkoutPhotos`). Nếu không có, hệ thống trả về lỗi `400 Bad Request`.
- Hệ thống cập nhật:
  - Phiếu rửa xe chuyển sang trạng thái `DONE`, ghi nhận thời gian hoàn tất `finished_at`.
  - Đơn hàng liên kết chuyển sang `COMPLETED`.
  - Kích hoạt **Loyalty Hook**: Gọi `loyaltyService.applyOrderCompleted` để thực hiện tính điểm tích lũy và xét nâng hạng thành viên cho khách hàng.
  - Tự động kéo đơn hàng tiếp theo trong hàng đợi WAITING gán cho thợ vừa giải phóng (`tryPullNextForWasher`).
  - Phát tín hiệu realtime `WASH_COMPLETED` tới khách hàng và quản lý.

---

## 5. Các Model dữ liệu liên quan
- [WorkOrder](file:///f:/WDP/backend/src/modules/work-order/work-order.model.ts) (`work_orders` collection): Lưu thông tin ca rửa xe, thợ rửa, ảnh trước/sau và trạng thái.
- [Order](file:///f:/WDP/backend/src/modules/order/order.model.ts) (`orders` collection): Theo dõi trạng thái đơn hàng và thanh toán.
- [User](file:///f:/WDP/backend/src/modules/user/user.model.ts) (`users` collection): Thông tin thợ rửa xe (`washer`).
