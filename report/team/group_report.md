# Báo cáo nhóm — Day 26

## 1. Thông tin nhóm

- **Tên nhóm:** Nhóm Nguyễn Thế Anh (K5-L2)
- **Số thành viên:** 4 (theo [TEAM.md](../../TEAM.md))
- **Thành viên, MSSV, khúc frame và vai trò:** xem [TEAM.md](../../TEAM.md) và [PHAN_CONG.md](../../PHAN_CONG.md).

> **Phạm vi báo cáo:** Tình trạng được tổng hợp từ các tệp hiện có trong repository. Các số liệu ghép và kết quả chưa có tệp/bằng chứng tương ứng được ghi là chưa xác minh, không suy đoán.

## 2. Quy trình phối hợp và hiệu chỉnh

[QUYET_DINH.md](../../QUYET_DINH.md) hiện ghi 4 quyết định: chia khúc nhóm 4 theo `0–5`, `5–11`, `11–17`, `17–24`; thống nhất `Truck` cho xe thùng trắng-đỏ (`gid = 1`); thống nhất `Cyclist` cho người đạp xe (`gid = 7`); và chỉ giữ vật trong phạm vi/điều kiện nhìn thấy theo guideline. Repository không lưu riêng các bản gán độc lập của từng thành viên cho frame 0 và 12, nên không thể thống kê số bất đồng ban đầu của hai frame này.

## 3. Số liệu bất đồng trước và sau xử lý

| Phase | Số dòng bất đồng ban đầu | Số dòng sau khi xử lý | Tình trạng xác minh |
|---|---:|---:|---|
| Phase 1 (`khac_biet_p1.csv`) | Chưa xác minh | Chưa xác minh | Không có CSV trong repository; `KIEM_CHEO.md` có 7 phát hiện `3 → 4`, cả 7 vẫn ghi “Chờ chủ khúc sửa”. |
| Phase 2 (`khac_biet_p2.csv`) | Chưa xác minh | Chưa xác minh | Không có CSV và chưa có file ghép Phase 2. |

## 4. Ba ca khó và quyết định liên quan

Các ca dưới đây được trích từ [QUYET_DINH.md](../../QUYET_DINH.md); đây là các quyết định được ghi nhận, không khẳng định chúng là ba ca duy nhất hoặc khó nhất của cả nhóm:

1. **Xe thùng trắng-đỏ giữa đường, `gid = 1`:** chốt `Truck` xuyên suốt chuỗi thay vì `Van`, dựa vào kích thước thân xe lớn và sự nhất quán trong sổ ID.
2. **Người đạp xe ngược chiều, `gid = 7`:** chốt `Cyclist`, dùng một cuboid cho cả người và xe đạp theo guideline.
3. **Vật đi khỏi ảnh camera hoặc vượt vùng gán trong frame 13–24:** chỉ giữ vật còn nhìn thấy, trong phạm vi không quá 40 m và có ít nhất 10 điểm LiDAR; đặt `Outside` khi vật rời vùng gán ở Phase 2.

Ngoài ra, [KIEM_CHEO.md](../../KIEM_CHEO.md) ghi 7 phát hiện Phase 1 ở khúc 17–24 (bỏ sót vật, vật đã ra khỏi ảnh, hướng xe, và thuộc tính `truncated`). Các mục hiện chưa có xác nhận sửa/kiểm lại.

## 5. Tổng hợp đóng góp và tình trạng tệp

- **STT 1 — Nguyễn Thế Anh:** có bản Phase 1 (`nop_bai/p1/1.json`, 102 shape trên frame 0–5) và Phase 2 (`nop_bai/p2/1.json`, 17 Track); phụ trách điều phối, chia khúc và sổ quyết định.
- **STT 2 — Nguyễn Quốc Hưng:** được phân công giữ guideline/ghi quyết định và kiểm chéo STT 3; chưa có `nop_bai/p1/2.json` hay `nop_bai/p2/2.json` trong repository để xác nhận phần gán.
- **STT 3 — Đàm Trần Minh Quang:** có bản Phase 1 (`nop_bai/p1/3.json`) và Phase 2 (`nop_bai/p2/3.json`, 15 Track); quản lý [SO_ID.csv](../../SO_ID.csv), ghi các phát hiện kiểm chéo STT 4 trong [KIEM_CHEO.md](../../KIEM_CHEO.md).
- **STT 4 — Nguyễn Hoàng Nhân:** có bản Phase 1 (`nop_bai/p1/4.json`) và báo cáo cá nhân; phụ trách QC/biên bản/tổng hợp. Chưa có bản Phase 2 của STT 4, bản ghép Phase 1/2 hoặc kết quả lượt kiểm chéo `4 → 1` trong biên bản.

Các đóng góp chi tiết của từng người nằm trong báo cáo cá nhân tại [report/team/](.).

## 6. Nếu làm lại

- Lưu kết quả hiệu chỉnh frame 0/12 và từng lượt kiểm chéo trong sổ ngay tại thời điểm thống nhất; ghi rõ người kiểm, chủ khúc, lỗi, trạng thái trước/sau sửa và người xác nhận.
- Giữ nguyên bản gốc trong `goc/`, cập nhật bản làm việc sau kiểm chéo và ghi rõ lần kiểm lại.
- Chỉ tổng hợp số liệu bất đồng từ các CSV đầu ra thực tế; không thay bằng số phát hiện trong biên bản vì hai nguồn có thể có cách đếm khác nhau.
- Trước khi kết luận hoàn tất, bổ sung đủ tệp cá nhân, ghép `nhom.json` cho cả hai phase và chạy công cụ tự kiểm theo [SUBMISSION.md](../../SUBMISSION.md).

## 7. Trạng thái hoàn tất

Repository hiện **chưa đủ bằng chứng để xác nhận bài nhóm hoàn tất**: thiếu bài STT 2, thiếu Phase 2 của STT 4, thiếu `nop_bai/p1/nhom.json` và `nop_bai/p2/nhom.json`; 7 phát hiện kiểm chéo Phase 1 vẫn chờ sửa. Báo cáo này ghi nhận trạng thái hiện có, không đánh dấu các mục đó là hoàn thành.
