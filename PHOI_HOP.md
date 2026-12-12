# Quy trình chia việc và đồng thuận

## 1. Vai trò và bộ sổ

Mỗi người giữ một vai chính (4 vai đầu). Với **nhóm 4 người**, người giữ vai **QC** kiêm thêm viết báo cáo và kiểm hướng/kích thước. Với **nhóm 5–6 người**, chia riêng hai vai bổ sung bên dưới.

| Vai | Giữ gì |
|---|---|
| Trưởng nhóm | `TEAM.md`, ghép tệp, quản lý repo nhóm |
| Giữ guideline | `QUYET_DINH.md`: ca khó, cách chốt, frame ví dụ |
| Giữ sổ ID | `SO_ID.csv`: `gid`, lớp, mô tả (màu/vị trí), frame đầu, frame cuối, người cấp |
| QC | `KIEM_CHEO.md`: biên bản kiểm chéo |
| (Nhóm 5–6) Kiểm hướng và kích thước | Rà lệch kích thước/hướng ở các frame gối và trong `khac_biet*.csv` |
| (Nhóm 5–6) Viết báo cáo | Tổng hợp `report/team/group_report.md` |

Ngay trong phút 0–20, trưởng nhóm điền `TEAM.md` (STT `1..n` khớp tên tệp `1.json..n.json`) và chép `QUYET_DINH.md`, `SO_ID.csv`, `KIEM_CHEO.md` từ thư mục `mau/` ra **thư mục gốc** của repo.

## 2. Hiệu chỉnh trước khi chia (phút 20–40)

Cả nhóm gán độc lập **frame 0 và frame 12**, đặt cạnh nhau, đếm số vật mỗi người gán, so lớp, hướng và kích thước.
Mỗi chỗ khác nhau ghi một dòng vào `QUYET_DINH.md`. Chốt xong mới chia khúc làm Phase 1.

## 3. Chia khúc (frame tính theo CVAT, 0–24)

Với nhóm 4 người hiện tại, nhóm chọn chia **frame chính** theo tỷ lệ 6–6–6–7 để phủ đủ 25 frame. Khúc gán trên CVAT vẫn gối **1 frame** để hai người cạnh nhau đối chiếu độc lập. Frame gối tính thêm ngoài số frame chính; khi ghép, frame gối thuộc người trước.

| Người (`STT`) | Frame chính (số frame) | Khúc gán trên CVAT, gồm frame gối |
|---|---:|---:|
| 1 | 0–5 (6) | 0–5 |
| 2 | 6–11 (6) | 5–11 |
| 3 | 12–17 (6) | 11–17 |
| 4 | 18–24 (7) | 17–24 |

Như vậy người 2, 3, 4 gán thêm một frame gối để so với người trước; các frame gối là 5, 11, 17. `tools/ghep.py` dùng phạm vi gán ở cột cuối để so sánh và chỉ giữ frame chính của mỗi người khi ghép.

Với nhóm 5–6 người, giữ cách chia mặc định dưới đây (các khúc kề nhau gối 1 frame):

| Người (`STT`) | Nhóm 5 | Nhóm 6 |
|---|---|---|
| 1 | 0–3 | 0–3 |
| 2 | 3–7 | 3–6 |
| 3 | 7–11 | 6–9 |
| 4 | 11–16 | 9–12 |
| 5 | 16–24 | 12–17 |
| 6 | | 17–24 |

## 4. Đồng thuận sau khi gán

1. **Frame gối nhau:** hai người cạnh nhau so từng vật: có/không, lớp, kích thước lệch quá 15%, hướng lệch quá 15°.
2. **Kiểm chéo:** người `k` kiểm khúc của người `k+1` (người cuối kiểm người `1`), ghi lỗi vào `KIEM_CHEO.md` gồm frame, vật, vấn đề và trạng thái sửa. Chủ khúc tự sửa.
3. **Bất đồng:** theo [GUIDELINE.md](GUIDELINE.md); guideline chưa nói thì xem lại ảnh và point cloud, biểu quyết, người giữ guideline chốt và ghi vào `QUYET_DINH.md`.
4. **Phase 2 (`gid`):** dùng số nguyên dương liên tiếp (`1`, `2`, `3`..., không thêm số 0 ở đầu). Người 1 cấp `gid` cho khúc của mình; người kế tiếp nhận `gid` của vật có mặt ở frame gối nhau, rồi mới cấp số mới. Mọi số mới đều ghi vào `SO_ID.csv`, ví dụ:
   ```csv
   gid,lop,mo_ta,frame_dau,frame_cuoi,nguoi_cap
   1,Car,sedan trang ben trai gan xe ghi hinh,0,24,1
   ```
5. **Ghép:** trưởng nhóm chạy `tools/ghep.py` (xem [HUONG_DAN.md](HUONG_DAN.md)), mở `khac_biet_p1.csv` (Phase 2: `khac_biet_p2.csv`), xử lý từng dòng rồi ghép lại.
6. **Giữ tệp gốc:** mỗi người xuất bản của mình vào `nop_bai/p1/goc/` (và `nop_bai/p2/goc/`) **trước** khi sửa theo kiểm chéo (để chấm điểm cá nhân).
