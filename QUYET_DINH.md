# Sổ quyết định

| # | Frame, vật | Câu hỏi | Đã chốt | Người ghi |
|---|---|---|---|---|
| 1 | Toàn chuỗi (0–24), phân chia khúc nhóm 4 | Chia frame theo bảng gốc (5–6–7–10) hay chia đều hơn cho nhóm 4? | Chốt chia đều frame chính `6–6–6–7` (`0–5`, `5–11`, `11–17`, `17–24`, gối 1 frame) và đồng bộ trong `TEAM.md`, `PHOI_HOP.md`, `tools/ghep.py`. | Nguyễn Thế Anh (STT 1) |
| 2 | Frame 0–24, xe buýt thùng trắng-đỏ giữa đường (`gid = 1`) | Phân loại `Van` hay `Truck` cho xe thùng dài ~9–9.6 m, cao ~2.8 m? | Chốt gán nhãn `Truck` xuyên suốt 0–24 theo kích thước thân xe lớn và đồng nhất trong `SO_ID.csv`. | Nguyễn Thế Anh (STT 1) |
| 3 | Frame 0–13, người đạp xe ngược chiều sát hàng xe đỗ bên trái (`gid = 7`) | Gán `Pedestrian` hay `Cyclist`? | Chốt gán 1 cuboid chung cả người và xe đạp với nhãn `Cyclist` theo `GUIDELINE.md`. | Nguyễn Thế Anh (STT 1) |
| 4 | Frame 13–24, vật đi ra khỏi khung ảnh camera hoặc ngoài phạm vi 40 m | Có giữ cuboid khi vật đã ra sau camera (không thấy trong ảnh) hoặc vượt 40 m không? | Chỉ giữ vật nằm trong phạm vi ≤ 40 m, có ≥ 10 điểm LiDAR và còn nhìn thấy trong ảnh camera; vật rời khung đặt `Outside` ở Phase 2. | Đàm Trần Minh Quang (STT 3) |
