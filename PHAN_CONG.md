# Phân công công việc (nhóm 4 người)

| STT | Thành viên | Frame chính | Khúc gán CVAT (gồm frame gối) | Sổ phụ trách |
| --: | --- | --- | --- | --- |
| 1 | Nguyễn Thế Anh (Trưởng nhóm) | 0–5 (6 frame) | 0–5 | `TEAM.md`, ghép tệp, repo |
| 2 | Nguyễn Quốc Hưng | 6–11 (6 frame) | 5–11 | `QUYET_DINH.md` |
| 3 | Đàm Trần Minh Quang | 12–17 (6 frame) | 11–17 | `SO_ID.csv` |
| 4 | Nguyễn Hoàng Nhân | 18–24 (7 frame) | 17–24 | `KIEM_CHEO.md`, báo cáo, kiểm hướng/kích thước |

## Việc chung (mọi người)
- Cài CVAT 2.81.0, tạo task `P1` từ `cvat/d26_nhom_backup.zip`; đọc `GUIDELINE.md`, `PHOI_HOP.md`.
- CP2: mỗi người gán độc lập frame 0 và 12, so sánh, ghi ca khó vào `QUYET_DINH.md`.
- Phase 1: gán cuboid (Shape) khúc mình → `nop_bai/p1/<STT>.json` + bản gốc `nop_bai/p1/goc/<STT>.json` (trước khi sửa kiểm chéo).
- Phase 2: gộp Track, điền `gid` → `nop_bai/p2/<STT>.json` + `nop_bai/p2/goc/<STT>.json`.
- Viết báo cáo cá nhân `report/team/<MSSV>_<HoTen>.md`; mỗi người tự nộp link repo lên LMS.

## Việc riêng
**1 – Thế Anh (Trưởng nhóm)**
- Phút 0–20: fork repo (public, đúng tên mẫu), thêm thành viên; điền `TEAM.md` (tên nhóm, MSSV, email); chép 3 tệp từ `mau/` ra thư mục gốc.
- Phase 1/2: chạy `tools/ghep.py`, xử lý `khac_biet_p1/p2.csv`, chép `nhom.json`; chạy `tools/kiem_tra.py`; commit `Phase 1` (trước phút 130) và push.
- Cấp `gid` đầu tiên (khúc chính 0–5) cho Phase 2.

**2 – Quốc Hưng (Giữ guideline)**
- Ghi mọi ca khó và cách chốt vào `QUYET_DINH.md`; chủ trì biểu quyết khi bất đồng.
- Kiểm chéo khúc của người 3.

**3 – Minh Quang (Giữ sổ ID)**
- Quản lý `SO_ID.csv`: mọi `gid` mới đều ghi (gid, lớp, mô tả, frame đầu/cuối, người cấp).
- Nhận `gid` ở frame gối từ người 2 trước khi cấp số mới. Kiểm chéo khúc của người 4.

**4 – Hoàng Nhân (QC)**
- Ghi biên bản `KIEM_CHEO.md`; kiểm chéo khúc của người 1.
- Rà lệch kích thước >15% / hướng >15° ở frame gối và `khac_biet*.csv`.
- Tổng hợp `report/team/group_report.md`.

## Vòng kiểm chéo
1 kiểm 2 → 2 kiểm 3 → 3 kiểm 4 → 4 kiểm 1 (chủ khúc tự sửa).

## Mốc thời gian
| Mốc | Phút | Việc |
| --- | --- | --- |
| CP1 | 0–20 | Môi trường, fork, TEAM.md, sổ |
| CP2 | 20–40 | Hiệu chỉnh frame 0 & 12 |
| CP3 | 40–130 | Phase 1, push `Phase 1` |
| CP4 | 140–225 | Phase 2 (Track + gid) |
| CP5 | 225–240 | Báo cáo, kiểm tra, nộp LMS |
