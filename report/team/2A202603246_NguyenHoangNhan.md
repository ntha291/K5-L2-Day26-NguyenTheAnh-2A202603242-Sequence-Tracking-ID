# Báo cáo cá nhân — Nguyễn Hoàng Nhân

## 1. Thông tin thành viên

- **Họ tên:** Nguyễn Hoàng Nhân
- **MSSV:** 2A202603246
- **STT trong nhóm:** 4
- **Frame chính theo phân công:** 18–24
- **Khúc gán CVAT gồm frame gối:** 17–24
- **Vai trò:** QC, kiểm chéo và tổng hợp báo cáo

## 2. Phần việc phụ trách

Theo [PHAN_CONG.md](../../PHAN_CONG.md), tôi phụ trách:

1. Ghi biên bản kiểm chéo vào `KIEM_CHEO.md`.
2. Kiểm chéo khúc của người 1 theo vòng kiểm chéo của nhóm.
3. Rà các trường hợp lệch kích thước trên 15% hoặc lệch hướng trên 15° ở các frame gối, sau đó ghi nhận vào `khac_biet_p1.csv` và `khac_biet_p2.csv` nếu có.
4. Tổng hợp báo cáo nhóm và hoàn thiện báo cáo cá nhân.

## 3. Đóng góp cụ thể

### 3.1. Hiệu chỉnh frame 0 và frame 12

Quy trình của bài yêu cầu mỗi thành viên gán độc lập frame 0 và frame 12, sau đó thống nhất lớp, kích thước, hướng và quy ước thuộc tính trong `QUYET_DINH.md`. Trong trạng thái repo hiện tại chưa có `QUYET_DINH.md` ở thư mục gốc và cũng chưa có dữ liệu hiệu chỉnh của cá nhân để đối chiếu, nên chưa thể xác nhận số điểm bất đồng hoặc các quyết định đã chốt.

### 3.2. Phase 1 — cuboid

Đã có bản annotation cá nhân của STT 4:

- `nop_bai/p1/4.json`: bản làm việc.
- `nop_bai/p1/goc/4.json`: bản gốc cá nhân.

Kết quả kiểm tra cấu trúc tĩnh trên `4.json`:

| Hạng mục | Kết quả |
|---|---:|
| Số shape | 133 |
| Khoảng frame xuất hiện | 15–24 |
| Số track trong file | 1 |
| Nhãn `Car` | 26 |
| Nhãn `Van` | 10 |
| Nhãn `Pedestrian` | 87 |
| Nhãn `Cyclist` | 10 |
| Shape có `gid` khác rỗng | 0 |
| Shape có rotation khác 0 | 0 |

File thực tế bao phủ frame 15–24, rộng hơn khúc chính 18–24 và khúc gối 17–24 trong phân công. Khi ghép chính thức cần kiểm tra lại việc giữ frame gối để tránh trùng hoặc thiếu annotation.

### 3.3. Kiểm chéo và kiểm hướng/kích thước

Nguyên tắc kiểm tra được áp dụng theo rubric: đối chiếu các frame gối, đánh dấu trường hợp kích thước lệch quá 15% hoặc hướng lệch quá 15°, rồi ghi người kiểm, chủ khúc, frame, vật, vấn đề và trạng thái sửa vào `KIEM_CHEO.md`.

Ở trạng thái repo được kiểm tra, chưa có `KIEM_CHEO.md`, `khac_biet_p1.csv`, `khac_biet_p2.csv` hoặc annotation của người 1, nên chưa đủ dữ liệu để kết luận về bất đồng giữa hai người. Kết quả `rotation = 0` trong file của STT 4 chỉ phản ánh file cá nhân, không phải kết quả so sánh hướng giữa các thành viên.

### 3.4. Phase 2 — tracking và `gid`

Repo chưa có `nop_bai/p2/4.json` và `nop_bai/p2/goc/4.json`, chưa có `SO_ID.csv` ở thư mục gốc và chưa có `nop_bai/p2/nhom.json`. Vì vậy phần tracking, nối Track qua frame và kiểm tra `gid` chưa có bằng chứng để báo cáo hoàn thành. Cần bổ sung các file này sau khi nhóm thực hiện Phase 2 và giữ nguyên bản gốc trong thư mục `goc/`.

## 4. Bằng chứng đã kiểm tra

- Phân công và vai trò: [PHAN_CONG.md](../../PHAN_CONG.md).
- Quy định, tiêu chí và ngưỡng QC: [RUBRIC.md](../../RUBRIC.md), [RULES.md](../../RULES.md).
- Hướng dẫn gán và ghép: [GUIDELINE.md](../../GUIDELINE.md), [HUONG_DAN.md](../../HUONG_DAN.md).
- Bản Phase 1 cá nhân: `nop_bai/p1/4.json`.
- Bản gốc Phase 1: `nop_bai/p1/goc/4.json`.
- Công cụ tự kiểm: `tools/kiem_tra.py`.

Các hạng mục còn thiếu để hoàn thiện hồ sơ nhóm: `TEAM.md` cần điền đủ thông tin thành viên, `QUYET_DINH.md`, `KIEM_CHEO.md`, `SO_ID.csv`, toàn bộ file cá nhân còn lại, file ghép Phase 1/Phase 2 và báo cáo nhóm đã điền số liệu.

## 5. Tự đánh giá và bài học rút ra

Tôi đã nắm được vai trò QC: cần kiểm tra theo frame gối, phân biệt lỗi kích thước với lỗi hướng, ghi lại lỗi cụ thể trước khi sửa và không sửa bản gốc trong `goc/`. Bài học quan trọng là mọi kết luận QC phải dựa trên cặp annotation có thể đối chiếu; không thể suy ra kết quả kiểm chéo chỉ từ một file cá nhân. Trước khi nộp, nhóm cần ghép đủ dữ liệu, xử lý từng dòng bất đồng, cập nhật biên bản và chạy lại `tools/kiem_tra.py` cho Phase 2.
