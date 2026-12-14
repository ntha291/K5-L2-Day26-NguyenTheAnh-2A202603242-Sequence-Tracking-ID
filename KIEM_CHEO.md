# Biên bản kiểm chéo

| Phase | Người kiểm → chủ khúc | Frame | Vật | Vấn đề | Đã sửa |
|---|---|---|---|---|---|
| Phase 1 | 3 → 4 | 17–24 | `Truck` (`x ≈ 37–45, y ≈ 0.5`) | Bỏ sót xe buýt/xe thùng lớn trắng-đỏ phía trước giữa đường (cách xe ghi hình ~23–24 m ≤ 40 m, ~480–545 điểm LiDAR) | Chờ chủ khúc sửa |
| Phase 1 | 3 → 4 | 17–24 | `Cyclist` (`x ≈ 11.7 → 4.2, y ≈ 4.2`) | Vật đã đi khuất ra sau lưng camera từ frame 14 (không còn nhìn thấy trong ảnh camera `17.jpg`–`24.jpg`), cần xóa khỏi khúc 17–24 theo mục 1 `GUIDELINE.md` | Chờ chủ khúc sửa |
| Phase 1 | 3 → 4 | 17–21 | `Car` đỗ thứ nhất (`x ≈ 15.2, y ≈ 6.6`) | Xe đỗ đầu tiên đã ra khỏi khung ảnh camera sau frame 13 và mũi khối đang đặt `rz ≈ 0` ngược chiều đầu xe (`-X`, `rz ≈ -3.13`) | Chờ chủ khúc sửa |
| Phase 1 | 3 → 4 | 17–24 | Nhóm `Pedestrian` sân phải (`x ≈ 16.5–25.3, y ≈ -4.6..-8.4`) | 6 khối người đi bộ ở sân phải đã ra khỏi mép phải ảnh camera trước frame 16 (không nhìn thấy trong ảnh camera ở khúc 17–24) | Chờ chủ khúc sửa |
| Phase 1 | 3 → 4 | 17–18 | 2 `Pedestrian` vỉa hè trái (`x ≈ 24.7, y ≈ 8.6 & 9.2`) | Còn nhìn thấy ở mép trái ảnh camera frame 17–18 (~135–184 điểm LiDAR) nhưng chưa gán cuboid | Chờ chủ khúc sửa |
| Phase 1 | 3 → 4 | 17–24 | 2 `Pedestrian` cạnh biển trạm buýt `(H)` (`x ≈ 49.4 → 47.5, y ≈ -5.5 & -6.4`) | Đã vào phạm vi ≤ 40 m (35.8 m → 28.4 m) và có ≥ 10 điểm LiDAR mỗi người, nhìn thấy rõ trên vỉa hè phải nhưng chưa gán | Chờ chủ khúc sửa |
| Phase 1 | 3 → 4 | 17 | `Car` đỗ thứ hai (`x ≈ 23.1, y ≈ 6.5`) | Xe bị cắt một nửa ở mép trái ảnh camera frame 17, cần chuyển thuộc tính `truncated` từ `không` sang `có` | Chờ chủ khúc sửa |
