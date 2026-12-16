# Báo cáo cá nhân — Đàm Trần Minh Quang - 2A202603336

## 1. Thông tin thành viên

- Họ tên: Đàm Trần Minh Quang
- MSSV: 2A202603336
- Email: damtranminhquang125@gmail.com
- STT trong nhóm (khớp `3.json`): 3
- Khúc phụ trách (frame): Frame chính `12–17` (6 frame); khúc gán trên CVAT `11–17` (7 frame, gồm frame gối `11` nối với STT 2 và frame gối `17` nối với STT 4)
- Vai trò trong nhóm: Giữ sổ ID (`SO_ID.csv`), kiểm chéo khúc STT 4 (`3 → 4`), đồng bộ sổ nhóm và hoàn thiện 2 tệp ghép nhóm (`nop_bai/p1/nhom.json`, `nop_bai/p2/nhom.json`)

## 2. Phần việc phụ trách

1. **Hiệu chỉnh tiêu chuẩn gán (CP2):** Đối chiếu tiêu chí lọc vật thể (nhìn thấy trong ảnh camera, khoảng cách đến xe ghi hình ≤ 40 m, số điểm LiDAR ≥ 10), cách căn đáy chạm mặt đường, ôm sát thân xe (bỏ gương chiếu hậu/ăng-ten) và quy ước hướng mũi khối trên frame 0 và frame 12.
2. **Phase 1 — Gán cuboid 3D chế độ Shape (`11–17`):** Gán đầy đủ cuboid 3D ở chế độ `Shape` cho toàn bộ 7 frame từ `11` đến `17` (để trống `gid`), thiết lập đầy đủ các thuộc tính `occlusion` (`0`/`1`/`2`), `truncated` (`có`/`không`), `uncertain` (`có`/`không`), lưu bản gốc `nop_bai/p1/goc/3.json` và bản làm việc `nop_bai/p1/3.json`.
3. **Kiểm chéo vòng tròn (`3 → 4`, Phase 1 & Phase 2):** Kiểm tra độc lập khúc `17–24` trong `nop_bai/p1/4.json` và toàn bộ cấu trúc/Track của `nop_bai/p2/4.json` (STT 4 — Nguyễn Hoàng Nhân), đối chiếu frame gối `17` về số lượng vật, nhãn lớp, `gid`, độ lệch kích thước (ngưỡng 15%) và hướng (ngưỡng 15°), ghi nhận chi tiết vào `KIEM_CHEO.md`.
4. **Phase 2 — Gộp Track, cấp `gid` và quản lý sổ `SO_ID.csv`:**
   - Gộp các cuboid của cùng một thực thể xuyên suốt khúc `11–17` thành `CUBOID TRACK` với kích thước `(dài, rộng, cao)` cố định cho từng Track.
   - Quản lý và chuẩn hóa bảng `SO_ID.csv` thống nhất cho cả 25 frame (`0–24`): tiếp nhận đúng `gid` của 13 vật thể chuyển tiếp qua frame gối `11`, cấp mới 2 mã `gid = 19` và `gid = 20` (`nguoi_cap = 3`) cho 2 người đi bộ gần cột biển trạm xe buýt `(H)` bên phải khi đi vào vùng ≤ 40 m tại frame `14`, đồng thời bàn giao danh sách `gid` đang hoạt động tại frame gối `17` cho STT 4.
   - Lưu bản gốc `nop_bai/p2/goc/3.json` và bản sau rà soát `nop_bai/p2/3.json`.
5. **Hoàn thiện sổ nhóm & 2 tệp ghép nhóm toàn chuỗi (`0–24`):**
   - Cập nhật đồng bộ `SO_ID.csv`, `QUYET_DINH.md` và `KIEM_CHEO.md` dựa trên đối chiếu thực tế từ 4 bộ JSON (`1..4.json`), ảnh camera RGB và đám mây điểm LiDAR.

## 3. Đóng góp cụ thể

- **Hiệu chỉnh (frame 0 và 12):**
  - Xác định rõ tại frame 0 và frame 12 các nhóm đối tượng dễ gây nhầm lẫn: (1) xe buýt thùng lớn trắng-đỏ phía trước (có hình người trên biển quảng cáo sau đuôi xe — không gán hình quảng cáo là `Pedestrian`, phân lớp xe là `Truck` với kích thước thực ~9.60 × 2.48 × 2.76 m thay vì co ngắn theo cụm điểm mặt đuôi); (2) xe đạp dựng gốc cây bên phải và dãy giá để xe đạp không có người ngồi — không gán `Cyclist`; (3) các người đi bộ ở sân bên phải tuy còn điểm LiDAR 360° nhưng đã ra ngoài mép phải ảnh camera — không gán.
- **Phase 1 cá nhân (cuboid — khúc `11–17`):**
  - Hoàn thiện tổng cộng **83 cuboid** trên 7 frame (`11..17`) trong `nop_bai/p1/3.json` (giữ nguyên bản gốc `nop_bai/p1/goc/3.json`), cụ thể theo frame: frame 11 (13 khối), frame 12 (13 khối), frame 13 (12 khối), frame 14 (12 khối), frame 15 (12 khối), frame 16 (11 khối), frame 17 (10 khối); theo lớp: `Pedestrian` (50), `Car` (16), `Truck` (7), `Van` (7), `Cyclist` (3).
  - Bao phủ đủ 5 lớp theo đúng thực tế quan sát:
    - `Truck`: 1 xe buýt/xe thùng lớn trắng-đỏ đi cùng chiều `+X` giữa đường (frame 11–17).
    - `Van`: 1 xe van xanh lam VW T4 (`KA-GV 199`) chạy ngược chiều `-X` ở làn trái (frame 11–17).
    - `Car`: 3 xe đỗ dọc lề trái hướng `-X`, gồm hatchback xanh đậm `KA-CT 859` (frame 11–13, `truncated = có` trước khi khuất khỏi camera từ frame 14), Mercedes A-Class `KA-WL 3275` (frame 11–17, `truncated = có` tại frame 17) và Mercedes SLK `KA-PK 59` (frame 11–16, `occlusion = 1..2`, đến frame 17 bị xe `Van` đi ngang che khuất hoàn toàn còn 0 điểm LiDAR). Xe đỗ thứ tư gần lối vào tòa nhà bị xe `Van` che suốt frame 11–17 (< 10 điểm LiDAR) nên không vẽ khối ma trong khúc này.
    - `Cyclist`: 1 người phụ nữ đạp xe ngược chiều `-X` bên trái (frame 11–13, `truncated = có` tại frame 13, ra khỏi khung ảnh camera từ frame 14).
    - `Pedestrian`: cặp 2 người đi bộ cùng chiều `+X` trên vỉa hè trái (frame 11–17), nhóm 3 người đi bộ ngược chiều `-X` trên vỉa hè phải (frame 11–17), người mặc áo trắng ngoài nắng sân phải (frame 11–15, ra khỏi mép phải ảnh từ frame 16), người mặc áo trắng quần đen gần mép phải (frame 11–12, ra khỏi ảnh từ frame 13), và cặp 2 người đi bộ ngược chiều cạnh trạm buýt `(H)` bên phải bắt đầu lọt vào bán kính ≤ 40 m từ frame 14 (frame 14–17, khoảng cách giảm từ 39.9 m xuống 35.9 m với 17–26 điểm LiDAR mỗi người).
  - Căn chỉnh cao độ đáy từng cuboid theo mặt phẳng đường/vỉa hè cục bộ của từng frame (đặc biệt xử lý độ trôi cao độ `z` của dữ liệu point cloud từ frame 14 đến frame 17 để đáy hộp luôn chạm sát mặt đất).
- **Kiểm chéo vòng tròn (`3 → 4`, Phase 1 & Phase 2):**
  - **Phase 1 (`nop_bai/p1/4.json`, `137` shapes):** Rà soát khúc `17–24` của STT 4 và ghi nhận 7 dòng trong `KIEM_CHEO.md` (bỏ sót `Truck`, giữ `Cyclist` / `Car` đỗ thứ nhất / 6 `Pedestrian` sân phải đã ra ngoài vùng nhìn ảnh camera, thiếu 2 `Pedestrian` vỉa hè trái ở `17–18` & 2 `Pedestrian` trạm buýt ở `17–24`, và cần chỉnh `truncated` cho `Car gid = 3`). Đối với các vật chung hợp lệ tại frame gối `17` (`Car` đỗ thứ hai, `Van` xanh lam và nhóm 3 `Pedestrian` vỉa hè phải), độ lệch kích thước và hướng giữa `3.json` và `4.json` trong ngưỡng cho phép. Sau lần cập nhật của STT 4 trên `p1/4.json`, ghi nhận trung thực trong `KIEM_CHEO.md` phần còn tồn đọng (`Truck` mới lấy nửa thân `5.47 m`, vẫn còn khối ngoài vùng camera và chưa bổ sung `gid = 8, 9, 19, 20`) để xử lý triệt để khi ghép `nhom.json`.
  - **Phase 2 (`nop_bai/p2/4.json`):** Bổ sung biên bản `Phase 2 | 3 → 4` vào `KIEM_CHEO.md` ghi nhận rõ `p2/4.json` đang xuất dạng `365 shapes` rời (`0 tracks`), thiếu `gid` ở 7 khối frame `18–20`, trùng `gid = "3"` cho nhiều xe ở frame `21–24`, lệch mã `gid` từ frame `17` (`3→4, 10→8, 11→9, 12→10, 19→11, 20→12`), sót `gid = 4, 8, 9, 19, 20` và giữ các vật đã rời khung ảnh (`gid = 2, 7, 13–18`).
- **Phase 2 cá nhân (`11–17`) & quản lý sổ `SO_ID.csv`:**
  - Gộp toàn bộ 83 khối thành **15 Track** nhất quán trong `nop_bai/p2/3.json` (và bản gốc `nop_bai/p2/goc/3.json`), giữ cố định kích thước `(L, W, H)` trên mỗi Track.
  - Kế thừa chính xác 13 mã `gid` (`1, 2, 3, 4, 6, 7, 8, 9, 10, 11, 12, 13, 14`) tại frame gối `11`; cấp mới 2 mã `gid = 19` và `gid = 20` (`nguoi_cap = 3`) tại frame `14` cho hai người đi bộ cạnh biển trạm buýt `(H)`.
  - Đặt cờ `outside = true` (`Outside (O)`) đúng tại frame đầu tiên vật rời khỏi khung ảnh camera: `gid = 14` tại frame `13`; `gid = 2` và `gid = 7` tại frame `14`; `gid = 13` tại frame `16`; và đặt `occluded = true` (`Occluded (Q)`) cho `gid = 4` tại frame `17` khi bị xe `Van` (`gid = 6`) che khuất 0 điểm LiDAR.
  - Chuẩn hóa đủ 20 dòng trong `SO_ID.csv` (`gid = 1..20`), đồng thời cập nhật lại sau kiểm tra toàn chuỗi: mở rộng `gid = 3` (`Car` đỗ thứ hai) đến hết frame `20` vì vẫn còn hiện diện ở mép trái ảnh `20.jpg` (`outside` tại frame `21`), ghi rõ `gid = 4` bị che khuất ở frame `7` và `17–20`, và làm rõ `gid = 5` đỗ xuôi chiều `+X` (`18..24`, `nguoi_cap = 4`).
- **Hoàn thiện sổ nhóm & 2 tệp ghép nhóm toàn chuỗi (`0–24`):**
  - Cập nhật `QUYET_DINH.md` (chỉnh lại mục `#6` đủ các frame `occluded` của `gid = 4, 13, 19, 20`; bổ sung mục `#9` và `#10` chốt quy chuẩn đồng bộ kích thước/hướng cho `p1/nhom.json` và chuẩn hóa 20 Track cho `p2/nhom.json`) cùng trạng thái xử lý trên toàn bộ bảng `KIEM_CHEO.md`.

## 4. Bằng chứng

- Bản gốc cá nhân: [nop_bai/p1/goc/3.json](../../nop_bai/p1/goc/3.json), [nop_bai/p2/goc/3.json](../../nop_bai/p2/goc/3.json)
- Bản sau sửa cá nhân: [nop_bai/p1/3.json](../../nop_bai/p1/3.json), [nop_bai/p2/3.json](../../nop_bai/p2/3.json)
- Hồ sơ & sổ nhóm: [SO_ID.csv](../../SO_ID.csv) (20 Track `gid = 1–20`, trực tiếp cấp mới `gid = 19, 20` và đồng bộ toàn chuỗi), [QUYET_DINH.md](../../QUYET_DINH.md) (mục `#4, #6, #8, #9, #10`), [KIEM_CHEO.md](../../KIEM_CHEO.md) (các dòng `Phase 1 | 3 → 4`, `Phase 2 | 3 → 4` và trạng thái đồng bộ khi ghép), [TEAM.md](../../TEAM.md) (dòng STT 3 và mục cá nhân).

## 5. Tự đánh giá và bài học rút ra

- **Điểm làm tốt:** Kết hợp chặt chẽ ảnh camera RGB, đám mây điểm LiDAR và đối chiếu cả 3 hình chiếu (Top, Side, Front) giúp phân định chính xác ranh giới góc nhìn camera (giữ đúng `gid = 3` tới hết frame `20` và loại các vật ra ngoài mép ảnh), ranh giới bán kính ≤ 40 m (`gid = 19, 20` vào vùng gán từ frame `14`) và đảm bảo không có cuboid nào dưới `10` điểm LiDAR ở mọi frame hiển thị. Khi ghép bài nhóm, giữ được `0` sai lệch giữa `SO_ID.csv`.
- **Bài học rút ra:** Ngoài kiểm tra sai lệch tại 3 frame gối (`5, 11, 17`), khi ghép thành Track toàn chuỗi cần kiểm tra thêm tính liên tục quỹ đạo frame-to-frame và điểm số LiDAR thực tế ngay tại các frame vừa thoát che khuất (như `gid = 4` ở frame `6` và frame `21` khi xe `Van` vừa đi qua để tránh nhảy tâm hoặc cắt mép điểm nóc xe). Việc cập nhật đồng bộ giữa `SO_ID.csv`, `QUYET_DINH.md` và `KIEM_CHEO.md` giúp toàn bộ quyết định kỹ thuật có đối chiếu minh bạch ở cả bản cá nhân lẫn bản nhóm.
