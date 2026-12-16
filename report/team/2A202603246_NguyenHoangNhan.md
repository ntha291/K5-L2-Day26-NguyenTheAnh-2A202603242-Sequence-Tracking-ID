# Báo cáo cá nhân — Nguyễn Hoàng Nhân

## 1. Thông tin thành viên

- **Họ tên:** Nguyễn Hoàng Nhân
- **MSSV:** 2A202603246
- **STT:** 4
- **Frame chính:** 18–24 (7 frame)
- **Khúc CVAT gồm frame gối:** 17–24
- **Vai trò:** QC, kiểm chéo, tổng hợp báo cáo

## 2. Nhiệm vụ được phân công

Theo [PHAN_CONG.md](../../PHAN_CONG.md), mình phụ trách kiểm chéo khúc STT 1 theo vòng `4 → 1`, ghi biên bản vào [KIEM_CHEO.md](../../KIEM_CHEO.md), rà hướng/kích thước tại frame gối và tổng hợp báo cáo nhóm. Mình cũng tham gia hiệu chỉnh chung frame 0 và 12 theo quy trình nhóm.

## 3. Phần việc và bằng chứng trong repository

### 3.1. Phase 1 — khúc 17–24

Bản làm việc của STT 4 là [nop_bai/p1/4.json](../../nop_bai/p1/4.json), bản gốc là [nop_bai/p1/goc/4.json](../../nop_bai/p1/goc/4.json). Bản làm việc hiện chứa 137 shape cuboid và 1 track; các shape phân bố trong file từ frame 15 đến 24. Bản gốc được giữ riêng trong `goc/`.

[KIEM_CHEO.md](../../KIEM_CHEO.md) ghi 7 phát hiện Phase 1 ở khúc 17–24 do STT 3 chuyển cho STT 4 (`3 → 4`), và hiện đánh dấu cả 7 là **“Đã sửa”**. Lượt kiểm chéo của mình `4 → 1` cũng có 5 mục Phase 1, hiện được ghi nhận là đã sửa trong bản làm việc. Đây là trạng thái theo biên bản; repo không lưu ảnh chụp CVAT để mình xác nhận độc lập lại hình học của từng cuboid.

Khi chạy thử `tools/ghep.py` trên bốn file Phase 1 hiện tại, CSV đầu ra tạm ghi 31 sai khác tại các frame gối 5, 11 và 17. Vì vậy trạng thái “Đã sửa” trong sổ chưa đồng nghĩa các bản hiện tại đã khớp khi ghép; cần kiểm tra lại trên CVAT trước khi chốt `nhom.json`.

### 3.2. Phase 2 — tracking và `gid`

Hai file Phase 2 của STT 4 hiện có: [nop_bai/p2/4.json](../../nop_bai/p2/4.json) và bản gốc [nop_bai/p2/goc/4.json](../../nop_bai/p2/goc/4.json). Cả hai có cùng kích thước và nội dung theo kiểm tra file. Cấu trúc hiện tại gồm **365 shape, 0 track**, trải trên frame 0–24; trong đó 268 shape không có `gid`, còn 97 shape có `gid` thuộc 15 giá trị khác nhau. Vì vậy file đã được bổ sung vào repo nhưng chưa thể xem là kết quả tracking hoàn chỉnh.

Trong khúc phụ trách 17–24 có 104 shape. Có 7 shape chưa có `gid` tại các frame 18–20; `gid = 3` xuất hiện nhiều hơn một lần mỗi frame trong các frame 21–24. Cần xử lý các trường hợp thiếu/trùng ID và xuất lại Track trước khi ghép Phase 2. Đây là kiểm tra cấu trúc JSON, không thay thế việc mở task trên CVAT và kiểm tra màu Instance.

### 3.3. Lượt kiểm chéo `4 → 1`

[KIEM_CHEO.md](../../KIEM_CHEO.md) ghi 5 phát hiện Phase 1 của STT 1: lớp `Truck`/`Cyclist`, hướng xe `gid = 2`, hướng hai pedestrian `gid = 8, 9`, kích thước nhóm pedestrian sân phải và thời điểm rời ảnh của `gid = 18`. Biên bản đánh dấu các điểm này đã sửa. Phase 2 được ghi nhận khớp `gid` và lớp tại frame gối 5, đồng thời còn lưu ý cần đồng bộ hướng của `gid = 2, 8, 9` khi ghép toàn chuỗi.

## 4. Sổ nhóm và tình trạng ghép

- [SO_ID.csv](../../SO_ID.csv) hiện có các dòng `gid` 1–20.
- [QUYET_DINH.md](../../QUYET_DINH.md) ghi các quy ước chung về chia khúc, phân lớp và phạm vi gán.
- Repo chưa có `nop_bai/p1/nhom.json` hoặc `nop_bai/p2/nhom.json`; vì vậy kết quả ghép toàn nhóm chưa được xác nhận.
- Cả bốn báo cáo cá nhân đã có trong `report/team/`; báo cáo nhóm được cập nhật tại [group_report.md](group_report.md).

## 5. Tự đánh giá và bài học

Mình đã ghi các phát hiện kiểm chéo `4 → 1` và cập nhật báo cáo theo hiện vật đang có. Việc cần hoàn tất tiếp là đưa Phase 2 của STT 4 từ các shape riêng sang Track có `gid` duy nhất, kiểm tra lại các vị trí thiếu/trùng ID trên CVAT, sau đó ghép và tự kiểm Phase 2 toàn nhóm. Báo cáo phân biệt rõ trạng thái được ghi trong biên bản với những gì có thể xác nhận trực tiếp từ JSON.
