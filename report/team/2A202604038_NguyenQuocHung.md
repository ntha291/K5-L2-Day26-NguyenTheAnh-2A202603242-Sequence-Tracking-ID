# Báo cáo cá nhân — Nguyễn Quốc Hưng - 2A202604038

## 1. Thông tin thành viên

- Họ tên: Nguyễn Quốc Hưng
- MSSV: 2A202604038
- Email: hungcui710@gmail.com
- STT trong nhóm (khớp `2.json`): 2
- Khúc phụ trách (frame): Frame chính `6–11` (6 frame); khúc gán trên CVAT `5–11` (7 frame, gồm frame gối `5` nối với STT 1 và frame gối `11` nối với STT 3)
- Vai trò trong nhóm: Giữ guideline (`QUYET_DINH.md`) và kiểm chéo khúc của STT 3 (`2 → 3`)

## 2. Phần việc phụ trách

1. **Hiệu chỉnh & chuẩn hóa guideline (CP2):** Đối chiếu tiêu chí lọc đối tượng trong `GUIDELINE.md` (nhìn thấy trong ảnh camera trước, khoảng cách đến xe ghi hình ≤ 40 m, có từ 10 điểm LiDAR trở lên), thống nhất phân lớp cho các ca khó trong `QUYET_DINH.md` (như xe buýt thùng trắng-đỏ gán `Truck`, người đang đạp xe gán 1 khối `Cyclist`).
2. **Phase 1 — Gán cuboid 3D chế độ Shape (`5–11`):** Khởi tạo task `P1` từ `cvat/d26_nhom_backup.zip` trên CVAT local, gán cuboid 3D chế độ `Shape` cho 7 frame `5–11` (để trống `gid`), căn chỉnh trên 3 hình chiếu (Top, Side, Front) đối chiếu ảnh camera, thiết lập `occlusion`, `truncated`, `uncertain` và xuất `nop_bai/p1/2.json` cùng bản gốc `nop_bai/p1/goc/2.json`.
3. **Kiểm chéo vòng tròn (`2 → 3`):** Kiểm tra chéo khúc `11–17` của STT 3 (Đàm Trần Minh Quang) trên cả Phase 1 (`nop_bai/p1/3.json`) và Phase 2 (`nop_bai/p2/3.json`), đối chiếu tại frame gối `11` về số lượng vật, nhãn lớp, sai lệch kích thước (> 15%), sai lệch hướng (> 15°) và tính nhất quán `gid`, ghi nhận biên bản vào `KIEM_CHEO.md`.
4. **Phase 2 — Gộp Track và gán `gid` (`5–11`):** Tạo task `P2` từ `nhom_p1.zip`, gộp các cuboid cùng một thực thể xuyên suốt khúc `5–11` thành `CUBOID TRACK`, điền đầy đủ `gid` khớp với bảng `SO_ID.csv` (tiếp nhận từ STT 1 tại frame gối `5` và bàn giao khớp sang STT 3 tại frame gối `11`), kiểm tra bằng `Color by → Instance` và xuất `nop_bai/p2/2.json` cùng `nop_bai/p2/goc/2.json`.

## 3. Đóng góp cụ thể

- **Hiệu chỉnh & quy ước guideline:**
  - Áp dụng thống nhất quy ước nhóm đã chốt trong `QUYET_DINH.md`: gán `Truck` cho xe buýt thùng trắng-đỏ giữa đường (`gid = 1`), gán 1 cuboid `Cyclist` chung cả người và xe đạp cho người đạp xe ngược chiều bên trái (`gid = 7`), không gán các vật nằm ngoài góc nhìn của camera trước hoặc không đủ 10 điểm LiDAR.
- **Phase 1 (cuboid — khúc `5–11`):**
  - Hoàn thiện tổng cộng **115 cuboid** chế độ `Shape` trên 7 frame `5–11` (frame 5: 16, frame 6: 16, frame 7: 16, frame 8: 17, frame 9: 16, frame 10: 17, frame 11: 17), bao phủ đủ 5 lớp (`Truck`, `Van`, `Car`, `Cyclist`, `Pedestrian`).
  - Kiểm tra kỹ thuật trước khi chốt: `0` đối tượng vượt phạm vi 40 m, `0` lỗi điền nhầm `gid` ở Phase 1, `0` lỗi khác lớp ở cả 2 frame gối `5` (với STT 1) và `11` (với STT 3).
  - Sau lượt rà soát đầu tiên (111 khối), đã bổ sung thêm khối `Car` tại các frame `8–11` (nâng lên 115 khối), xử lý hết lỗi thiếu xe `Car` tại frame gối `11` trong `khac_biet_p1.csv`, và lưu bản gốc `nop_bai/p1/goc/2.json` cùng `nop_bai/p1/2.json`.
- **Kiểm chéo & sửa lỗi (`2 → 3`):**
  - Rà soát `nop_bai/p1/3.json` và `nop_bai/p2/3.json` của STT 3, ghi nhận 5 dòng chi tiết trong `KIEM_CHEO.md`:
    - Phase 1 (frame gối 11): phát hiện lệch chiều dài `24.5%` ở `Car` `gid = 3` (`4.58 m` vs `3.68 m`), lệch hướng mũi khối `179.6°` ở `Car` `gid = 2` (`0.0°` vs `-179.6°`), lệch kích thước `35.8%–40.8%` ở 2 `Pedestrian` vỉa hè trái (`gid = 8, 9`), và khác biệt 4 `Pedestrian` sân bên phải (`gid = 15–18`) cần đối chiếu lại ngưỡng cắt mép ảnh camera.
    - Phase 2 (frame `11–17`): xác nhận 15 Track của STT 3 khớp `100%` `gid` và lớp tại frame gối `11`, không vỡ Track, đồng thời ghi chú cần đối chiếu trạng thái `gid = 5` (xe đỗ thứ tư khuất sau `Van`) khi ghép toàn chuỗi.
- **Phase 2 (tracking & `gid` — khúc `5–11`):**
  - Gộp toàn bộ khúc `5–11` thành **17 Track** liền mạch trong `nop_bai/p2/2.json` và `nop_bai/p2/goc/2.json`, khắc phục lỗi tách đôi Track cho `Car` `gid = 3` giữa frame `6` và `7` thành một Track duy nhất.
  - Điền đầy đủ 17 mã `gid` (`1–4`, `6–18`) đúng theo `SO_ID.csv`. Kết quả chạy kiểm tra `tools/ghep.py --track` với `nop_bai/p2/1.json` và `nop_bai/p2/3.json` đạt **`0` lỗi `thiếu gid`**, **`0` lỗi `khác gid`**, **`0` lỗi `một gid cho hai khối`** và **`0` lỗi `một gid có nhiều lớp`**.

## 4. Bằng chứng

- Bản gốc cá nhân: [nop_bai/p1/goc/2.json](../../nop_bai/p1/goc/2.json), [nop_bai/p2/goc/2.json](../../nop_bai/p2/goc/2.json)
- Bản sau sửa: [nop_bai/p1/2.json](../../nop_bai/p1/2.json), [nop_bai/p2/2.json](../../nop_bai/p2/2.json)
- Ghi nhận sổ nhóm: [KIEM_CHEO.md](../../KIEM_CHEO.md) (5 dòng kiểm chéo `2 → 3` cho Phase 1 & Phase 2), [QUYET_DINH.md](../../QUYET_DINH.md), [SO_ID.csv](../../SO_ID.csv), [TEAM.md](../../TEAM.md) (thông tin STT 2 và mục đóng góp cá nhân).

## 5. Tự đánh giá và bài học rút ra

- **Điểm làm tốt:** Hoàn thiện đủ cả Phase 1 (115 khối `Shape`) và Phase 2 (17 `Track`) cho khúc `5–11`, đảm bảo đúng lớp và khớp `100%` `gid` qua cả hai frame gối `5` và `11` với hai thành viên liền kề; kiểm chéo cụ thể bằng số liệu định lượng cho khúc của STT 3 trong `KIEM_CHEO.md`.
- **Bài học rút ra:** Ở Phase 1, cần đối chiếu kỹ ảnh camera trước với point cloud ở từng frame (đặc biệt với các người đi bộ sát mép ảnh phải) để tránh gán thừa khi vật đã rời khung hình, đồng thời kiểm tra hướng mũi khối (`yaw`) của xe đỗ ngược chiều để tránh lệch 180°. Ở Phase 2, sau khi gộp Track bằng phím `M`, cần kiểm tra lại toàn bộ danh sách Objects để chắc chắn không bị vỡ Track giữa khúc và đã điền đủ `gid` trong `DETAILS` trước khi xuất file.
