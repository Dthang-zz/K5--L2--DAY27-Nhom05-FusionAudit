# Báo cáo cá nhân — Tạ Đức Thắng (2A202603163)

## 1. Thông tin thành viên

- Họ tên: Tạ Đức Thắng
- MSSV: 2A202603163
- Email: (bổ sung nếu LMS yêu cầu)
- Bí danh & vai trò trong nhóm: `P1` — làm cá nhân, kiêm đủ 5 vai (Trưởng guideline, Người chạy lệnh, Trưởng nhật ký, Trưởng QC, Điều phối)

## 2. Phần việc phụ trách và đóng góp cụ thể

- Ngưỡng đã đề xuất và con số làm căn cứ:
  - `calib_deg: 0.5` (tiêu chí lô, giữ nguyên), `calib_min_frames: 3` (nhiễu đơn lẻ ở `seq02` chỉ xuất hiện 1 frame `f1 cam03/cam05: 4.5 / 4.3 px`).
  - `moving_px: 6.0` (cam sạch tối đa `4.5 px`, trong khi `seq03 cam05 f0–9` đạt `6.3–13.8 px`).
  - `size_cv: 0.05` (38/41 track bằng `0.0`, ID swap `0.021`, `seq01` track `3` là `0.1111`).
  - `yaw_jump_deg: 120` (40/41 track `0°`, `seq03` track `2` là `180°`).
  - `v_max_car_ms: 50` (tốc độ thường tối đa `14.1 m/s`, ID swap `seq03` là `84.5 / 84.4 m/s`).
  - `no_support_frames: 3` (40/41 track luôn ≥ `336` điểm LiDAR, `seq04` track `90` có `0` điểm suốt 8 frame).
- Một cờ đã xem trên CVAT (seq / frame / track / camera, đúng hay sai, vì sao):
  - `sequence_01` / frame `8` / track `7` / `cam03` (`calib_step`): **đúng**. Sau khi phóng to và so với f7 thấy hộp `t7` nhảy lệch sang trái (số liệu `-23.6 px`, trùng với `calib_log.json` xoay `0.9°` từ f8).
  - `sequence_04` / frame `6` / track `90` (hiển thị `#11` trong CVAT) / `cam05` (`no_support`): **đúng**, hộp ma ở rìa ngoài không có xe thật và `0` điểm LiDAR.
- Một lần đổi ý khi thấy số liệu mới:
  - Ban đầu nhìn khung thu nhỏ ở `sequence_01 cam03` f8/f12, mình đánh giá `t4` và `t7` "khớp". Sau khi đối chiếu sai số góc `0.9°` (~`19–24 px`, chỉ ~1% chiều rộng ảnh `1920 px`) và phóng to chuyển `f7 ↔ f8`, mình xác nhận `t7` lệch sang trái rõ rệt → đổi từ "khớp" sang xác nhận lỗi `calib_step`.
  - Tương tự, ở `sequence_03 cam05`, cờ `moving_only` chỉ báo `f0–9`, nhưng xem lại bảng residual thấy `t10` (> `108 px`) và `t8` (> `118 px`) đã vượt `match_gate_px = 120 px` từ f5/f16 nên quyết định Rework toàn đoạn `f0–19` thay vì chỉ `f0–9`.
- Dấu hiệu tin nhất để phân biệt calibration và đồng bộ:
  - So sánh độ lệch trung vị giữa **xe đỗ** và **xe chạy** trên cùng camera và cùng khoảng frame: lỗi calibration làm **cả xe đỗ và xe chạy lệch giống nhau** (`seq01 cam03 f8–19`: `18.7 vs 20.5 px`; `seq05 cam01 f12–19`: `13.4 vs 12.4 px`), còn lỗi đồng bộ làm **xe đỗ khớp nhưng xe chạy lệch mạnh theo tốc độ** (`seq03 cam05 f0–9`: `1.9 vs 12.5 px`, chênh `10.6 px`).

## 3. Bằng chứng

- Các tệp đã phụ trách trong `ket-qua/`: `track_health_01..04.csv`, `thresholds.yaml`, `flags_01..04.csv`, `audit_log.csv` (`15/30` lượt), `check_report.md`, `flags_holdout.csv` (chạy 1 lần sau tag `lock-d27`), `qc6.csv` (15 dòng), `decision.md`, `present.pdf` (5 slide).
- Mốc Git đã khóa: commit `b121280`, tag `lock-d27` (đã push lên GitHub trước khi giải nén `sequence_05`).
- Sử dụng AI theo `RULES.md`: AI chỉ phân tích số liệu JSON/PCD và mã nguồn khi coach cho phép, không đưa ảnh camera vào AI; 15 lượt mở ảnh đều do mình tự kiểm trực tiếp trên CVAT `v2.85.0` (Task 107, 108, 109, 110).

## 4. Exit ticket (3 câu)

1. **Xe đỗ khớp ảnh nhưng xe chạy lệch 10 px. Lỗi nhiều khả năng ở đâu, mã nguyên nhân gì?**
   - Trả lời: Nhiều khả năng là **lỗi đồng bộ thời gian (time-sync)** giữa camera và LiDAR/nhãn 3D (chữ ký `moving_only`, tương tự `sequence_03 cam05` trong bài lab có xe đỗ `1.9 px` nhưng xe chạy `12.5 px`), vì vật đứng yên không đổi vị trí theo độ trễ thời gian còn xe càng nhanh càng trượt xa. Mã nguyên nhân chấp nhận: **`SNS`** (cảm biến/đồng bộ) hoặc **`PRC`** (quy trình xử lý dữ liệu/timestamp).
2. **Vì sao phải khóa ngưỡng trước khi chạy sequence 05?**
   - Trả lời: Để ngăn việc **chỉnh ngưỡng theo đáp án trên tập kiểm tra (overfitting / data leakage)** và đo trung thực khả năng tổng quát hóa của bộ ngưỡng đã chọn trên `sequence_01..04`. Khóa bằng tag `lock-d27` trước khi giải nén `sequence_05` chứng minh các cờ trên hold-out (`3/3` đúng) đến từ bộ tiêu chí khách quan, không phải sửa tay sau khi thấy lỗi.
3. **Cờ `implied_speed` báo 80 m/s ở một xe con. Hai nguyên nhân có thể, và một lượt mở ảnh để phân biệt.**
   - Trả lời: Hai nguyên nhân phổ biến là (a) **hoán đổi track ID (ID swap)** giữa hai xe ở gần nhau (như cặp `t4`/`t6` ở `sequence_03` đạt `84.5 m/s` hoặc `t3`/`t8` ở `sequence_05` đạt `94.6 m/s`), và (b) **box bị kéo/lệch vị trí hoặc nhảy tâm đột ngột do gán nhãn sai / box ma** (một xe bị đặt sai vị trí trong 1 frame rồi quay về). **Một lượt mở ảnh để phân biệt:** mở camera nhìn rõ xe đó ngay tại frame sau bước nhảy (`f_to`, lật qua lại với `f_from` — xem lại cùng ảnh không tốn thêm lượt): nếu thấy **2 `track_id` đổi chỗ trên 2 xe thật nằm đúng điểm LiDAR** thì là ID swap; nếu chỉ có **1 hộp bay khỏi thân xe hoặc biến mất/dựng lại lệch hẳn cụm điểm LiDAR** thì là lỗi vẽ box đơn lẻ.
