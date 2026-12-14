# Bảng đúng/sai của bộ kiểm tra · Day 27

> Trước tag `lock-d27`: **11 / 30** lượt mở ảnh trên CVAT (Task 107, 108, 109; `8/8` cờ đúng). Sau tag `lock-d27`: dùng thêm **4 lượt** xác nhận `sequence_05` (Task 110; `3/3` cờ đúng) → tổng **`15 / 30`** lượt (chi tiết trong `ket-qua/audit_log.csv` và `ket-qua/flags_holdout.csv`). AI chỉ được dùng trên số liệu/mã nguồn theo `RULES.md` (không đưa ảnh camera vào AI).

| Luật | Sequence | Cờ báo | Đã xem | Đúng | Sai | Precision (đúng/đã xem) | Ghi chú |
| --- | --- | ---: | ---: | ---: | ---: | --- | --- |
| calib_step | sequence_01 | 1 | 1 | 1 | 0 | 1/1 | `cam03` f8–19: `calib_log.json` xoay **0.9°**; thu nhỏ dễ thấy `t4` khớp, zoom kỹ thấy `t7` lệch sang trái (`-23.6 px`) |
| moving_only | sequence_03 | 1 | 1 | 1 | 0 | 1/1 | `cam05` f0–9: `moving-static 9.7 px`; trên CVAT `t10` lệch mạnh, `t3` xe đỗ gần khớp (`+2.7 px`); nghi kéo dài f0–19 (`t10`/`t8` rời gate 120 px) |
| size_plausible | sequence_04 | 1 | 1 | 1 | 0 | 1/1 | Track `5` f0–19: hộp `l=9.50 m` dài gấp đôi xe & điểm LiDAR (`4.77 m`, `lx=[-2.37, 2.40]`) |
| size_drift | sequence_01 | 1 | 1 | 1 | 0 | 1/1 | Track `3` f10–19: `l` tăng `4.35 → 5.44 m` (`+25.1%`); trên CVAT hộp lố sang phải ở f10 `cam05` |
| yaw_flip | sequence_03 | 1 | 1 | 1 | 0 | 1/1 | Track `2` f6–9: `yaw` đổi `-180° → 0° → -180°`; xác nhận trên CVAT f6 `cam03` |
| implied_speed | sequence_03 | 2 | 2 | 2 | 0 | 2/2 | Track `4` & `6` f11–12 (`84.5` & `84.4 m/s`): xác nhận đổi chỗ `track_id` (ID swap) giữa f11 và f12 trên `cam01` |
| no_support | sequence_04 | 1 | 1 | 1 | 0 | 1/1 | Track `90` (CVAT Object `#11`) f4–11: `0` điểm LiDAR; xác nhận hộp ma không có xe ở rìa ngoài `cam05` |

Tổng cộng các cờ đã xác nhận trên `sequence_01..04`: **8/8** đúng (mọi luật có ≤ 2 cờ nên đã xem 100%).

Sequence sạch (nếu có) và ngưỡng đã chỉnh vì nó:
- **`sequence_02` báo 0 cờ** (`calib_log.json` cố định cả 3 camera, `deg_max <= 0.24°`, chênh xe chạy − xe đỗ tối đa `4.5 px` ở 1 frame đơn lẻ `f1 cam03`, `size_cv = 0.0`, `max_yaw_jump_deg = 0.0°`, `vmax = 13.6 m/s`, `min_pts >= 336`).
- **Kết luận ngưỡng:** Giữ nguyên bộ ngưỡng đã chọn (không cần nới/siết thêm): `calib_min_frames: 3` lọc sạch nhiễu 1 frame (`4.5 / 4.3 px`), `moving_px: 6.0` nằm giữa nền sạch (`≤ 4.5 px`) và lỗi đồng bộ (`6.3–13.8 px` trên `seq03 cam05` f0–9).

Phân biệt đồng bộ và calibration (số liệu trung vị theo nhóm xe — `fx = 1000 px`, `0.5° ≈ 9 px`):

| Sequence / Camera / Frame | Xe đỗ (median) | Xe chạy (median) | Chênh (chạy − đỗ) | `calib_log.json` | Kết luận |
| --- | ---: | ---: | ---: | --- | --- |
| `sequence_01` / `cam03` / f0–7 | `1.4 px` (n=32) | `2.9 px` (n=32) | `1.5 px` | Cố định | Bình thường (trước lỗi) |
| `sequence_01` / `cam03` / f8–19 | **`18.7 px`** (n=48) | **`20.5 px`** (n=37) | `1.8 px` | Xoay **`0.9°`** từ f8 | **Lỗi calibration (`calib_step`, `SNS`)** — cả xe đỗ và xe chạy lệch đều ~17–18 px |
| `sequence_03` / `cam05` / f0–9 | `1.9 px` (n=50) | **`12.5 px`** (n=35) | **`10.6 px`** | Cố định | **Lỗi đồng bộ (`moving_only`, `SNS`/`PRC`)** — xe đỗ khớp, xe chạy lệch mạnh |
| `sequence_03` / `cam05` / f10–19 | `2.1 px` (n=50) | `5.0 px` (n=26) | `2.8 px` | Cố định | `t10` (>108 px) & `t8` (>118 px) rời `match_gate_px=120`, xe xa lệch nhỏ hơn — nghi đồng bộ toàn đoạn f0–19 |
| `sequence_03` / `cam05` / f0–19 | `2.1 px` (n=100) | **`9.6 px`** (n=61) | **`7.5 px`** | Cố định | **Lỗi đồng bộ toàn đoạn f0–19** |

Ghi nhận sai lệch quan sát nhỏ khi kiểm bằng mắt:
- Ở `sequence_01 cam03` f8/f12, khi chưa phóng to rất dễ thấy `t4` "khớp" vì `~16–19 px` chỉ chiếm ~1% bề rộng ảnh `1920 px`; sau khi zoom kỹ vào `t7` đã xác nhận lệch trái đúng chiều số liệu (`-23.6 px`).
- Trên giao diện CVAT Task 109, `track_id=90` hiển thị số thứ tự Track là `#11`.

Cách kiểm lại gợi ý của AI: đối chiếu từng dòng trong `ket-qua/audit_log.csv` trên Task 107/108/109 (f0 làm quen, 11 lượt xác nhận) với số liệu trong `track_health_01..04.csv` và `calib_log.json`.

Nhánh A: không yêu cầu recall (nhánh C).
