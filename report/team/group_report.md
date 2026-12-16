# Báo cáo nhóm — Day 26

## 1. Thông tin nhóm

- **Tên nhóm:** Nhóm Nguyễn Thế Anh (K5-L2)
- **Số thành viên:** 4
- **Thành viên và phân công:** xem [TEAM.md](../../TEAM.md) và [PHAN_CONG.md](../../PHAN_CONG.md).
- **Phạm vi:** Báo cáo tổng hợp trạng thái hiện thấy trong repository. Các đánh giá trực quan chỉ được khẳng định khi có biên bản tương ứng; việc đếm JSON không thay cho kiểm tra trên CVAT.

## 2. Quy trình phối hợp và quyết định

[QUYET_DINH.md](../../QUYET_DINH.md) ghi các quy ước về chia khúc, phân loại xe buýt thùng trắng-đỏ là `Truck`, người đạp xe là `Cyclist`, cùng điều kiện nhìn thấy, khoảng cách và số điểm LiDAR. Các khúc frame theo nhóm 4 là `0–5`, `5–11`, `11–17`, `17–24`; frame gối được dùng để bàn giao giữa các thành viên.

## 3. Phase 1 — cuboid

Cả bốn cặp file làm việc và bản gốc Phase 1 đang có. Số shape trong bản làm việc theo từng tệp là:

| STT | File | Số shape | Trạng thái kiểm chéo ghi trong sổ |
|---:|---|---:|---|
| 1 | `nop_bai/p1/1.json` | 102 | Lượt `4 → 1` có 5 mục Phase 1, được đánh dấu đã sửa |
| 2 | `nop_bai/p1/2.json` | 115 | Các lượt liên quan có ghi nhận tại frame gối 5 và 11 |
| 3 | `nop_bai/p1/3.json` | 83 | Lượt `2 → 3` ghi nhận các sai khác tại frame 11 |
| 4 | `nop_bai/p1/4.json` | 137 | 7 phát hiện `3 → 4` ở frame 17–24 được đánh dấu đã sửa |

[KIEM_CHEO.md](../../KIEM_CHEO.md) là căn cứ cho các trạng thái kiểm chéo nêu trên. Các mục được đánh dấu “Đã sửa” phản ánh nội dung biên bản; repo không lưu ảnh chụp CVAT để kiểm chứng hình học độc lập.

Chưa có `nop_bai/p1/nhom.json`, nên bộ cuboid ghép toàn chuỗi chưa được nộp và chưa thể kết luận Phase 1 hoàn tất theo checklist. Lệnh tự kiểm Phase 1 hiện báo thiếu file ghép này.

Chạy thử công cụ ghép trên bốn JSON hiện tại (đầu ra tạm thời, không đưa vào bài nộp) đã ghi **31 sai khác** tại các frame gối: 10 ở frame 5, 8 ở frame 11 và 13 ở frame 17. Các sai khác gồm vật chỉ một phía gán, lệch kích thước và lệch hướng. Một số mục tương tự trong sổ đã được đánh dấu sửa, nhưng dữ liệu hiện tại vẫn chưa khớp tại frame gối; cần đối chiếu CVAT và cập nhật biên bản trước khi tạo bản ghép cuối.

## 4. Phase 2 — tracking và `gid`

| STT | Hiện vật đang có | Trạng thái cấu trúc |
|---:|---|---|
| 1 | `nop_bai/p2/1.json` và `goc/1.json` | 17 Track |
| 2 | `nop_bai/p2/2.json` và `goc/2.json` | 17 Track |
| 3 | `nop_bai/p2/3.json` và `goc/3.json` | 15 Track |
| 4 | `nop_bai/p2/4.json` và `goc/4.json` | 365 shape, 0 Track; 268 shape thiếu `gid` |

File STT 4 trải trên frame 0–24; khúc 17–24 có 104 shape. Trong khúc này, 7 shape chưa có `gid` ở frame 18–20, và `gid = 3` xuất hiện nhiều lần trong mỗi frame 21–24. Vì thế dữ liệu STT 4 chưa đạt yêu cầu tracking và cần được rà soát/xuất lại trên CVAT. [SO_ID.csv](../../SO_ID.csv) có danh sách `gid` 1–20, nhưng sự tồn tại của sổ ID không xác nhận rằng mọi shape đã được nối đúng Track.

Chưa có `nop_bai/p2/nhom.json`. Lệnh tự kiểm Phase 2 hiện báo thiếu file ghép Phase 1 và Phase 2; chưa có kết quả ghép toàn chuỗi để xác nhận ID qua các mốc nối.

## 5. Báo cáo cá nhân và sổ nhóm

Repository có báo cáo cho cả bốn thành viên:

- [Nguyễn Thế Anh](2A202603242_NguyenTheAnh.md)
- [Nguyễn Quốc Hưng](2A202604038_NguyenQuocHung.md)
- [Đàm Trần Minh Quang](2A202603336_DamTranMinhQuang.md)
- [Nguyễn Hoàng Nhân](2A202603246_NguyenHoangNhan.md)

Các sổ [SO_ID.csv](../../SO_ID.csv), [KIEM_CHEO.md](../../KIEM_CHEO.md) và [QUYET_DINH.md](../../QUYET_DINH.md) được giữ làm căn cứ cho ID, quyết định và các lượt QC.

## 6. Việc còn lại để hoàn tất

1. Rà soát và xuất lại Phase 2 của STT 4 thành Track; xử lý các shape thiếu `gid` và ID lặp trong khúc 17–24.
2. Ghép `nop_bai/p1/nhom.json` từ các bản Phase 1, đồng thời rà báo cáo sai khác tại các frame gối trước khi chốt.
3. Sau khi Phase 2 STT 4 hợp lệ, ghép `nop_bai/p2/nhom.json`, rà các điểm nối và kiểm tra ID toàn chuỗi.
4. Chạy lại `tools/kiem_tra.py --phase 1 --so-nguoi 4` và `--phase 2 --so-nguoi 4`; hiện tại cả hai chưa đạt do thiếu file ghép.

Vì Phase 1 chưa có file ghép và Phase 2 STT 4 chưa có Track, repository hiện chưa đủ bằng chứng để xác nhận bài nhóm hoàn tất.
