# Báo cáo cá nhân — Đàm Trần Minh Quang - 2A202603336

## 1. Thông tin thành viên

- Họ tên: Đàm Trần Minh Quang
- MSSV: 2A202603336
- Email:
- STT trong nhóm (khớp `3.json`): 3
- Khúc phụ trách (frame): Frame chính `12–17` (6 frame); khúc gán trên CVAT `11–17` (7 frame, gồm frame gối `11` nối với STT 2 và frame gối `17` nối với STT 4)
- Vai trò trong nhóm: Giữ sổ ID (`SO_ID.csv`) và kiểm chéo khúc của STT 4 (`3 → 4`)

## 2. Phần việc phụ trách

1. **Hiệu chỉnh tiêu chuẩn gán (CP2):** Đối chiếu tiêu chí lọc vật thể (nhìn thấy trong ảnh camera, khoảng cách đến xe ghi hình ≤ 40 m, số điểm LiDAR ≥ 10), cách căn đáy chạm mặt đường, ôm sát thân xe (bỏ gương chiếu hậu/ăng-ten) và quy ước hướng mũi khối trên frame 0 và frame 12.
2. **Phase 1 — Gán cuboid 3D chế độ Shape (`11–17`):** Gán đầy đủ cuboid 3D ở chế độ `Shape` cho toàn bộ 7 frame từ `11` đến `17` (để trống `gid`), thiết lập đầy đủ các thuộc tính `occlusion` (`0`/`1`/`2`), `truncated` (`có`/`không`), `uncertain` (`có`/`không`), lưu bản gốc `nop_bai/p1/goc/3.json` và bản làm việc `nop_bai/p1/3.json`.
3. **Kiểm chéo vòng tròn (`3 → 4`):** Kiểm tra độc lập khúc `17–24` trong `nop_bai/p1/4.json` của STT 4 (Nguyễn Hoàng Nhân), đối chiếu frame gối `17` về số lượng vật, nhãn lớp, độ lệch kích thước (ngưỡng 15%) và độ lệch hướng (ngưỡng 15°), ghi nhận cụ thể 7 mục cần chỉnh sửa vào `KIEM_CHEO.md`.
4. **Phase 2 — Gộp Track, cấp `gid` và quản lý sổ `SO_ID.csv`:**
   - Gộp các cuboid của cùng một thực thể xuyên suốt khúc `11–17` thành `CUBOID TRACK` với kích thước `(dài, rộng, cao)` cố định cho từng Track.
   - Quản lý và lập bảng `SO_ID.csv` thống nhất cho chuỗi 25 frame: tiếp nhận đúng `gid` của 13 vật thể chuyển tiếp qua frame gối `11`, cấp mới 2 mã `gid = 19` và `gid = 20` (`nguoi_cap = 3`) cho 2 người đi bộ gần cột biển trạm xe buýt `(H)` bên phải khi đi vào vùng ≤ 40 m tại frame `14`, đồng thời bàn giao danh sách `gid` đang hoạt động tại frame gối `17` cho STT 4.
   - Lưu bản gốc `nop_bai/p2/goc/3.json` và bản sau rà soát `nop_bai/p2/3.json`.

## 3. Đóng góp cụ thể

- **Hiệu chỉnh (frame 0 và 12):**
  - Xác định rõ tại frame 0 và frame 12 các nhóm đối tượng dễ gây nhầm lẫn: (1) xe buýt thùng lớn trắng-đỏ phía trước (có hình người trên biển quảng cáo sau đuôi xe — không gán hình quảng cáo là `Pedestrian`, phân lớp xe là `Truck` với kích thước thực ~9.60 × 2.48 × 2.76 m thay vì co ngắn theo cụm điểm mặt đuôi); (2) xe đạp dựng gốc cây bên phải và dãy giá để xe đạp không có người ngồi — không gán `Cyclist`; (3) các người đi bộ ở sân bên phải tuy còn điểm LiDAR 360° nhưng đã ra ngoài mép phải ảnh camera — không gán.
- **Phase 1 (cuboid — khúc `11–17`):**
  - Hoàn thiện tổng cộng **83 cuboid** trên 7 frame (`11..17`), cụ thể: frame 11 (13 khối), frame 12 (13 khối), frame 13 (12 khối), frame 14 (12 khối), frame 15 (12 khối), frame 16 (11 khối), frame 17 (10 khối).
  - Bao phủ đủ 5 lớp theo đúng thực tế quan sát:
    - `Truck`: 1 xe buýt/xe thùng lớn trắng-đỏ đi cùng chiều `+X` giữa đường (frame 11–17).
    - `Van`: 1 xe van xanh lam VW T4 (`KA-GV 199`) chạy ngược chiều `-X` ở làn trái (frame 11–17).
    - `Car`: 3 xe đỗ dọc lề trái hướng `-X`, gồm hatchback xanh đậm `KA-CT 859` (frame 11–13, `truncated = có` trước khi khuất khỏi camera từ frame 14), Mercedes A-Class `KA-WL 3275` (frame 11–17, `truncated = có` tại frame 17) và Mercedes SLK `KA-PK 59` (frame 11–16, `occlusion = 1..2`, đến frame 17 bị xe `Van` đi ngang che khuất hoàn toàn còn 0 điểm LiDAR). Xe đỗ thứ tư gần lối vào tòa nhà bị xe `Van` che suốt frame 11–17 (< 10 điểm LiDAR) nên không vẽ khối ma trong khúc này.
    - `Cyclist`: 1 người phụ nữ đạp xe ngược chiều `-X` bên trái (frame 11–13, `truncated = có` tại frame 13, ra khỏi khung ảnh camera từ frame 14).
    - `Pedestrian`: cặp 2 người đi bộ cùng chiều `+X` trên vỉa hè trái (frame 11–17), nhóm 3 người đi bộ ngược chiều `-X` trên vỉa hè phải (frame 11–17), người mặc áo trắng ngoài nắng sân phải (frame 11–15, ra khỏi mép phải ảnh từ frame 16), người mặc áo trắng quần đen gần mép phải (frame 11–12, ra khỏi ảnh từ frame 13), và cặp 2 người đi bộ ngược chiều cạnh trạm buýt `(H)` bên phải bắt đầu lọt vào bán kính ≤ 40 m từ frame 14 (frame 14–17, khoảng cách giảm từ 39.9 m xuống 35.9 m với 17–26 điểm LiDAR mỗi người).
  - Căn chỉnh cao độ đáy từng cuboid theo mặt phẳng đường/vỉa hè cục bộ của từng frame (đặc biệt xử lý độ trôi cao độ `z` của dữ liệu point cloud từ frame 14 đến frame 17 để đáy hộp luôn chạm sát mặt đất).
- **Kiểm chéo & sửa lỗi (`3 → 4`):**
  - Rà soát `nop_bai/p1/4.json` của STT 4 trên khúc `17–24` và ghi 7 dòng biên bản chi tiết vào `KIEM_CHEO.md`: phát hiện `4.json` thiếu khối `Truck` giữa đường (frame 17–24), vẫn gán các vật đã đi ra ngoài vùng nhìn của ảnh camera (`Cyclist`, `Car` đỗ thứ nhất và nhóm `Pedestrian` sân phải ở frame 17–24), thiếu 2 `Pedestrian` vỉa hè trái (frame 17–18) cùng 2 `Pedestrian` gần biển trạm buýt `(H)` (frame 17–24), và cần bật `truncated = có` cho `Car` đỗ thứ hai tại frame 17.
  - Đối với các vật chung hợp lệ tại frame gối `17` (`Car` đỗ thứ hai, `Van` xanh lam và nhóm 3 `Pedestrian` đi ngược chiều vỉa hè phải), độ lệch kích thước và hướng giữa `3.json` và `4.json` đều nằm trong ngưỡng cho phép (≤ 15% và ≤ 15°).
- **Phase 2 (tracking & `gid`):**
  - Gộp toàn bộ 83 khối thành **15 Track** nhất quán trong `nop_bai/p2/3.json` (và bản gốc `nop_bai/p2/goc/3.json`), giữ cố định kích thước `(L, W, H)` trên mỗi Track.
  - Kế thừa chính xác 13 mã `gid` (`1, 2, 3, 4, 6, 7, 8, 9, 10, 11, 12, 13, 14`) tại frame gối `11`; cấp mới 2 mã `gid = 19` và `gid = 20` (`nguoi_cap = 3`) tại frame `14` cho hai người đi bộ cạnh biển trạm buýt `(H)`.
  - Đặt cờ `outside = true` (`Outside (O)`) đúng tại frame đầu tiên vật rời khỏi khung ảnh camera: `gid = 14` tại frame `13`; `gid = 2` và `gid = 7` tại frame `14`; `gid = 13` tại frame `16`.
  - Đặt cờ `occluded = true` (`Occluded (Q)`) cho Track `gid = 4` (xe Mercedes SLK `KA-PK 59`) tại frame `17` khi xe tạm thời bị chiếc `Van` (`gid = 6`) che khuất hoàn toàn (0 điểm LiDAR) trước khi xuất hiện trở lại ở khúc `18–24`, giúp Track không bị đứt đoạn qua điểm nối frame 17.
  - Cập nhật đầy đủ 20 dòng dữ liệu chuẩn cột `gid,lop,mo_ta,frame_dau,frame_cuoi,nguoi_cap` trong `SO_ID.csv`.

## 4. Bằng chứng

- Bản gốc cá nhân: [nop_bai/p1/goc/3.json](../../nop_bai/p1/goc/3.json), [nop_bai/p2/goc/3.json](../../nop_bai/p2/goc/3.json)
- Bản sau sửa: [nop_bai/p1/3.json](../../nop_bai/p1/3.json), [nop_bai/p2/3.json](../../nop_bai/p2/3.json)
- Ghi nhận sổ nhóm: [SO_ID.csv](../../SO_ID.csv) (toàn bộ bảng mã `gid` 1–20, trong đó trực tiếp cấp mới `gid = 19, 20`), [KIEM_CHEO.md](../../KIEM_CHEO.md) (7 mục kiểm chéo `Phase 1 | 3 → 4`), [TEAM.md](../../TEAM.md) (dòng thành viên STT 3 và mục đóng góp cá nhân).

## 5. Tự đánh giá và bài học rút ra

- **Điểm làm tốt:** Kết hợp chặt chẽ cả hai nguồn dữ liệu ảnh camera RGB và đám mây điểm LiDAR trên đủ 3 hình chiếu (Top, Side, Front), nhờ đó lọc chính xác ranh giới góc nhìn camera (loại bỏ các cụm điểm LiDAR nằm ngoài mép ảnh ở frame 13–17) và ranh giới bán kính 40 m (phát hiện đúng thời điểm cặp người đi bộ gần trạm buýt vào vùng gán ở frame 14). Phân biệt đúng cờ `Occluded (Q)` của Track ở frame 0 điểm với thuộc tính `occlusion (0/1/2)` và cờ `Outside (O)` khi vật rời vùng gán.
- **Bài học rút ra:** Trong dữ liệu chuỗi 3D đã biến đổi tọa độ, cao độ mặt đường `z` vẫn có thể trôi nhẹ giữa các frame (đặc biệt giai đoạn frame 14–17), nên ở mọi frame đều phải kiểm tra hình chiếu hông (Side view) để đáy khối luôn tiếp xúc đúng mặt đường thay vì sao chép nguyên tọa độ `z` cố định. Ngoài ra, việc lập `SO_ID.csv` rõ mô tả vị trí/màu sắc ngay từ đầu giúp quá trình truyền `gid` qua các frame gối `5, 11, 17` nhanh và tránh tráo ID khi nhiều người đi bộ đi sát nhau.
