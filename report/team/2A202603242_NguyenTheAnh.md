# Báo cáo cá nhân — Nguyễn Thế Anh (2A202603242)

## 1. Thông tin thành viên

- **Họ tên:** Nguyễn Thế Anh
- **MSSV:** 2A202603242
- **Email:** ntheanh291@gmail.com
- **STT trong nhóm (khớp `<số>.json`):** 1
- **Khúc phụ trách (frame):** 0–5 (6 frame chính; frame 5 là frame gối với STT 2)
- **Vai trò trong nhóm:** Trưởng nhóm

> **Phạm vi bằng chứng:** Báo cáo này được viết dựa trên các tệp và lịch sử commit hiện có trong repository tại thời điểm nộp Phase 1 cá nhân. Các phần chưa thực hiện (`QUYET_DINH.md`, `KIEM_CHEO.md`, `SO_ID.csv`, kiểm chéo với STT 2, ghép Phase 1 và toàn bộ Phase 2) được ghi nhận rõ là chưa hoàn tất, sẽ cập nhật tiếp khi nhóm đủ bài.

## 2. Phần việc phụ trách

Theo [TEAM.md](../../TEAM.md) và [PHAN_CONG.md](../../PHAN_CONG.md), phần việc của STT 1 (Trưởng nhóm) gồm:

1. Khởi tạo repo nhóm, quản lý [TEAM.md](../../TEAM.md), lập bảng phân công [PHAN_CONG.md](../../PHAN_CONG.md) và đồng bộ cấu hình chia khúc trong `tools/ghep.py`.
2. Gán nhãn 3D cuboid (Phase 1, chế độ Shape) cho khúc frame **0–5** (gồm frame gối 5 với STT 2), lưu cả bản làm việc `nop_bai/p1/1.json` và bản gốc `nop_bai/p1/goc/1.json`.
3. Kiểm chéo khúc của STT 2 (Nguyễn Quốc Hưng, frame 5–11) theo vòng kiểm chéo `1 → 2 → 3 → 4 → 1`.
4. Chạy `tools/ghep.py` để ghép bài nhóm ở Phase 1 và Phase 2, rà `khac_biet_p1.csv` / `khac_biet_p2.csv`, tạo `nhom.json`, chạy `tools/kiem_tra.py` và push mốc nộp bài.
5. Ở Phase 2, thực hiện gộp Track cho khúc 0–5 và là người **cấp `gid` đầu tiên** trong `SO_ID.csv` để các thành viên kế tiếp nối ID qua frame gối.

## 3. Đóng góp cụ thể

### 3.1. Thiết lập nhóm và điều phối

- Đã tạo repo nhóm, cập nhật danh sách thành viên trong [TEAM.md](../../TEAM.md) và lập bảng phân công chi tiết trong [PHAN_CONG.md](../../PHAN_CONG.md) (commit `c22f4cd`).
- Đã thống nhất và cập nhật lại bảng chia frame cho nhóm 4 người (`0–5`, `5–11`, `11–17`, `17–24`) đồng bộ giữa [TEAM.md](../../TEAM.md), [PHOI_HOP.md](../../PHOI_HOP.md), [PHAN_CONG.md](../../PHAN_CONG.md), [HUONG_DAN.md](../../HUONG_DAN.md) và [tools/ghep.py](../../tools/ghep.py) (commit `f668f01`).

### 3.2. Hiệu chỉnh (frame 0 và frame 12)

- Khúc phụ trách của mình bao gồm frame 0 (đã gán 17 cuboid trong `nop_bai/p1/1.json`), tuy nhiên sổ `QUYET_DINH.md` chưa được chép ra thư mục gốc và ghi nhận biên bản đối chiếu chung của cả nhóm cho frame 0 và frame 12. Cần bổ sung `QUYET_DINH.md` trước khi chốt commit `Phase 1`.

### 3.3. Phase 1 — Gán cuboid khúc 0–5

- Đã hoàn thiện gán nhãn chế độ **Shape** trên CVAT cho toàn bộ khúc **0–5** và xuất từ Backup Task vào [nop_bai/p1/1.json](../../nop_bai/p1/1.json) cùng bản gốc giữ nguyên [nop_bai/p1/goc/1.json](../../nop_bai/p1/goc/1.json).
- **Thống kê từ `nop_bai/p1/1.json`:**
  - Tổng số cuboid: **102 `shapes`**, **0 `tracks`** (đúng yêu cầu Phase 1).
  - Phân bố theo từng frame: mỗi frame từ `0` đến `5` đều có **17 đối tượng**, gồm **12 `Pedestrian`**, **3 `Car`**, **2 `Van`**.
  - Thuộc tính: `gid` để trống ở cả 102/102 khối (đúng quy định Phase 1); `occlusion = 0`, `truncated = không`, `uncertain = không` ở 102/102 khối.

### 3.4. Kiểm chéo & ghép Phase 1

- **Chưa thực hiện** vì tại thời điểm viết báo cáo, STT 2 (`2.json`) và STT 3 (`3.json`) chưa push bài Phase 1 lên repo nhóm, và `KIEM_CHEO.md` chưa được tạo ở thư mục gốc. Sau khi STT 2 và STT 3 đẩy bài, mình sẽ kiểm chéo khúc 5–11, chạy `tools/ghep.py`, xử lý `khac_biet_p1.csv` và xuất `nop_bai/p1/nhom.json`.

### 3.5. Phase 2 — Tracking & `gid`

- **Chưa thực hiện** (chờ chốt `nhom_p1.zip` từ Phase 1). Khi sang Phase 2, mình sẽ gộp các cuboid thành Track trên khúc 0–5, cấp dãy `gid` đầu tiên vào `SO_ID.csv` và chuyển giao cho STT 2 nối tiếp tại frame gối 5.

## 4. Bằng chứng

- **Bản gốc cá nhân:** [nop_bai/p1/goc/1.json](../../nop_bai/p1/goc/1.json) *(Phase 2: chưa có `nop_bai/p2/goc/1.json`)*
- **Bản làm việc cá nhân:** [nop_bai/p1/1.json](../../nop_bai/p1/1.json) *(Phase 2: chưa có `nop_bai/p2/1.json`)*
- **Điều phối & cấu hình repo:** [TEAM.md](../../TEAM.md), [PHAN_CONG.md](../../PHAN_CONG.md), [tools/ghep.py](../../tools/ghep.py) (commits `c22f4cd`, `f668f01`)
- **Bộ sổ nhóm (`QUYET_DINH.md`, `SO_ID.csv`, `KIEM_CHEO.md`):** chưa tạo ở thư mục gốc tại thời điểm nộp bản này.

## 5. Tự đánh giá và bài học rút ra

- **Điểm đã làm được:** hoàn thành đúng tiến độ phần gán nhãn Phase 1 trên đủ 6 frame (0–5) với số lượng đối tượng nhất quán qua các frame, xuất đúng định dạng Backup Task và tách riêng bản gốc trong `nop_bai/p1/goc/1.json`.
- **Điểm cần khắc phục ngay:** cần chép ngay 3 tệp sổ từ `mau/` ra thư mục gốc, điền đủ MSSV/Email và thông tin nhóm trong `TEAM.md` để đạt kiểm tra `tools/kiem_tra.py`, đồng thời rà soát lại các thuộc tính `occlusion`/`truncated` ở các vật bị khuất một phần khi kiểm chéo với STT 2 và STT 4.
