# Team · Day 27

## Thông tin nhóm

- Tên nhóm (mã nhóm): Nhom05 (làm cá nhân)
- Lớp / Level: L2
- Nhánh thực hiện: A
- Repo nhóm: `K5-L2-DAY27-Nhom05-FusionAudit`

## Thành viên

Điền đầy đủ thành viên (4–5 người). Dùng cột `Bí danh` (`P1` … `P5`) khi ghi cột `reviewer` trong `ket-qua/audit_log.csv`.

| STT | Họ tên | MSSV | Email | Bí danh | Vai trò |
| --: | ------ | ---- | ----- | ------- | ------- |
|   1 | Tạ Đức Thắng | 2A202603163 | (bổ sung nếu cần) | P1 | Làm cá nhân — kiêm Trưởng guideline, Người chạy lệnh, Trưởng nhật ký, Trưởng QC, Điều phối |

*(Ghi chú: bài thiết kế cho nhóm 4–5 người, ở bài này học viên làm cá nhân.)*

Chia sequence 01–04 cho các máy: một sequence chỉ nằm trên một máy CVAT; ai mở ảnh của sequence nào thì sang máy đó. Trưởng nhật ký là người duy nhất ghi `audit_log.csv` để quỹ 30 lượt không bị đếm trùng.

## Ghi nhận T1 · Ba nhân chứng (frame 0, sequence 01)

- Xe đỗ track: `1, 2, 3, 4, 5, 6` (`0.36–0.58 m/s`, kiểm từ `track_health_01.csv`)
- Xe chạy track: `7, 8, 9, 10` (`6.77–13.36 m/s`, kiểm từ `track_health_01.csv`)
- Nhân chứng đang bất đồng (nếu có): Không có — ở frame 0 (Task 107, CVAT), ba nhân chứng (điểm LiDAR, cuboid, ảnh `cam01/cam03/cam05`) khớp nhau, cả xe đỗ (`t1–6`) và xe chạy (`t7–10`) đều không lỗi (độ lệch số liệu `0.3–3.4 px`).

## Cá nhân

Mỗi thành viên tạo một báo cáo riêng trong `report/team/` theo dạng:

```text
report/team/MSSV_HoTen.md
```

Ví dụ: `report/team/2A20260001_NguyenVanAn.md`.
