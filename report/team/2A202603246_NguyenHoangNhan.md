# Báo cáo cá nhân — Nguyễn Hoàng Nhân

## 1. Thông tin thành viên

- **Họ tên:** Nguyễn Hoàng Nhân
- **MSSV:** 2A202603246
- **STT:** 4
- **Frame chính:** 18–24 (7 frame)
- **Khúc CVAT gồm frame gối:** 17–24
- **Vai trò:** QC, kiểm chéo, tổng hợp báo cáo

## 2. Nhiệm vụ được phân công

Theo [PHAN_CONG.md](../../PHAN_CONG.md), mình phụ trách kiểm chéo khúc STT 1 theo vòng `4 → 1`, ghi biên bản vào [KIEM_CHEO.md](../../KIEM_CHEO.md), rà hướng/kích thước tại frame gối và tổng hợp báo cáo. Mình cũng tham gia hiệu chỉnh chung frame 0 và 12 theo quy trình của nhóm.

## 3. Phần việc và bằng chứng trong repository

### 3.1. Phase 1 — khúc 17–24

Bản làm việc của STT 4 là [nop_bai/p1/4.json](../../nop_bai/p1/4.json), bản gốc là [nop_bai/p1/goc/4.json](../../nop_bai/p1/goc/4.json). Theo thống kê file, bản làm việc có 13–14 shape mỗi frame trong các frame 17–24, thuộc các lớp `Pedestrian`, `Cyclist`, `Car`, `Van`; bản làm việc hiện không có shape `Truck` ở khúc này. Bản gốc được giữ riêng trong `goc/` để đối chiếu.

Đây là kiểm tra cấu trúc và nội dung JSON, không thay thế đối chiếu trực quan trên CVAT với point cloud/ảnh camera. Repo không chứa dữ liệu giải nén cần thiết để mình tự xác nhận độc lập mọi khối, hướng và kích thước ngoài thực địa.

### 3.2. Kiểm chéo và tình trạng các phát hiện

[KIEM_CHEO.md](../../KIEM_CHEO.md) hiện có 7 phát hiện Phase 1 cho khúc STT 4, do STT 3 ghi nhận (`3 → 4`): thiếu xe tải/xe buýt thùng lớn, giữ cyclist đã khuất khỏi ảnh, hướng sai xe đỗ, các pedestrian đã ra khỏi mép ảnh, thiếu pedestrian còn nhìn thấy, thiếu hai pedestrian vào vùng 40 m, và thuộc tính `truncated` của xe ở frame 17. Cả 7 dòng đang ghi **“Chờ chủ khúc sửa”**; chưa có bằng chứng cập nhật/kiểm lại trong biên bản. Mình không tự đánh dấu các mục này đã sửa.

Theo phân công, lượt kiểm chéo của mình là `4 → 1`. Bản Phase 1 của STT 1 [nop_bai/p1/1.json](../../nop_bai/p1/1.json) hiện có 102 shape, đủ 17 shape ở mỗi frame 0–5; frame gối giữa STT 1 và STT 2 là frame 5. Không có bản nộp STT 2 (`nop_bai/p1/2.json`) trong repository nên chưa thể đối chiếu liên tục qua frame gối 5 hoặc ghi kết luận QC trực quan cho phần STT 2. Trong các tệp hiện có cũng chưa có dòng `4 → 1` trong biên bản.

### 3.3. Phase 2 — tracking và `gid`

Đã có bản Phase 2 của STT 1 và STT 3: [nop_bai/p2/1.json](../../nop_bai/p2/1.json) có 17 Track; [nop_bai/p2/3.json](../../nop_bai/p2/3.json) có 15 Track. [SO_ID.csv](../../SO_ID.csv) liệt kê `gid` 1–20, trong đó `gid` 19–20 do STT 3 cấp từ frame 14. Chưa có `nop_bai/p2/4.json`, `nop_bai/p2/goc/4.json`, `nop_bai/p2/2.json` hoặc `nop_bai/p2/nhom.json`, nên chưa thể xác nhận việc gán Track/`gid` của STT 4, rà nối ở frame 17 hay kiểm tra kết quả Phase 2 toàn nhóm.

## 4. Sổ nhóm và quyết định

- [QUYET_DINH.md](../../QUYET_DINH.md) ghi 4 quyết định chung: chia khúc, phân loại `Truck`, phân loại `Cyclist`, và tiêu chí giữ vật trong phạm vi nhìn thấy/40 m.
- [SO_ID.csv](../../SO_ID.csv) là sổ định danh hiện có với các ID 1–20.
- [KIEM_CHEO.md](../../KIEM_CHEO.md) là biên bản hiện có; các lỗi nêu trên chưa được đánh dấu đã sửa.
- Chưa có `nop_bai/p1/nhom.json`, `nop_bai/p2/nhom.json` hoặc file STT 2 để xác nhận đã ghép và kiểm tra hoàn tất cả chuỗi.

## 5. Tự đánh giá và bài học

Mình đã hoàn thiện bản báo cáo dựa trên bằng chứng có thể kiểm tra trong repo và phân biệt rõ kết quả đã có với phần còn thiếu. Điểm cần cải thiện là phải ghi kết quả kiểm chéo `4 → 1` ngay sau khi thực hiện, lưu trạng thái trước/sau sửa và kiểm lại cùng chủ khúc; đồng thời cập nhật báo cáo nhóm sau khi có đủ các bản nộp và file ghép. Do thiếu dữ liệu CVAT/ảnh và bài nộp của một số thành viên, các kết luận hình học hoặc kết quả Phase 2 chưa có bằng chứng để xác nhận trong báo cáo này.

## 6. Việc còn lại trước khi có thể xác nhận hoàn tất bài nhóm

1. Chủ khúc STT 4 xử lý và kiểm lại 7 dòng đang chờ trong `KIEM_CHEO.md`.
2. Bổ sung bài còn thiếu của STT 2 và các tệp Phase 2 của STT 4 (gồm bản gốc) để đủ dữ liệu ghép/đối chiếu.
3. Thực hiện lượt kiểm chéo `4 → 1` và ghi kết quả có bằng chứng vào `KIEM_CHEO.md`.
4. Ghép, chạy tự kiểm theo hướng dẫn nộp bài và cập nhật báo cáo nhóm sau khi dữ liệu đầy đủ.
