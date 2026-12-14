# Quyết định bàn giao · Day 27

Mọi quyết định dưới đây chốt ở **đơn vị nhỏ nhất đúng** (camera từ frame `k`, hoặc từng `track_id`/khoảng frame cụ thể). Các lỗi nhãn 3D được tách khỏi `qc6.csv` (vốn theo `seq × cam`) để không phải Hold/Rework cả camera sạch.

| Sequence | Đơn vị (camera/track/đoạn) | Quyết định | Con số làm bằng chứng | Điều kiện |
| --- | --- | --- | --- | --- |
| `sequence_01` | `cam01`, `cam05` (f0–19) | **Release** | `deg_max <= 0.21°`; `calib_log` cố định; `moving-static` med `-0.4` và `-0.7 px` | — |
| `sequence_01` | `cam03` (f8–19) | **Rework** (`SNS`) | `calib_log` xoay `0.9°` từ f8; f8–19 xe đỗ `18.7 px`, xe chạy `20.5 px` (chênh `1.8 px`, báo `1.10 deg`); xác nhận CVAT `t7` lệch trái | Hiệu chỉnh lại ngoại tham số `cam03` f8–19; đạt khi độ lệch trung vị `< 0.5°` (`≤ 9 px`) |
| `sequence_01` | Track `3` (f10–19) | **Rework** (`LBL`) | `l` tăng từ `4.35 m` (f0–9) lên `5.44 m` (f10–19, `+25.1%`); `size_cv = 0.1111`; CVAT xác nhận hộp lố sang phải f10 `cam05` | Chỉnh lại chiều dài cuboid track `3` f10–19 theo cụm điểm LiDAR (`l ≈ 4.35 m`, biến thiên `< 5%`) |
| `sequence_02` | Cả 3 camera `cam01/03/05` và 10 track (f0–19) | **Release** | `0` cờ; `deg_max <= 0.24°`; `moving-static` max `4.5 px` (1 frame đơn lẻ); `size_cv = 0.0`; `yaw_jump = 0°`; `vmax = 13.6 m/s`; `min_pts >= 336` | — |
| `sequence_03` | `cam01`, `cam03` (f0–19) | **Release** | `calib_log` cố định; `deg_max <= 0.15°`; `moving-static` max `2.2 px` | — |
| `sequence_03` | `cam05` (f0–19) | **Rework** (`SNS`/`PRC`) | `calib_log` cố định; f0–9 xe đỗ `1.9 px`, xe chạy `12.5 px` (chênh `10.6 px`, báo `9.7 px`); cả f0–19 chênh `7.5 px` (`t10` vọt `108 px`, `t8` vọt `118.5 px` rời gate `120 px`) | Đồng bộ lại timestamp `cam05` toàn đoạn f0–19; đạt khi `moving-static <= 6.0 px` trên mọi chuỗi ≥ 3 frame |
| `sequence_03` | Track `2` (f6–9) | **Rework** (`LBL`) | `yaw` lật từ `-180°` (f0–5) sang `0°` (f6–9) rồi về `-180°` (f10–19); xác nhận CVAT f6 `cam03` | Sửa hướng `yaw` track `2` f6–9 về `-180°` khớp với f5/f10 |
| `sequence_03` | Track `4` & `6` (f12–19) | **Rework** (`LBL`) | Giữa f11→12 hai xe đỗ đổi chỗ `8.45 m` (`84.5` & `84.4 m/s`), đổi cả kích thước `4.42×1.93×1.46` ↔ `4.48×1.85×1.49`; xác nhận CVAT f12 `cam01` | Hoán đổi lại `track_id` 4 và 6 từ f12–19; đạt khi `implied_speed <= 50 m/s` |
| `sequence_04` | Cả 3 camera `cam01/03/05` (f0–19) | **Release** | `calib_log` cố định; `deg_max <= 0.25°`; `moving-static` max `4.0 px` | — |
| `sequence_04` | Track `5` (f0–19) | **Rework** (`LBL`) | Cuboid dài `l = 9.50 m` vượt `[3.0, 6.0]`, trong khi điểm LiDAR chỉ trải `4.77 m` (`lx=[-2.37, 2.40]`); xác nhận CVAT f5 `cam05` | Thu gọn chiều dài cuboid track `5` f0–19 ôm khít cụm điểm LiDAR (`l ≈ 4.77 m`) |
| `sequence_04` | Track `90` (f4–11) | **Rework** (`LBL`/`MDL`) | `0` điểm LiDAR suốt 8 frame (mọi track khác ≥ `336` điểm), không có 2D detection; xác nhận CVAT Object `#11` là hộp ma | Xóa hộp ma track `90` (f4–11) và rà soát ngưỡng tin cậy tiền gán nhãn |
| `sequence_05` | `cam03`, `cam05` (f0–19) | **Release** | `calib_log` cố định; `moving-static` med `0.3` và `-0.1 px`; `0` cờ | — |
| `sequence_05` | `cam01` (f12–19) | **Rework** (`SNS`) | `calib_log` xoay `0.7°` từ f12; f0–11 xe đỗ `2.3 px`, xe chạy `2.1 px`; f12–19 xe đỗ `13.4 px`, xe chạy `12.4 px` (chênh `-1.0 px`, báo `0.75 deg`); xác nhận CVAT `t2` & `t8` nhảy trái | Hiệu chỉnh lại ngoại tham số `cam01` f12–19; đạt khi độ lệch trung vị `< 0.5°` (`≤ 9 px`) |
| `sequence_05` | Track `3` & `8` (f15–19) | **Rework** (`LBL`) | Giữa f14→15 `t3` (xe đỗ `l=4.40`) & `t8` (xe chạy `l=4.31`) hoán đổi tọa độ (`94.6` & `90.9 m/s`); xác nhận CVAT f15 `cam01` | Hoán đổi lại `track_id` 3 và 8 từ f15–19; đạt khi `implied_speed <= 50 m/s` |

Mã nguyên nhân: `LBL` (người gán nhãn; box ma chấp nhận cả `MDL`), `MDL` (mô hình tiền gán nhãn / box ma), `SNS` (cảm biến/calib; đồng bộ chấp nhận cả `PRC`), `PRC` (quy trình/xử lý dữ liệu; đồng bộ chấp nhận cả `SNS`).
Hold: không có dòng Hold vì toàn bộ 5 sequence và 11 cờ báo đều đã kiểm đủ cả số liệu lẫn bằng mắt trên CVAT (tổng `15/30` lượt).
