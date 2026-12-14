# Báo cáo nhóm · Day 27

## 1. Thông tin nhóm

- Tên nhóm: Nhom05 (học viên làm cá nhân)
- Nhánh thực hiện: A (Cơ bản — chỉ chỉnh/khóa ngưỡng trong `thresholds.yaml`)
- Danh sách thành viên, MSSV và phân công vai: xem [TEAM.md](../../TEAM.md) (`Tạ Đức Thắng`, MSSV `2A202603163`, bí danh `P1`)

## 2. Tóm tắt ngưỡng và kết quả kiểm định

- Bảng ngưỡng đã khóa tại tag `lock-d27` (commit `b121280`): xem `ket-qua/thresholds.yaml` (`calib_deg: 0.5` giữ nguyên, `calib_min_frames: 3`, `moving_px: 6.0`, `moving_speed_ms: 1.0`, `size_cv: 0.05`, `yaw_jump_deg: 120`, `v_max_car_ms: 50`, `no_support_frames: 3`).
- Bảng đúng/sai bộ kiểm tra và tách calibration vs đồng bộ: xem `ket-qua/check_report.md` — trên `sequence_01..04` bắt **8 cờ**, xác nhận **8/8 đúng**, `sequence_02` sạch **0 cờ**.
- Quỹ lượt mở ảnh đã dùng: **`15 / 30` lượt** (`11` lượt trên `sequence_01, 03, 04` trước tag `lock-d27`, `4` lượt trên `sequence_05` sau tag `lock-d27`; tối đa 2 lượt/track, tối đa 5 lượt/sequence; chi tiết trong `ket-qua/audit_log.csv`).
- Quy định AI (`RULES.md`): AI chỉ phân tích số liệu JSON/PCD và mã nguồn khi được coach cho phép, không đưa ảnh camera vào AI; toàn bộ 15 lượt kiểm trực quan đều do học viên tự mở trên CVAT local `v2.85.0` (Task 107, 108, 109, 110).

## 3. Kết quả sequence kiểm tra (sequence 05)

Tóm tắt cờ phát hiện trong `ket-qua/flags_holdout.csv` (chạy đúng 1 lần sau tag `lock-d27`, không sửa ngưỡng):

- `calib_step` trên `cam01` f12–19 (`0.75 deg`): xác nhận `yes/yes` (`calib_log.json` xoay `0.7°` từ f12; xe đỗ `13.4 px`, xe chạy `12.4 px`, chênh `-1.0 px`; trên CVAT Task 110 cả `t2` và `t8` nhảy lệch sang trái giữa f11→f12).
- `implied_speed` trên track `3` f14–15 (`95 m/s`): xác nhận `yes/yes` (nhảy từ xe đỗ sang xe đang chạy của `t8`).
- `implied_speed` trên track `8` f14–15 (`91 m/s`): xác nhận `yes/yes` (nhảy ngược từ xe đang chạy về xe đỗ của `t3`).
- Tổng hold-out: **3/3 đúng**; `cam03` và `cam05` sạch (`moving-static` `0.3` và `-0.1 px`, không xoay).

## 4. Quyết định bàn giao và điều kiện

Tổng hợp quyết định theo đơn vị nhỏ nhất (chi tiết trong `ket-qua/qc6.csv` và `ket-qua/decision.md`):

- **Release (12 camera sạch):** `seq01 cam01/cam05`, `seq02 cam01/03/05` (sạch toàn bộ 10 track), `seq03 cam01/cam03`, `seq04 cam01/03/05`, `seq05 cam03/cam05`.
- **Rework camera (3 camera):** `seq01 cam03` f8–19 (`SNS`), `seq03 cam05` f0–19 (`SNS`/`PRC` — đồng bộ thời gian), `seq05 cam01` f12–19 (`SNS`).
- **Rework nhãn 3D theo từng track (6 hạng mục):** `seq01` track `3` f10–19 (`LBL`, size drift), `seq03` track `2` f6–9 (`LBL`, yaw flip), `seq03` track `4 & 6` f12–19 (`LBL`, ID swap), `seq04` track `5` f0–19 (`LBL`, oversized `9.50 m`), `seq04` track `90` f4–11 (`LBL`/`MDL`, ghost 0 điểm), `seq05` track `3 & 8` f15–19 (`LBL`, ID swap).
- **Hold:** 0 (đã kiểm đủ cả số liệu lẫn trực quan trên CVAT).

## 5. Tổng hợp đóng góp và phần nâng cao (nếu có)

- Chi tiết đóng góp cá nhân và Exit ticket nằm trong [report/team/2A202603163_TaDucThang.md](2A202603163_TaDucThang.md).
- Không thực hiện phần cộng điểm Xưởng tính năng CVAT.
