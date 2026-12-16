# Team

## Thông tin nhóm

- Tên nhóm: Nhóm Nguyễn Thế Anh (K5-L2)
- Lớp / Level: K5 - L2
- Repo nhóm: `K5-L2-Day26-NguyenTheAnh-2A202603242-Sequence-Tracking-ID`

## Thành viên

Số thứ tự (STT) trong bảng này phải khớp với tên tệp cá nhân `1.json`, `2.json`... và khúc frame theo [PHOI_HOP.md](PHOI_HOP.md).

| STT | Họ tên | MSSV | Email | Frame chính | Khúc gán CVAT (gồm frame gối) | Vai trò |
| --: | ------ | ---- | ----- | ------------ | ------------ | ------- |
|   1 | Nguyễn Thế Anh | 2A202603242 | ntheanh291@gmail.com | 0–5 (6 frame) | 0–5 | Trưởng nhóm |
|   2 | Nguyễn Quốc Hưng | 2A202604038 | hungcui710@gmail.com | 6–11 (6 frame) | 5–11 | Giữ guideline |
|   3 | Đàm Trần Minh Quang | 2A202603336 | damtranminhquang125@gmail.com | 12–17 (6 frame) | 11–17 | Giữ sổ ID |
|   4 | Nguyễn Hoàng Nhân | 2A202603246 | anh359074@gmail.com | 18–24 (7 frame) | 17–24 | QC (kiêm viết báo cáo & kiểm hướng/kích thước nếu nhóm 4) |

*(Nếu nhóm 5 hoặc 6 người, thêm dòng 5, 6 và cập nhật cột `Khúc (frame)` đúng theo bảng chia khúc trong `PHOI_HOP.md`.)*

## Cá nhân

Mỗi thành viên đồng thời tạo một báo cáo riêng trong `report/team/` theo dạng `report/team/MSSV_HoTen.md` (ví dụ: `report/team/2A202603242_NguyenTheAnh.md`).

### Nguyễn Thế Anh - 2A202603242

- **STT & khúc phụ trách:** STT 1 — Frame chính `0–5` (6 frame), khúc gán trên CVAT `0–5` (frame `5` là frame gối đối chiếu với STT 2).
- **Vai trò & phần việc cụ thể:** Trưởng nhóm — quản lý repo nhóm, `TEAM.md`, `PHAN_CONG.md`, điều chỉnh và đồng bộ bảng chia khúc trong `tools/ghep.py`; gán nhãn 102 cuboid chế độ Shape ở Phase 1 (`0–5`), đồng bộ nhãn `Truck` (`gid = 1`) và `Cyclist` (`gid = 7`) ở bản làm việc `nop_bai/p1/1.json`; kiểm chéo khúc `5–11` của STT 2 (`1 → 2`, ghi vào `KIEM_CHEO.md`); gộp 17 Track và gắn `gid` (`1–4`, `6–18`) khớp `SO_ID.csv` ở Phase 2 (`nop_bai/p2/1.json`, `nop_bai/p2/goc/1.json`); khởi tạo `QUYET_DINH.md` ở thư mục gốc.
- **Bằng chứng:** `nop_bai/p1/goc/1.json`, `nop_bai/p1/1.json`, `nop_bai/p2/goc/1.json`, `nop_bai/p2/1.json`, `QUYET_DINH.md`, `KIEM_CHEO.md` (các dòng `1 → 2`), `SO_ID.csv` (`gid` 1–18), `report/team/2A202603242_NguyenTheAnh.md`.

### Nguyễn Quốc Hưng - 2A202604038

- **STT & khúc phụ trách:** STT 2 — Frame chính `6–11` (6 frame), khúc gán trên CVAT `5–11` (7 frame, gồm frame gối `5` đối chiếu với STT 1 và frame gối `11` đối chiếu với STT 3).
- **Vai trò & phần việc cụ thể:** Giữ guideline (`QUYET_DINH.md`) và kiểm chéo khúc `11–17` của STT 3 (`2 → 3`); gán nhãn 115 cuboid chế độ Shape ở Phase 1 (`5–11`, `nop_bai/p1/2.json`, `nop_bai/p1/goc/2.json`); ghi nhận 5 dòng kiểm chéo `2 → 3` (Phase 1 & Phase 2) vào `KIEM_CHEO.md` và cập nhật các quyết định đồng thuận vào `QUYET_DINH.md`; gộp 17 Track (`gid = 1–4`, `6–18`) khớp `SO_ID.csv` ở Phase 2 (`nop_bai/p2/2.json`, `nop_bai/p2/goc/2.json`).
- **Bằng chứng:** `nop_bai/p1/goc/2.json`, `nop_bai/p1/2.json`, `nop_bai/p2/goc/2.json`, `nop_bai/p2/2.json`, `QUYET_DINH.md`, `KIEM_CHEO.md` (các dòng `2 → 3`), `SO_ID.csv`.

### Đàm Trần Minh Quang - 2A202603336

- **STT & khúc phụ trách:** STT 3 — Frame chính `12–17` (6 frame), khúc gán trên CVAT `11–17` (7 frame, gồm frame gối `11` đối chiếu với STT 2 và frame gối `17` đối chiếu với STT 4).
- **Vai trò & phần việc cụ thể:**
  - **Giữ sổ ID (`SO_ID.csv`) & hiệu chỉnh quy ước:** Lập và cập nhật đồng bộ 20 mã `gid` (`1–20`) trong `SO_ID.csv` khớp với dữ liệu thực tế của cả 4 thành viên (`1.json`–`4.json`), đồng thời ghi nhận 2 quyết định đồng thuận (#4 và #8) vào `QUYET_DINH.md`.
  - **Phase 1 — Cuboid Shape (`11–17`):** Gán đủ **83 cuboid** chế độ `Shape` (frame `11`: 13, `12`: 13, `13`: 12, `14`: 12, `15`: 12, `16`: 11, `17`: 10) phủ đủ 5 lớp (`Truck`: 7, `Van`: 7, `Car`: 16, `Cyclist`: 3, `Pedestrian`: 50), lưu nguyên bản gốc tại `nop_bai/p1/goc/3.json` và bản làm việc `nop_bai/p1/3.json`.
  - **Kiểm chéo vòng tròn (`3 → 4`):** Kiểm tra khúc `17–24` của STT 4 và ghi 7 phát hiện vào `KIEM_CHEO.md` (cả 7 mục đã được STT 4 xác nhận `Đã sửa` trên bản `nop_bai/p1/4.json`); phối hợp đối chiếu frame gối `11` với STT 2 (`2 → 3`).
  - **Phase 2 — Tracking & cấp `gid` (`11–17`):** Gộp thành **15 Track** nhất quán (`nop_bai/p2/3.json` và `nop_bai/p2/goc/3.json`), tiếp nhận khớp `100%` 13 mã `gid` (`1–4`, `6–14`) tại frame gối `11` từ STT 2 (`0` lỗi `khác gid`/`thiếu gid`), cấp mới 2 mã `gid = 19, 20` (`nguoi_cap = 3`) cho 2 người đi bộ gần biển trạm buýt `(H)` từ frame `14`, đặt `Outside` tại frame rời khung ảnh (`gid = 14` ở frame `13`; `gid = 2, 7` ở frame `14`; `gid = 13` ở frame `16`) và đặt `Occluded` cho `Car` `gid = 4` bị xe `Van` che khuất 0 điểm tại frame `17`; bàn giao danh sách `gid` tại frame gối `17` để đồng bộ với STT 4 khi ghép toàn chuỗi.
- **Bằng chứng:** `nop_bai/p1/goc/3.json`, `nop_bai/p1/3.json`, `nop_bai/p2/goc/3.json`, `nop_bai/p2/3.json`, `SO_ID.csv` (`gid` 1–20), `QUYET_DINH.md` (mục #4, #8), `KIEM_CHEO.md` (7 dòng `3 → 4`), `report/team/2A202603336_DamTranMinhQuang.md`.

### Nguyễn Hoàng Nhân - 2A202603246

- **STT & khúc phụ trách:** STT 4 — Frame chính `18–24` (7 frame), khúc gán trên CVAT `17–24` (8 frame, gồm frame gối `17` đối chiếu với STT 3).
- **Vai trò & phần việc cụ thể:** QC (kiêm tổng hợp báo cáo nhóm `report/team/group_report.md` và rà soát độ lệch kích thước/hướng tại các frame gối); gán nhãn Phase 1 (`nop_bai/p1/4.json`, `nop_bai/p1/goc/4.json`; bản làm việc hiện có 137 shape và 1 track, trọng tâm khúc `17–24`); hoàn thành phần gán nhãn Phase 2 (`nop_bai/p2/4.json`, `nop_bai/p2/goc/4.json`); kiểm chéo khúc `0–5` của STT 1 (`4 → 1`, ghi vào `KIEM_CHEO.md`); tổng hợp báo cáo nhóm và hoàn thiện báo cáo cá nhân. Việc ghép Track và xác nhận ID xuyên suốt thuộc bước kiểm tra chung của nhóm.
- **Bằng chứng:** `nop_bai/p1/goc/4.json`, `nop_bai/p1/4.json`, `nop_bai/p2/goc/4.json`, `nop_bai/p2/4.json`, `KIEM_CHEO.md` (các dòng `4 → 1`), `report/team/group_report.md`, `report/team/2A202603246_NguyenHoangNhan.md`.
