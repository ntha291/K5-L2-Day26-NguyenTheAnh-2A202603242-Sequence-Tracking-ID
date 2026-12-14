# Team

## Thông tin nhóm

- Tên nhóm:
- Lớp / Level:
- Repo nhóm: `K5-<Level>-DAY26-<TenNhom>-SequenceTrackingID`

## Thành viên

Số thứ tự (STT) trong bảng này phải khớp với tên tệp cá nhân `1.json`, `2.json`... và khúc frame theo [PHOI_HOP.md](PHOI_HOP.md).

| STT | Họ tên | MSSV | Email | Frame chính | Khúc gán CVAT (gồm frame gối) | Vai trò |
| --: | ------ | ---- | ----- | ------------ | ------------ | ------- |
|   1 | Nguyễn Thế Anh | ...  | ...   | 0–5 (6 frame) | 0–5 | Trưởng nhóm |
|   2 | Nguyễn Quốc Hưng | ...  | ...   | 6–11 (6 frame) | 5–11 | Giữ guideline |
|   3 | Đàm Trần Minh Quang | 2A202603336 | damtranminhquang125@gmail.com | 12–17 (6 frame) | 11–17 | Giữ sổ ID |
|   4 | Nguyễn Hoàng Nhân | ...  | ...   | 18–24 (7 frame) | 17–24 | QC (kiểm viết báo cáo & kiểm hướng/kích thước nếu nhóm 4) |

*(Nếu nhóm 5 hoặc 6 người, thêm dòng 5, 6 và cập nhật cột `Khúc (frame)` đúng theo bảng chia khúc trong `PHOI_HOP.md`.)*

## Cá nhân

Mỗi thành viên đồng thời tạo một báo cáo riêng trong `report/team/` theo dạng:

```text
report/team/<MSSV>_<HoTen>.md
```

Ví dụ: `report/team/20241234_NguyenVanAn.md`.

### Đàm Trần Minh Quang - 2A202603336

- **STT & khúc phụ trách:** STT 3 — Frame chính `12–17` (6 frame), khúc gán trên CVAT `11–17` (7 frame, gồm frame gối `11` đối chiếu với STT 2 và frame gối `17` đối chiếu với STT 4).
- **Vai trò & phần việc cụ thể:** Giữ sổ ID (`SO_ID.csv`); gán cuboid 3D chế độ Shape cho khúc `11–17` ở Phase 1 (83 khối); kiểm chéo khúc `17–24` của STT 4 (`3 → 4`, ghi biên bản vào `KIEM_CHEO.md`); gộp 15 Track và gán `gid` nhất quán ở Phase 2 (tiếp nhận 13 `gid` tại frame gối `11`, cấp mới `gid = 19, 20` cho 2 người đi bộ đi vào vùng ≤ 40 m từ frame `14`, đặt `Outside` cho các vật rời khung ảnh tại frame `13, 14, 16` và `Occluded` cho xe `gid = 4` bị xe `Van` che khuất 0 điểm tại frame `17`).
- **Bằng chứng:** `nop_bai/p1/goc/3.json`, `nop_bai/p1/3.json`, `nop_bai/p2/goc/3.json`, `nop_bai/p2/3.json`, `SO_ID.csv` (`gid` 1–20), `KIEM_CHEO.md` (các dòng kiểm chéo `3 → 4`), `report/team/2A202603336_DamTranMinhQuang.md`.
