# MySalary MVP 1.4

## Quy tắc tính lương
- Lương tháng mặc định: 8.000.000 VNĐ.
- Công chuẩn tự tính theo tháng: số ngày trong tháng trừ số Chủ nhật.
- Lương ngày = lương tháng / công chuẩn tháng; lương giờ = lương ngày / 8.
- Ngày thường: giờ làm cơ bản tính trong lương ngày; OT thêm ×1,5.
- Chủ nhật: toàn bộ giờ làm đã ghi nhận trong ngày ×2; có thể nhập thêm giờ tăng ca ngoài giờ làm.
- Phụ cấp cơm 20.000 VNĐ cho mỗi ngày làm đủ 8 giờ, kể cả Chủ nhật.
- Nửa ngày tính 0,5 công; về sớm trừ theo số giờ chưa làm.
- Nghỉ phép hưởng lương tính 1 công; không cộng tiền cơm.

## Dữ liệu
Lưu trên thiết bị bằng localStorage, giữ nguyên các khóa v1.3: `ms_records`, `ms_settings`, `ms_actuals`.
