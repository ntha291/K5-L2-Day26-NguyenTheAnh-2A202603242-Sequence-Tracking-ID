# Báo cáo cá nhân — Nguyễn Thế Anh (2A202603242)

## 1. Thông tin thành viên

- **Họ tên:** Nguyễn Thế Anh
- **MSSV:** 2A202603242
- **Email:** ntheanh291@gmail.com
- **STT trong nhóm (khớp `<số>.json`):** 1
- **Khúc phụ trách (frame):** 0–5 (6 frame chính; frame 5 là frame gối đối chiếu với STT 2)
- **Vai trò trong nhóm:** Trưởng nhóm

> **Phạm vi bằng chứng:** Báo cáo này tổng hợp đầy đủ các phần việc đã hoàn thành của STT 1 ở cả Phase 1 và Phase 2 dựa trên các tệp hiện có trong repository. Những bước phụ thuộc bài nộp còn thiếu của thành viên khác (kiểm chéo khúc STT 2, ghép `nhom.json` cho Phase 1 & Phase 2) được ghi rõ trạng thái đang chờ đồng đội.

## 2. Phần việc phụ trách

Theo [TEAM.md](../../TEAM.md) và [PHAN_CONG.md](../../PHAN_CONG.md), phần việc của STT 1 (Trưởng nhóm) gồm:

1. Khởi tạo repo nhóm, quản lý [TEAM.md](../../TEAM.md), lập bảng phân công [PHAN_CONG.md](../../PHAN_CONG.md), tạo [QUYET_DINH.md](../../QUYET_DINH.md) và đồng bộ cấu hình chia khúc trong `tools/ghep.py`.
2. Gán nhãn 3D cuboid (Phase 1, chế độ Shape) cho khúc frame **0–5** (gồm frame gối 5 với STT 2), lưu bản gốc `nop_bai/p1/goc/1.json` và bản làm việc `nop_bai/p1/1.json`.
3. Kiểm chéo khúc của STT 2 (Nguyễn Quốc Hưng, frame 5–11) theo vòng kiểm chéo `1 → 2 → 3 → 4 → 1`.
4. Ở Phase 2, gộp các cuboid thành Track trên khúc **0–5**, cấp và đồng bộ `gid` theo [SO_ID.csv](../../SO_ID.csv), lưu bản gốc `nop_bai/p2/goc/1.json` và bản làm việc `nop_bai/p2/1.json`.
5. Chạy `tools/ghep.py` để ghép bài nhóm ở Phase 1 & Phase 2, rà `khac_biet_p1.csv` / `khac_biet_p2.csv`, tạo `nhom.json`, chạy `tools/kiem_tra.py` và nộp mốc bài nhóm.

## 3. Đóng góp cụ thể

### 3.1. Thiết lập nhóm và điều phối

- Tạo repo nhóm, cập nhật [TEAM.md](../../TEAM.md) và lập bảng phân công chi tiết trong [PHAN_CONG.md](../../PHAN_CONG.md) (commit `c22f4cd`).
- Thống nhất điều chỉnh bảng chia frame đều cho nhóm 4 người (`0–5`, `5–11`, `11–17`, `17–24`) và đồng bộ giữa [TEAM.md](../../TEAM.md), [PHOI_HOP.md](../../PHOI_HOP.md), [PHAN_CONG.md](../../PHAN_CONG.md), [HUONG_DAN.md](../../HUONG_DAN.md) và [tools/ghep.py](../../tools/ghep.py) (commit `f668f01`).
- Khởi tạo [QUYET_DINH.md](../../QUYET_DINH.md) ở thư mục gốc ghi nhận các quy ước đã chốt của nhóm (chia khúc nhóm 4, phân loại `Truck` cho `gid = 1`, `Cyclist` cho `gid = 7`, phạm vi ≤ 40 m và hiển thị trong ảnh camera).

### 3.2. Hiệu chỉnh (frame 0 và frame 12)

- Đã gán đầy đủ 17 đối tượng tại frame 0 trong [nop_bai/p1/goc/1.json](../../nop_bai/p1/goc/1.json) và đối chiếu quy ước phân loại với sổ [SO_ID.csv](../../SO_ID.csv) của nhóm: thống nhất điều chỉnh nhãn xe buýt thùng dài ~9 m giữa đường (`gid = 1`) từ `Van` → `Truck` và người đạp xe ngược chiều bên trái (`gid = 7`) từ `Pedestrian` → `Cyclist` trên bản làm việc `nop_bai/p1/1.json`, đồng thời ghi nhận vào [QUYET_DINH.md](../../QUYET_DINH.md).

### 3.3. Phase 1 — Gán cuboid khúc 0–5

- Hoàn thiện gán nhãn chế độ **Shape** trên CVAT cho đủ 6 frame `0–5`, xuất từ Backup Task vào bản gốc [nop_bai/p1/goc/1.json](../../nop_bai/p1/goc/1.json) (giữ nguyên không sửa) và bản làm việc [nop_bai/p1/1.json](../../nop_bai/p1/1.json).
- **Thống kê `nop_bai/p1/1.json` (sau đồng bộ nhãn):**
  - Tổng số cuboid: **102 `shapes`**, **0 `tracks`** (17 đối tượng mỗi frame từ `0` đến `5`).
  - Phân bố nhãn mỗi frame: **11 `Pedestrian`**, **3 `Car`**, **1 `Van`**, **1 `Truck`**, **1 `Cyclist`**.
  - Thuộc tính: `gid` để trống ở cả 102/102 khối (đúng quy định Phase 1).

### 3.4. Kiểm chéo & ghép Phase 1

- **Đang chờ đồng đội:** STT 2 (`nop_bai/p1/2.json`) chưa đẩy bài lên repo nhóm nên chưa thể thực hiện kiểm chéo `1 → 2` (frame 5–11) và chạy `tools/ghep.py` để tạo `nop_bai/p1/nhom.json`. Khi STT 2 nộp `2.json`, mình sẽ tiến hành kiểm chéo, ghép bài và xử lý `khac_biet_p1.csv`.

### 3.5. Phase 2 — Tracking & `gid` (khúc 0–5)

- Hoàn thiện gộp toàn bộ 102 cuboid của khúc `0–5` thành **17 `tracks`** liên tục (mỗi Track phủ đủ 6 frame `0–5`, không đổi ID hay nhảy quỹ đạo) và gán đúng thuộc tính `gid` khớp hoàn toàn với [SO_ID.csv](../../SO_ID.csv):
  - `gid = 1` (`Truck`): xe buýt thùng trắng-đỏ giữa đường.
  - `gid = 2, 3, 4` (`Car`): 3 xe ô tô đỗ sát lề trái.
  - `gid = 6` (`Van`): xe van xanh lam chạy ngược chiều làn trái.
  - `gid = 7` (`Cyclist`): người đạp xe ngược chiều sát hàng xe đỗ bên trái.
  - `gid = 8, 9` (`Pedestrian`): 2 người đi bộ cùng chiều trên vỉa hè trái.
  - `gid = 10, 11, 12` (`Pedestrian`): nhóm 3 người đi bộ ngược chiều trên vỉa hè phải.
  - `gid = 13` (`Pedestrian`): người đi bộ cùng chiều phía trước trên sân bên phải.
  - `gid = 14, 15, 16, 17, 18` (`Pedestrian`): hàng 5 người đi bộ cùng chiều gần sân bên phải.
- Xuất đồng thời vào bản làm việc [nop_bai/p2/1.json](../../nop_bai/p2/1.json) và bản gốc [nop_bai/p2/goc/1.json](../../nop_bai/p2/goc/1.json). Việc ghép `nop_bai/p2/nhom.json` đang chờ `nop_bai/p2/2.json` (STT 2) và `nop_bai/p2/4.json` (STT 4).

## 4. Bằng chứng

- **Bản gốc cá nhân:** [nop_bai/p1/goc/1.json](../../nop_bai/p1/goc/1.json), [nop_bai/p2/goc/1.json](../../nop_bai/p2/goc/1.json)
- **Bản làm việc cá nhân:** [nop_bai/p1/1.json](../../nop_bai/p1/1.json), [nop_bai/p2/1.json](../../nop_bai/p2/1.json)
- **Điều phối & sổ nhóm:** [TEAM.md](../../TEAM.md), [PHAN_CONG.md](../../PHAN_CONG.md), [QUYET_DINH.md](../../QUYET_DINH.md), [SO_ID.csv](../../SO_ID.csv), [tools/ghep.py](../../tools/ghep.py)

## 5. Tự đánh giá và bài học rút ra

- **Điểm đã làm được:** hoàn tất trọn vẹn cả Phase 1 và Phase 2 cho khúc `0–5` với 17 Track nhất quán 100% theo `SO_ID.csv`, giữ nguyên bản gốc ở `goc/` để đối chiếu chấm điểm, và chủ động lập `PHAN_CONG.md`, `QUYET_DINH.md` cùng cấu hình chia khúc đều trong `tools/ghep.py`.
- **Điểm cần rút kinh nghiệm:** ở lần gán đầu tiên tại Phase 1 có nhầm nhãn 2 đối tượng (`Truck` → `Van` và `Cyclist` → `Pedestrian`) do chưa đối chiếu sớm với cả nhóm ở bước hiệu chỉnh; sau khi đối chiếu với `SO_ID.csv` đã sửa lại trên bản làm việc `nop_bai/p1/1.json` và áp dụng đúng ngay từ đầu cho Phase 2.
