# Luồng Nghiệp Vụ Tích Điểm và Hạng Thành Viên (Loyalty & Tier Engine Flow)

Tài liệu này mô tả chi tiết cơ chế hoạt động của Loyalty Engine, bao gồm luồng tích lũy điểm khi rửa xe xong, luồng phạt điểm khi no-show, cơ chế tặng voucher tự động và luồng tính toán lại phân hạng thành viên (Tier).

## 1. Tổng quan
Loyalty Engine được xây dựng để gia tăng lòng trung thành của khách hàng. Hệ thống tích lũy điểm dựa trên giá trị thanh toán thực tế của đơn hàng, tự động nâng/hạ hạng thành viên dựa trên tổng số điểm hiện có và tự động tặng mã giảm giá dịch vụ sau mỗi 10 lượt rửa xe đạt chuẩn chi tiêu tối thiểu.

---

## 2. Sơ đồ xử lý tích điểm & xét hạng (Linear Flowchart)

```mermaid
flowchart LR
    Paid[Order Completed & Paid] --> CalcPoints[Calculate Earned Points]
    CalcPoints --> SaveLedger[Update Balance & Log Transaction]
    SaveLedger --> CheckVoucher{Check if 10 washes met?}
    CheckVoucher -- Yes --> GrantVoucher[Grant Free Wash Voucher]
    CheckVoucher -- No --> RecomputeTier[Recompute & Update Tier Config]
    GrantVoucher --> RecomputeTier
```

---

## 3. Các bước xử lý chi tiết

### 3.1 Luồng Tích lũy Điểm (`applyOrderCompleted`)
Khi đơn hàng hoàn thành, hệ thống sẽ thực hiện các bước sau:
1. **Tính điểm tích lũy**:
   - Hệ thống dựa trên số tiền thực trả (`amount`) của đơn hàng và tỷ lệ tích điểm cấu hình ở Tier hiện tại của khách hàng (`points_per_1000_vnd`).
   - Công thức:
     $$\text{earnedPoints} = \left\lfloor \frac{\text{amountVnd}}{1000} \right\rfloor \times \text{Tier.points\_per\_1000\_vnd}$$
2. **Cập nhật số dư**:
   - Tăng số dư điểm (`points_balance`) của khách hàng thêm `earnedPoints`.
   - Tăng tổng số lần rửa xe thành công (`total_successful_washes`) thêm 1.
3. **Ghi nhật ký lịch sử**:
   - Lưu một bản ghi lịch sử giao dịch điểm (`LoyaltyTransaction`) loại `EARN_COMPLETED` để theo dõi dòng tiền điểm.

### 3.2 Cơ chế thưởng Voucher Rửa xe Miễn phí (Voucher Giveaway Economy)
Để khuyến khích khách hàng quay lại, hệ thống áp dụng cơ chế tặng voucher sau mỗi 10 lượt rửa xe đạt chuẩn:
- **Điều kiện lượt rửa hợp lệ (`isValidWash`)**:
  - Dịch vụ thực hiện phải được cấu hình cho phép tích lũy tặng voucher (`is_voucher_eligible = true`).
  - Số tiền thanh toán thực tế của đơn hàng phải lớn hơn hoặc bằng mức tối thiểu: `MIN_VALID_WASH_VND = 40,000 VND`.
- **Cộng dồn bộ đếm**:
  - Nếu hợp lệ, tăng `successful_washes_toward_voucher` lên 1 và cộng dồn số tiền chi tiêu thực tế vào `spend_toward_voucher`.
- **Cấp tặng Voucher**:
  - Khi `successful_washes_toward_voucher` đạt mốc 10 lần (`WASHES_PER_FREE_VOUCHER`):
    - Tính toán giá trị giảm giá tối đa (discount cap) của voucher bằng 5% tổng chi tiêu tích lũy của 10 lần rửa đó:
      $$\text{tempCap} = \text{round}(\text{spend\_toward\_voucher} \times 0.05)$$
      $$\text{discountCap} = \min(\max(\text{tempCap}, 20,000 \text{ VND}), 100,000 \text{ VND})$$
      *(Giá trị voucher tối thiểu là 20,000 VND và tối đa là 100,000 VND)*
    - Cấp một voucher rửa xe miễn phí (`grantFreeWash`) cho khách hàng.
    - Trừ bộ đếm đi 10 lượt rửa và reset số tiền chi tiêu tích lũy về 0.
    - Lưu giao dịch nhật ký điểm loại `VOUCHER_GRANTED` (với số điểm thay đổi là 0).

### 3.3 Luồng Phạt No-Show (`applyOrderNoShow`)
Trường hợp khách hàng đã xác nhận đơn nhưng không đến rửa xe quá giờ hẹn, hệ thống sẽ thực hiện phạt điểm:
- Khấu trừ một lượng điểm cố định cấu hình trong hệ thống: `NO_SHOW_PENALTY_POINTS = 50` điểm.
- Số dư điểm sau khi trừ được giới hạn tối thiểu là 0 (không để điểm âm).
- Ghi nhận giao dịch lịch sử điểm loại `DEDUCT_NO_SHOW`.
- Thực hiện tính toán lại phân hạng thành viên (khách hàng có thể bị hạ hạng ngay lập tức nếu số điểm bị tụt xuống dưới ngưỡng của hạng hiện tại).

### 3.4 Luồng Tính toán lại Phân hạng (Dynamic Tier Recomputation)
Mỗi khi số dư điểm thay đổi (tích điểm hoặc bị phạt trừ điểm), hệ thống sẽ đánh giá lại phân hạng:
1. Lấy toàn bộ các cấu hình Tier đang hoạt động từ collection `tier_configs`, sắp xếp tăng dần theo độ ưu tiên (`priority_level`).
2. Tìm kiếm hạng Tier cao nhất mà số dư điểm hiện tại của khách hàng lớn hơn hoặc bằng điều kiện điểm tối thiểu của Tier đó:
   $$\text{points\_balance} \ge \text{Tier.min\_loyalty\_points}$$
3. Nếu hạng Tier tìm được khác với hạng Tier hiện tại:
   - Cập nhật trường `tier_config_id` mới trong tài khoản khách hàng.
   - Ghi nhận giao dịch nhật ký điểm loại `TIER_CHANGED` lưu lại hạng cũ, hạng mới và lý do thay đổi.

### 3.5 Reset Điểm Hằng Năm (Annual Reset Cron Job)
Vào thời điểm 00:00 ngày 1 tháng 1 hằng năm, hệ thống sẽ kích hoạt cron job reset:
- Đưa tất cả số dư điểm (`points_balance`) của toàn bộ khách hàng về 0.
- Reset các bộ đếm tích lũy tặng voucher (`successful_washes_toward_voucher = 0`, `spend_toward_voucher = 0`).
- Hạ cấp hạng thành viên của tất cả khách hàng về hạng mặc định thấp nhất (`NONE`).
- Lưu vết giao dịch điểm loại `ANNUAL_RESET` ghi nhận số điểm bị thu hồi và việc hạ hạng về NONE.
- Giữ nguyên số lượng tổng số lần rửa xe trọn đời (`total_successful_washes`) phục vụ cho mục đích thống kê.

---

## 4. Các Model dữ liệu liên quan
- [LoyaltyAccount](file:///f:/WDP/backend/src/modules/loyalty/loyalty-account.model.ts) (`loyalty_accounts` collection): Lưu giữ số dư điểm, hạng thành viên và các bộ đếm tích lũy voucher.
- [TierConfig](file:///f:/WDP/backend/src/modules/tier-config/tier-config.model.ts) (`tier_configs` collection): Chứa cấu hình mức điểm tối thiểu, phần trăm ưu đãi giảm giá và hệ số điểm của từng hạng (NONE, SILVER, GOLD, PLATINUM).
- [LoyaltyTransaction](file:///f:/WDP/backend/src/modules/loyalty/loyalty-transaction.model.ts) (`loyalty_transactions` collection): Nhật ký lưu trữ bất biến các giao dịch biến động điểm và thăng/hạ hạng.
- [Voucher](file:///f:/WDP/backend/src/modules/voucher/voucher.model.ts) (`vouchers` collection): Quản lý các voucher được tặng.
