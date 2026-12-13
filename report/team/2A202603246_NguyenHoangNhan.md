# Báo cáo cá nhân — Nguyễn Hoàng Nhân

## 1. Thông tin thành viên

- **Họ tên:** Nguyễn Hoàng Nhân
- **MSSV:** 2A202603246
- **STT:** 4
- **Khúc frame chính:** 18–24
- **Khúc gán trên CVAT, gồm frame gối:** 17–24
- **Vai trò:** QC, kiểm chéo và tổng hợp báo cáo

> **Phạm vi bằng chứng:** Báo cáo này được đối chiếu với các tệp đang có trong repository tại thời điểm viết. Repository hiện có phân công, mẫu sổ và bản Phase 1 của STT 4; chưa có `QUYET_DINH.md`, `KIEM_CHEO.md`, `SO_ID.csv`, `nop_bai/p2/4.json` hoặc `nop_bai/p2/nhom.json`. Vì vậy, những chi tiết không xuất hiện trong các tệp đó được ghi là **chưa xác minh được**, không suy đoán thành kết quả đã làm.

## 2. Phần việc phụ trách

Theo [PHAN_CONG.md](../../PHAN_CONG.md), mình phụ trách:

1. Kiểm chéo khúc của người 1 theo vòng kiểm chéo của nhóm.
2. Ghi lỗi kiểm chéo vào `KIEM_CHEO.md`, gồm phase, người kiểm/chủ khúc, frame, vật, vấn đề và trạng thái sửa.
3. Rà các trường hợp lệch kích thước trên 15% hoặc lệch hướng trên 15° ở frame gối; nếu có thì ghi vào các tệp `khac_biet_p1.csv`/`khac_biet_p2.csv`.
4. Tổng hợp báo cáo nhóm và hoàn thiện báo cáo cá nhân.

Trình tự mình cần làm là: **nhận khúc và bản gốc → kiểm các frame gối → kiểm chéo khúc được phân công → ghi lỗi → để chủ khúc sửa → kiểm lại → tổng hợp báo cáo**. Với Phase 2, cần đối chiếu `gid` ở frame gối với người liền trước trước khi cấp hoặc gán ID mới.

## 3. Đóng góp cụ thể

### 3.1. Hiệu chỉnh frame 0 và frame 12

Quy trình chung yêu cầu mỗi thành viên gán độc lập frame 0 và frame 12, sau đó cả nhóm so sánh sự có mặt của vật, lớp, kích thước và hướng; các điểm bất đồng phải được ghi vào `QUYET_DINH.md`.

Trong repository hiện tại chưa có annotation hiệu chỉnh frame 0/12 của cá nhân và chưa có `QUYET_DINH.md`. Do đó mình **không thể xác nhận trung thực** mình đã gán những vật nào, chỗ nào khác với nhóm, hoặc nhóm đã chốt theo phương án nào. Đây là phần cần bổ sung từ lịch sử CVAT hoặc biên bản nhóm trước khi nộp bản cuối.

### 3.2. Phase 1 — khúc 17–24

File [nop_bai/p1/4.json](../../nop_bai/p1/4.json) là bản làm việc của STT 4; [nop_bai/p1/goc/4.json](../../nop_bai/p1/goc/4.json) là bản gốc để đối chiếu. File hiện có bao phủ frame 15–24, trong đó frame 17–24 thuộc khúc gối và khúc chính của mình.

Các loại vật thể hiện có trong khúc 17–24 là:

- `Pedestrian` — người đi bộ;
- `Cyclist` — người đi xe đạp;
- `Car` — ô tô;
- `Van` — xe van.

Số lượng shape trong bản `4.json` theo frame là: frame 17: 13; 18: 14; 19: 14; 20: 14; 21: 13; 22: 14; 23: 13; 24: 13. Bản JSON không đánh dấu shape nào `occluded` hoặc `outside` trong các frame này; cũng không ghi nhận rotation khác 0 trong phần shape của khúc này.

Tệp hiện tại không có nhật ký thao tác hoặc biên bản nên **chưa xác định được vật nào là ca khó nhất**, cũng không thể khẳng định mình đã xử lý một vật bị che/đứng sát nhau/nhìn thấy một phần theo cách nào. Cách xử lý đúng theo guideline là xem cả ba hình chiếu và ảnh camera, vẽ theo kích thước thật thay vì co theo phần điểm nhìn thấy, ước lượng từ frame rõ nhất, đồng thời ghi `occlusion`, `truncated` và `uncertain` phù hợp.

### 3.3. Cách đặt hướng và kích thước

Mình áp dụng quy ước: hướng của cuboid theo đầu xe hoặc mặt người; nếu khó nhận biết thì đối chiếu hướng di chuyển ở frame trước/sau. Kích thước được đặt ôm sát thân vật, đáy chạm mặt đường và không co lại chỉ vì vật bị che.

- **Pedestrian:** lấy trục thân/ngực và hướng mặt hoặc hướng di chuyển làm hướng chính; không tính phần điểm rời ngoài thân.
- **Cyclist:** gán một cuboid cho cả người và xe đạp; hướng theo trục xe và hướng di chuyển.
- **Car/Van:** hướng theo đầu xe, trục dọc thân xe và chuyển động giữa các frame; phân biệt lớp theo hình dáng xe, không đổi lớp chỉ vì góc nhìn.

Khi QC, mình dùng ngưỡng của nhóm: kích thước lệch quá 15% hoặc hướng lệch quá 15° thì ghi lỗi để chủ khúc sửa. Tuy nhiên, trong repo chưa có `KIEM_CHEO.md`/`khac_biet_p1.csv`, nên chưa có số liệu để kết luận đã phát hiện bao nhiêu lỗi.

### 3.4. Kiểm chéo

Theo vòng phân công, STT 4 kiểm khúc của STT 1. Repository chưa có annotation của STT 1 và chưa có `KIEM_CHEO.md`, vì vậy chưa thể nêu chính xác frame, vật, loại lỗi hoặc xác nhận bạn ấy đã sửa. Không nên điền các chi tiết này nếu chưa lấy lại từ CVAT hoặc biên bản gốc.

### 3.5. Phase 2 — Track và `gid`

Repository chưa có `nop_bai/p2/4.json`, `nop_bai/p2/goc/4.json`, `nop_bai/p2/nhom.json` hoặc `SO_ID.csv`. Vì vậy chưa thể xác nhận mình đã gộp Track nào, đã nhận `gid` ở frame 17 từ Minh Quang ra sao, hoặc có trường hợp vật bị che/ra khỏi vùng hay không.

Quy trình đúng cần là: giữ cùng một Track và `gid` cho cùng một vật qua các frame; ở frame 17 đối chiếu `gid` của vật nối từ khúc STT 3 trước khi cấp số mới; dùng `Occluded` khi vật bị che hẳn nhưng vẫn là vật cũ; dùng `Outside` khi vật ra khỏi vùng gán; sau đó kiểm tra lại màu instance để phát hiện Track bị đổi.

## 4. Bằng chứng và dòng đã ghi

| Tệp cần đối chiếu | Bằng chứng hiện có |
|---|---|
| `KIEM_CHEO.md` | Chưa tồn tại trong repository; chưa có dòng nào có thể trích dẫn. |
| `SO_ID.csv` | Chưa tồn tại trong repository; chưa có dòng `gid` nào có thể trích dẫn. |
| `QUYET_DINH.md` | Chưa tồn tại trong repository; chưa có dòng quyết định frame 0/12 nào có thể trích dẫn. |

Bằng chứng có thể kiểm tra được hiện nay là [PHAN_CONG.md](../../PHAN_CONG.md) (phân công STT 4 và vòng kiểm chéo), [GUIDELINE.md](../../GUIDELINE.md) (quy tắc lớp, hướng, kích thước và tracking), [nop_bai/p1/4.json](../../nop_bai/p1/4.json) và [nop_bai/p1/goc/4.json](../../nop_bai/p1/goc/4.json) (annotation Phase 1 của STT 4).

## 5. Tự đánh giá và bài học

### Điều mình làm tốt

- Nắm đúng vai trò QC, khúc phụ trách 18–24 và frame gối 17.
- Biết cần kiểm cả lớp, kích thước, hướng, occlusion/truncated và sự liên tục của vật thay vì chỉ đếm số cuboid.
- Giữ nguyên bản gốc trong thư mục `goc/` để làm mốc đánh giá.
- Biết tách kết quả đã có bằng chứng khỏi những nội dung chưa thể xác nhận.

### Điều làm chưa tốt lúc đầu

- Chưa bảo đảm các sổ nhóm (`KIEM_CHEO.md`, `SO_ID.csv`, `QUYET_DINH.md`) được chép vào thư mục gốc và cập nhật ngay sau mỗi lần thống nhất.
- Chưa lưu đầy đủ bằng chứng cho frame 0/12, các lần kiểm chéo và việc nhận `gid` ở frame 17.
- Chưa hoàn thiện file Phase 2 của cá nhân nên phần Track/`gid` chưa thể kiểm chứng.

### Nếu làm lại

Mình sẽ chụp/lưu lại từng ca bất đồng ngay tại frame đang kiểm, ghi ngay một dòng vào sổ tương ứng, ghi rõ trạng thái trước/sau sửa và kiểm lại sau khi chủ khúc cập nhật. Trước khi kết thúc sẽ chạy kiểm tra, đối chiếu đủ file `goc/`, file nhóm và các sổ bằng chứng để báo cáo có thể truy ngược đến từng dòng cụ thể.
