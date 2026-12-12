# Kế hoạch Triển khai Chi tiết Lab Day 26 — Nhóm 4 Thành viên

> **Bài lab:** K5 · L2L3 · Day 26 — Gán cuboid 3D và tracking `gid` theo nhóm (25 frame LiDAR + ảnh camera trên **CVAT 2.81.0**).
> **Tổng thời lượng:** **240 phút** (CP1 → CP5).
> **Thang điểm:** **100 điểm** = **70 điểm nhóm** (C1: 30đ + C3: 30đ + C5: 10đ) + **30 điểm cá nhân** (C2: 20đ + C4: 10đ).

---

## ⚠️ Kiểm tra Bắt buộc Trước Phút 0 (Dành cho Trưởng nhóm)

Trước khi cả nhóm bắt đầu, kiểm tra ngay **2 điều kiện sống còn** theo [SUBMISSION.md](SUBMISSION.md):

1. **Tên repo fork công khai (Public):**
   - Quy định mẫu tên repo nhóm: `K5-<Level>-DAY26-<TenNhom>-SequenceTrackingID` (ví dụ: `K5-L2-DAY26-Nhom01-SequenceTrackingID`).
   - Repo hiện tại đang mang tên `K5-L2-Lab-Day26-2A202603192-NguyenBaDuy-Sequence-Tracking-ID` (kiểu đặt tên bài cá nhân). **Trưởng nhóm cần kiểm tra lại yêu cầu của Coach**: nếu áp dụng đúng `SUBMISSION.md`, hãy đổi tên (Settings → Repository name) sang đúng mẫu `K5-<Level>-DAY26-<TenNhom>-SequenceTrackingID`, để chế độ **Public** và mời đủ 3 thành viên còn lại làm **Collaborator** trước khi mọi người `git clone`.
2. **Mỗi người tự nộp link lên LMS:** Dù làm chung 1 repo fork công khai, **cả 4 người đều phải tự dán link repo nhóm lên LMS** bằng tài khoản cá nhân trước deadline (ca sáng: trước 23h59 GMT+7 cùng ngày; ca chiều/tối: trước 11h59 GMT+7 hôm sau).

---

## 1. Bảng Phân công 4 Thành viên & Ánh xạ Tệp Chuẩn

> **Nguyên tắc vàng:** Số thứ tự (`STT 1..4`) trong `TEAM.md` **bắt buộc khớp tuyệt đối** với tên tệp `1.json..4.json` và đúng khúc frame trong `tools/ghep.py` (`CHIA[4] = [(0,4), (4,9), (9,15), (15,24)]`).
> *(Ghi chú: Bảng dưới mặc định **Nguyễn Bá Duy** làm STT 1 – Trưởng nhóm vì đang giữ repo hiện tại; nếu nhóm muốn đổi vai/STT thì thống nhất ngay ở phút 0–10 và cập nhật nhất quán trong `TEAM.md` trước khi gán.)*

| STT | Họ và tên | MSSV | Vai trò chính | Khúc frame (CVAT) | Frame đóng góp vào `nhom.json` | Frame gối cần đồng bộ | Tệp JSON cá nhân (P1 & P2) | Báo cáo cá nhân (`report/team/`) |
|---:|---|---|---|---|---|---|---|---|
| **1** | **Nguyễn Bá Duy** | `2A202603192` | **Trưởng nhóm** (`TEAM.md`, quản lý repo, chạy `ghep.py`, `kiem_tra.py`, push mốc) | **`0–4`** (5 frame) | `0, 1, 2, 3, 4` | **Frame 4** (với Nhật Anh) | `1.json` & `goc/1.json` | `2A202603192_NguyenBaDuy.md` |
| **2** | **Hoàng Nhật Anh** | `2A202603183` | **Giữ guideline** (`QUYET_DINH.md`, chốt ca khó & bất đồng) | **`4–9`** (6 frame) | `5, 6, 7, 8, 9` | **Frame 4** (với Duy)<br>**Frame 9** (với Đức Cường) | `2.json` & `goc/2.json` | `2A202603183_HoangNhatAnh.md` |
| **3** | **Nguyễn Đức Cường** | `2A202603040` | **Giữ sổ ID** (`SO_ID.csv`, điều phối cấp `gid` liên tiếp) | **`9–15`** (7 frame) | `10, 11, 12, 13, 14, 15` | **Frame 9** (với Nhật Anh)<br>**Frame 15** (với Mạnh Hùng) | `3.json` & `goc/3.json` | `2A202603040_NguyenDucCuong.md` |
| **4** | **Phạm Mạnh Hùng** | `2A202603240` | **QC + Kiểm hướng/kích thước + Viết báo cáo nhóm** (`KIEM_CHEO.md`, `group_report.md`) | **`15–24`** (10 frame) | `16, 17, 18, 19, 20, 21, 22, 23, 24` | **Frame 15** (với Đức Cường) | `4.json` & `goc/4.json` | `2A202603240_PhamManhHung.md` |

> **Cơ chế kỹ thuật của `tools/ghep.py` cần biết:** Tại mỗi frame gối (`4`, `9`, `15`), `ghep.py` **so sánh** khối của 2 người kề nhau để sinh `khac_biet_p*.csv`, sau đó **lấy dữ liệu của người đứng trước** đưa vào `nhom.json`. Do đó, người đứng sau phải chỉnh sát người đứng trước (hoặc cả hai cùng thống nhất sửa về 1 chuẩn) để `khac_biet_p*.csv` về 0 dòng và Track Phase 2 không bị nhảy kích thước/hướng tại chỗ nối.

---

## 2. Sơ đồ Luồng Phối hợp, Kiểm chéo & Bàn giao (Ai lấy từ Ai → Gửi cho Ai)

### 2.1. Bốn luồng tương tác chính trong nhóm

```mermaid
flowchart LR
    subgraph G["1. Đồng bộ Frame Gối (Phase 1 & 2)"]
        D1["STT 1: Duy (0–4)"] <-- "Frame 4" --> A1["STT 2: Nhật Anh (4–9)"]
        A1 <-- "Frame 9" --> C1["STT 3: Đức Cường (9–15)"]
        C1 <-- "Frame 15" --> H1["STT 4: Mạnh Hùng (15–24)"]
    end
```

```mermaid
flowchart LR
    subgraph KC["2. Vòng tròn Kiểm chéo (Phase 1 & 2)"]
        D2["Duy (STT 1)"] -- "Kiểm khúc 4–9" --> A2["Nhật Anh (STT 2)"]
        A2 -- "Kiểm khúc 9–15" --> C2["Đức Cường (STT 3)"]
        C2 -- "Kiểm khúc 15–24" --> H2["Mạnh Hùng (STT 4)"]
        H2 -- "Kiểm khúc 0–4" --> D2
    end
```

```mermaid
flowchart LR
    subgraph ID["3. Dây chuyền Cấp gid Tuần tự (Phase 2)"]
        D3["Duy: Cấp gid khúc 0–4"] -- "Gửi bảng gid tại Frame 4" --> A3["Nhật Anh: Kế thừa F4 + cấp mới 5–9"]
        A3 -- "Gửi bảng gid tại Frame 9" --> C3["Đức Cường: Kế thừa F9 + cấp mới 10–15"]
        C3 -- "Gửi bảng gid tại Frame 15" --> H3["Mạnh Hùng: Kế thừa F15 + cấp mới 16–24"]
        H3 -- "Trả ds gid mới 16–24" --> S3["Đức Cường chốt SO_ID.csv"]
    end
```

### 2.2. Ma trận Bàn giao Tổng thể (Handoff Matrix)

| Mốc thời gian | Người gửi (From) | Người nhận (To) | Vật phẩm bàn giao (Deliverable) | Kênh / Vị trí lưu |
|---|---|---|---|---|
| **Phút 0–15** | Nguyễn Bá Duy | Nhật Anh, Đức Cường, Mạnh Hùng | Link repo nhóm (HTTPS public) đã có `TEAM.md` + 3 sổ ở gốc (`QUYET_DINH.md`, `SO_ID.csv`, `KIEM_CHEO.md`) | GitHub repo + Chat nhóm |
| **Phút 15–20** | Nhật Anh, Đức Cường, Mạnh Hùng | Nguyễn Bá Duy | Email GitHub + xác nhận mở thành công task `P1` trên CVAT 2.81.0 (đủ 25 frame 0–24, 5 lớp) | Chat nhóm |
| **Phút 20–40** | Cả 4 người | Hoàng Nhật Anh | Kết quả gán độc lập frame 0 & 12 (số lượng vật, lớp, kích thước, hướng, ca khó) | Trực tiếp / Share screen → Nhật Anh ghi `QUYET_DINH.md` |
| **Phút 40** | Hoàng Nhật Anh | Cả 4 người | `QUYET_DINH.md` đã chốt quy ước sau hiệu chỉnh | Push lên GitHub → cả nhóm `git pull` |
| **Phút 100–105** | Cả 4 người | Nguyễn Bá Duy | `nop_bai/p1/goc/<1..4>.json` (bản gốc khóa cứng) & `nop_bai/p1/<1..4>.json` | Push lên GitHub |
| **Phút 105–108** | Nguyễn Bá Duy | Cả 4 người (trọng tâm Mạnh Hùng) | Kết quả chạy `ghep.py` lần 1: file `khac_biet_p1.csv` + số dòng bất đồng ban đầu + thông báo chạy `ghep.py` local để lấy `nhom_p1.zip` | Chat nhóm (gửi `khac_biet_p1.csv`, **không commit** file này) |
| **Phút 108–115** | Cả 4 người (vòng tròn `1→2→3→4→1`) | Phạm Mạnh Hùng + chủ khúc bị lỗi | Danh sách lỗi kiểm chéo (Frame, Vật, Vấn đề) | Gửi vào chat nhóm / điền `KIEM_CHEO.md` → Mạnh Hùng tổng hợp |
| **Phút 115–123** | Người có lỗi ở `khac_biet_p1.csv` / `KIEM_CHEO.md` | Nguyễn Bá Duy & Phạm Mạnh Hùng | File `nop_bai/p1/<số>.json` đã sửa (**tuyệt đối không chạm `goc/`**) + xác nhận trạng thái "Đã sửa" | Push lên GitHub + báo Mạnh Hùng cập nhật `KIEM_CHEO.md` |
| **Phút 124–130** | Nguyễn Bá Duy | Cả 4 người & Giảng viên | `nop_bai/p1/nhom.json`, chạy `kiem_tra.py --phase 1 --so-nguoi 4` (`0 lỗi`), push commit **`Phase 1`** | GitHub repo (đóng băng `nop_bai/p1/`) |
| **Phút 140–155** | Nguyễn Bá Duy | Hoàng Nhật Anh & Nguyễn Đức Cường | Danh sách `gid` đã cấp ở frame `0–4` (kèm ảnh chụp màn hình/mô tả vị trí các vật tại **Frame 4**) | Chat nhóm + Đức Cường nhập vào `SO_ID.csv` |
| **Phút 155–170** | Hoàng Nhật Anh | Nguyễn Đức Cường | Danh sách `gid` kế thừa ở Frame 4 + `gid` mới cấp ở `5–9` (kèm ảnh chụp/mô tả các vật tại **Frame 9**) | Chat nhóm + Đức Cường nhập vào `SO_ID.csv` |
| **Phút 170–185** | Nguyễn Đức Cường | Phạm Mạnh Hùng | Danh sách `gid` kế thừa ở Frame 9 + `gid` mới cấp ở `10–15` (kèm ảnh chụp/mô tả các vật tại **Frame 15**) + bản nháp `SO_ID.csv` | Chat nhóm |
| **Phút 185–200** | Phạm Mạnh Hùng | Nguyễn Đức Cường & Nguyễn Bá Duy | Danh sách `gid` mới cấp ở `16–24` + `nop_bai/p2/goc/4.json` & `nop_bai/p2/4.json` | Chat nhóm + Push GitHub |
| **Phút 195–200** | Cả 4 người | Nguyễn Bá Duy | Đủ `nop_bai/p2/goc/<1..4>.json` (khóa cứng) & `nop_bai/p2/<1..4>.json`; Đức Cường push `SO_ID.csv` | Push lên GitHub |
| **Phút 200–225** | Nguyễn Bá Duy ↔ Cả nhóm | Cả nhóm & Phạm Mạnh Hùng | Chạy `ghep.py --track`, xử lý sạch `khac_biet_p2.csv`, tua kiểm 25 frame bằng `Color by → Instance`, chốt `nop_bai/p2/nhom.json`, ghi số liệu bất đồng P2 cho Mạnh Hùng | GitHub + Chat nhóm |
| **Phút 225–235** | Cả 4 người | Phạm Mạnh Hùng & Nguyễn Bá Duy | Mỗi người tự push `report/team/<MSSV>_<HoTen>.md` + đoạn cá nhân trong `TEAM.md`; Mạnh Hùng push `report/team/group_report.md` & `KIEM_CHEO.md`; Nhật Anh chốt `QUYET_DINH.md`; Đức Cường chốt `SO_ID.csv` | Push lên GitHub |
| **Phút 235–240** | Nguyễn Bá Duy → Cả 4 người | LMS (Từng cá nhân tự nộp) | Duy chạy `kiem_tra.py --phase 2 --so-nguoi 4` (`0 lỗi`), push cuối, kiểm tra ẩn danh → **Cả 4 người tự dán link repo lên LMS** | GitHub + LMS |

---

## 3. Lộ trình Tổng thể 240 Phút

| Khung giờ | Checkpoint | Trọng tâm công việc | Sản phẩm chốt mốc |
|---|---|---|---|
| **0–20'** | **CP1** | Mở CVAT 2.81.0, dựng repo nhóm, điền `TEAM.md`, chép 3 sổ ra gốc, cả 4 người tạo task `P1` từ `cvat/d26_nhom_backup.zip` | Repo public + `TEAM.md` + 3 sổ ở gốc + task `P1` sẵn sàng |
| **20–40'** | **CP2** | Cả 4 người gán độc lập **frame 0 & frame 12**, so chéo số vật/lớp/kích thước/hướng, chốt quy ước | `QUYET_DINH.md` đã ghi các quy ước thống nhất |
| **40–110'** | **CP3a (Phase 1)** | Gán cuboid chế độ **Shape** (để trống `gid`) theo khúc riêng; xuất khóa bản `goc/` ở phút 100–105; ghép lần 1 ở phút 105–110 | `nop_bai/p1/goc/1..4.json` + `nop_bai/p1/1..4.json` + `khac_biet_p1.csv` |
| **110–130'** | **CP3b (Phase 1)** | Kiểm chéo vòng tròn (`KIEM_CHEO.md`), sửa sạch bất đồng `khac_biet_p1.csv`, ghép chốt `nop_bai/p1/nhom.json`, chạy `kiem_tra.py --phase 1`, **push `Phase 1`** | Commit **`Phase 1`** trước phút 130 (đóng băng `nop_bai/p1/`) |
| **130–140'** | *Nghỉ* | Giải lao 10 phút | — |
| **140–200'** | **CP4a (Phase 2)** | Cả 4 người tự chạy `ghep.py` tạo `nhom_p1.zip` → mở task `P2` → dùng `M` gộp Track → truyền dây chuyền `gid` (`1→2→3→4`) → xuất khóa `goc/` & bản chính | `nop_bai/p2/goc/1..4.json`, `nop_bai/p2/1..4.json`, `SO_ID.csv` |
| **200–225'** | **CP4b (Phase 2)** | Ghép `--track`, xử lý hết lỗi `khac_biet_p2.csv`, mở `nhom_p2.zip` bật **Color by → Instance** soi đủ 25 frame (đặc biệt frame 4, 9, 15), chốt `nop_bai/p2/nhom.json` | `nop_bai/p2/nhom.json`, `SO_ID.csv` khớp 100% |
| **225–240'** | **CP5 (Nộp bài)** | Hoàn thiện `group_report.md`, 4 báo cáo cá nhân, `TEAM.md`, chạy `kiem_tra.py --phase 2 --so-nguoi 4` (`0 lỗi`), push, kiểm tra link ẩn danh, **4 người tự nộp LMS** | Repo public hoàn chỉnh + 4 lượt nộp LMS hợp lệ |

---

## 4. Quy tắc Git Chống Xung đột cho 4 Người

Để không bao giờ xảy ra merge conflict mất thời gian:

1. **Quyền sở hữu file (mỗi file chỉ 1 người sửa chính):**
   - **Duy (STT 1):** `TEAM.md` (bảng chính & phần của Duy), `nop_bai/p1/1.json`, `nop_bai/p1/goc/1.json`, `nop_bai/p1/nhom.json`, `nop_bai/p2/1.json`, `nop_bai/p2/goc/1.json`, `nop_bai/p2/nhom.json`, `report/team/2A202603192_NguyenBaDuy.md`.
   - **Nhật Anh (STT 2):** `QUYET_DINH.md`, `nop_bai/p1/2.json`, `nop_bai/p1/goc/2.json`, `nop_bai/p2/2.json`, `nop_bai/p2/goc/2.json`, `report/team/2A202603183_HoangNhatAnh.md`.
   - **Đức Cường (STT 3):** `SO_ID.csv`, `nop_bai/p1/3.json`, `nop_bai/p1/goc/3.json`, `nop_bai/p2/3.json`, `nop_bai/p2/goc/3.json`, `report/team/2A202603040_NguyenDucCuong.md`.
   - **Mạnh Hùng (STT 4):** `KIEM_CHEO.md`, `report/team/group_report.md`, `nop_bai/p1/4.json`, `nop_bai/p1/goc/4.json`, `nop_bai/p2/4.json`, `nop_bai/p2/goc/4.json`, `report/team/2A202603240_PhamManhHung.md`.
   - *(Riêng phần `## Cá nhân` trong `TEAM.md`: 3 thành viên gửi đoạn mô tả ngắn 3 dòng vào chat nhóm lúc phút 225 để **Duy** dán một lần vào `TEAM.md`, tránh 4 người cùng sửa `TEAM.md`.)*
2. **Luôn kéo trước khi đẩy:** Trước mỗi lần `git push`, chạy:
   ```powershell
   git pull --rebase origin main
   git status --short
   ```
3. **Tuyệt đối không commit rác:** Luôn giải nén file `.zip` Backup Task của CVAT ra **thư mục bên ngoài repo** (ví dụ `Desktop/cvat_export/`). Không bao giờ `git add -A` bừa bãi; chỉ `git add` đúng đường dẫn file cần nộp.

---

## 5. Hướng dẫn Chi tiết Cho Từng Thành viên

---

### 👤 Thành viên 1: Nguyễn Bá Duy — MSSV: `2A202603192`
- **STT:** `1` | **Vai trò:** Trưởng nhóm (Quản trị repo, ghép file, tự kiểm, chốt mốc push)
- **Khúc phụ trách:** **Frame `0–4`** (5 frame: `0, 1, 2, 3, 4`)
- **Frame gối:** **Frame 4** (phối hợp với **Hoàng Nhật Anh – STT 2**)
- **Kiểm chéo cho:** **Hoàng Nhật Anh – STT 2** (khúc `4–9`) | **Được kiểm bởi:** **Phạm Mạnh Hùng – STT 4**

#### A. Giai đoạn CP1 & CP2 (Phút 0–40)
- **Input & Lấy từ ai:**
  - Repo đề gốc (đã fork).
  - Email/GitHub username của **Nhật Anh, Đức Cường, Mạnh Hùng** (lấy qua chat nhóm phút 0–5).
- **Việc cần làm:**
  1. Kiểm tra/đổi tên repo thành `K5-<Level>-DAY26-<TenNhom>-SequenceTrackingID`, bật **Public**, mời 3 bạn làm **Collaborator**.
  2. Chép 3 file mẫu từ `mau/` ra thư mục gốc repo:
     ```powershell
     Copy-Item mau/QUYET_DINH.md, mau/SO_ID.csv, mau/KIEM_CHEO.md .
     ```
  3. Điền đầy đủ thông tin nhóm và bảng 4 thành viên vào `TEAM.md` (xóa sạch placeholder `<Level>`, `<TenNhom>`, `...`).
  4. Commit & push khung ban đầu (`git commit -m "chore: init team structure and logs"`).
  5. Mở Docker + CVAT 2.81.0 (`http://localhost:8080`), tạo task từ `cvat/d26_nhom_backup.zip`, đổi tên ngay thành **`P1`**.
  6. Phút 20–40: Tự gán độc lập **frame 0 và frame 12**, so cùng cả nhóm và chuyển kết luận cho **Nhật Anh** ghi vào `QUYET_DINH.md`. *(Lưu ý: Duy phụ trách frame `0–4`, nên **giữ lại frame 0** đã chỉnh theo quyết định chung và chỉ xóa frame 12 sau khi hiệu chỉnh xong!)*
- **Output & Gửi cho ai:**
  - Gửi URL HTTPS repo nhóm cho **Nhật Anh, Đức Cường, Mạnh Hùng** để clone.
  - Gửi kết quả so sánh frame 0 & 12 cho **Nhật Anh**.

#### B. Giai đoạn Phase 1 (Phút 40–130)
- **Input & Lấy từ ai:**
  - `QUYET_DINH.md` đã chốt từ **Nhật Anh** (`git pull`).
  - `nop_bai/p1/2.json`, `3.json`, `4.json` (và `goc/2..4.json`) từ **3 thành viên** lúc phút 105 (qua GitHub).
  - Các lỗi kiểm chéo khúc `0–4` từ **Mạnh Hùng** (qua `KIEM_CHEO.md` / chat nhóm lúc phút 115).
- **Việc cần làm:**
  1. Phút 40–100: Gán cuboid chế độ **Shape** cho mọi vật đủ điều kiện trong **frame `0, 1, 2, 3, 4`** (để trống `gid`). Bấm `Ctrl+S` mỗi 5 phút.
  2. Phút 100–105: Backup Task `P1` → giải nén ra ngoài repo → copy `annotations.json` vào **cả hai vị trí**:
     - `nop_bai/p1/goc/1.json` (**KHÓA CỨNG – KHÔNG SỬA NỮA**)
     - `nop_bai/p1/1.json`
     → Commit & push.
  3. Phút 105–108: `git pull` khi đủ 4 file → chạy lệnh ghép Phase 1 lần 1:
     ```powershell
     python tools/ghep.py nop_bai/p1/1.json nop_bai/p1/2.json nop_bai/p1/3.json nop_bai/p1/4.json --goc cvat/d26_nhom_backup.zip --ra nhom_p1.zip --bao-cao khac_biet_p1.csv
     ```
     **Ghi lại tổng số dòng lỗi ban đầu của `khac_biet_p1.csv`** để gửi cho **Mạnh Hùng** làm `group_report.md`.
  4. Phút 108–115: Kiểm chéo khúc `4–9` của **Nhật Anh** (mở `nhom_p1.zip` trên CVAT hoặc kiểm từng frame), gửi danh sách lỗi cho **Nhật Anh** & **Mạnh Hùng** ghi vào `KIEM_CHEO.md`.
  5. Phút 115–123: Xử lý lỗi ở khúc `0–4` (do Mạnh Hùng báo) và bất đồng tại **Frame 4** (cùng **Nhật Anh**). Xuất lại `annotations.json` ghi đè **duy nhất vào `nop_bai/p1/1.json`** (không đụng `goc/1.json`).
  6. Phút 123–130: `git pull` các bản sửa của 3 bạn → chạy lại `tools/ghep.py` đến khi `khac_biet_p1.csv` còn **0 dòng lỗi** → chép `nhom_p1.json` thành `nop_bai/p1/nhom.json`:
     ```powershell
     Copy-Item nhom_p1.json nop_bai/p1/nhom.json
     python tools/kiem_tra.py --phase 1 --so-nguoi 4
     git status --short
     ```
     Đảm bảo `0 lỗi`, không lẫn file `.zip`/giải nén → commit đúng lời nhắn **`Phase 1`** và push **trước phút 130**.
- **Output & Gửi cho ai:**
  - `nop_bai/p1/goc/1.json`, `nop_bai/p1/1.json`, `nop_bai/p1/nhom.json` (trên GitHub).
  - Gửi `khac_biet_p1.csv` + số lỗi lần 1 & lần cuối cho **Mạnh Hùng** và các cặp liên quan.
  - Gửi lỗi kiểm chéo khúc `4–9` cho **Nhật Anh** & **Mạnh Hùng**.

#### C. Giai đoạn Phase 2 & Nộp cuối (Phút 140–240)
- **Input & Lấy từ ai:**
  - `nhom_p1.zip` (tự sinh lại bằng lệnh ghép Phase 1).
  - `nop_bai/p2/2..4.json`, `SO_ID.csv` (Đức Cường), `KIEM_CHEO.md` + `group_report.md` (Mạnh Hùng), `QUYET_DINH.md` (Nhật Anh), 3 báo cáo cá nhân & đoạn đóng góp `TEAM.md` từ 3 bạn.
- **Việc cần làm:**
  1. Phút 140–155 (**Người khởi phát `gid`!**): Tạo task **`P2`** từ `nhom_p1.zip`. Trong frame `0–4`, dùng phím `M` gộp cuboid cùng vật thành Track, điền `gid` bắt đầu từ `1, 2, 3, ...` (số nguyên dương, không thêm số 0 ở đầu). Vật chỉ hiện đúng 1 frame vẫn giữ `CUBOID SHAPE` và điền `gid` trong `DETAILS`.
  2. **Ngay lúc phút 155**, chụp ảnh màn hình **Frame 4** (hoặc lập bảng `gid – lớp – vị trí/màu`) gửi ngay cho **Nhật Anh** (để nối tiếp) và **Đức Cường** (để vào `SO_ID.csv`).
  3. Phút 155–195: Rà kỹ `Color by → Instance` khúc `0–4`, đặt `Occluded (Q)` nếu vật bị che hẳn rồi hiện lại, `Outside (O)` nếu vật rời vùng gán. Backup Task `P2` → lưu vào `nop_bai/p2/goc/1.json` (**khóa cứng**) và `nop_bai/p2/1.json` → push trước phút 200.
  4. Phút 200–225: `git pull` đủ 4 file P2 → chạy ghép `--track`:
     ```powershell
     python tools/ghep.py nop_bai/p2/1.json nop_bai/p2/2.json nop_bai/p2/3.json nop_bai/p2/4.json --goc cvat/d26_nhom_backup.zip --ra nhom_p2.zip --bao-cao khac_biet_p2.csv --track
     ```
     Gửi `khac_biet_p2.csv` (và số dòng ban đầu cho **Mạnh Hùng**). Sau khi cả nhóm sửa sạch lỗi (`thiếu gid`, `khác gid`, `một gid cho hai khối`, `một gid có nhiều lớp`), mở `nhom_p2.zip` trong CVAT bật **Color by → Instance**, tua đủ 25 frame (soi kỹ frame 4, 9, 15). Ổn thì copy `nhom_p2.json` → `nop_bai/p2/nhom.json`.
  5. Phút 225–240: Viết `report/team/2A202603192_NguyenBaDuy.md`, cập nhật phần `## Cá nhân` của cả 4 người trong `TEAM.md`. Chạy:
     ```powershell
     python tools/kiem_tra.py --phase 2 --so-nguoi 4
     git status --short
     ```
     Đạt `0 lỗi` → commit & push cuối → mở link repo ở **tab ẩn danh** kiểm tra → báo cả nhóm tự nộp link trên **LMS**, và **Duy tự nộp link trên LMS**.
- **Output & Gửi cho ai:**
  - Bảng `gid` khúc `0–4` (đặc biệt Frame 4) → gửi **Nhật Anh** & **Đức Cường**.
  - `nop_bai/p2/goc/1.json`, `nop_bai/p2/1.json`, `nop_bai/p2/nhom.json`, `TEAM.md`, `report/team/2A202603192_NguyenBaDuy.md` → GitHub.
  - Xác nhận link public hợp lệ → gửi cả nhóm để cùng nộp **LMS**.

---

### 👤 Thành viên 2: Hoàng Nhật Anh — MSSV: `2A202603183`
- **STT:** `2` | **Vai trò:** Giữ guideline (`QUYET_DINH.md`, chốt quy ước & xử lý bất đồng)
- **Khúc phụ trách:** **Frame `4–9`** (6 frame: `4, 5, 6, 7, 8, 9`)
- **Frame gối:** **Frame 4** (với **Duy – STT 1**) & **Frame 9** (với **Đức Cường – STT 3**)
- **Kiểm chéo cho:** **Nguyễn Đức Cường – STT 3** (khúc `9–15`) | **Được kiểm bởi:** **Nguyễn Bá Duy – STT 1**

#### A. Giai đoạn CP1 & CP2 (Phút 0–40)
- **Input & Lấy từ ai:**
  - Link repo nhóm từ **Duy** (phút 10–15) → `git clone`.
  - Ý kiến và ảnh đối chiếu frame 0 & frame 12 từ **Duy, Đức Cường, Mạnh Hùng** (phút 25–40).
- **Việc cần làm:**
  1. Bật CVAT 2.81.0, tạo task `P1` từ `cvat/d26_nhom_backup.zip`.
  2. Đọc kỹ `GUIDELINE.md` để nắm vai trò trọng tài (5 lớp, 40 m, ≥ 10 điểm LiDAR, kích thước tham khảo, quy tắc che khuất/hướng).
  3. Phút 20–40: Gán độc lập **frame 0 & frame 12**. Khi cả nhóm so sánh, tổng hợp mọi điểm lệch (ví dụ: vật ở ngưỡng ~40m có gán không, xe tải nhỏ là `Van` hay `Truck`, vật che khuất sâu lấy kích thước frame nào...) và **ghi thành từng dòng vào `QUYET_DINH.md`** (đủ 5 cột: `# | Frame, vật | Câu hỏi | Đã chốt | Người ghi`).
  4. Commit & push `QUYET_DINH.md` ngay lúc phút 40. Xóa khối ở frame 0 và frame 12 trong task `P1` của mình cho gọn (vì khúc của Nhật Anh là `4–9`).
- **Output & Gửi cho ai:**
  - `QUYET_DINH.md` (push GitHub) → gửi toàn bộ nhóm làm chuẩn trước khi vào Phase 1.

#### B. Giai đoạn Phase 1 (Phút 40–130)
- **Input & Lấy từ ai:**
  - `QUYET_DINH.md` (tự giữ) + `GUIDELINE.md`.
  - File `khac_biet_p1.csv` từ **Duy** (phút 108) — tập trung các dòng `1-2` (Frame 4) và `2-3` (Frame 9).
  - Lỗi kiểm chéo khúc `4–9` từ **Duy** (qua `KIEM_CHEO.md` / chat nhóm lúc phút 115).
  - Mọi câu hỏi/bất đồng mới phát sinh từ cả 3 thành viên.
- **Việc cần làm:**
  1. Phút 40–100: Gán cuboid chế độ **Shape** cho mọi vật trong **frame `4, 5, 6, 7, 8, 9`** (để trống `gid`). Lưu `Ctrl+S` thường xuyên.
  2. Phút 100–105: Backup Task `P1` → giải nén ngoài repo → copy `annotations.json` vào **cả hai**:
     - `nop_bai/p1/goc/2.json` (**KHÓA CỨNG – KHÔNG SỬA NỮA**)
     - `nop_bai/p1/2.json`
     → `git pull --rebase` rồi commit & push.
  3. Phút 108–115: Kiểm chéo khúc `9–15` của **Đức Cường** (tự chạy lệnh ghép hoặc mở `nhom_p1.zip` trên CVAT), báo lỗi cụ thể (Frame, Vật, Vấn đề) cho **Đức Cường** và **Mạnh Hùng** để vào `KIEM_CHEO.md`.
  4. Phút 115–123:
     - Chốt mọi bất đồng của nhóm nếu có và bổ sung dòng vào `QUYET_DINH.md`.
     - Sửa các lỗi tại **Frame 4** (thống nhất với **Duy**), **Frame 9** (thống nhất với **Đức Cường**) và lỗi kiểm chéo khúc `4–9` (do **Duy** báo) trên CVAT `P1`.
     - Xuất đè **duy nhất vào `nop_bai/p1/2.json`** (tuyệt đối không sửa `goc/2.json`). Push `nop_bai/p1/2.json` và `QUYET_DINH.md` trước phút 123.
- **Output & Gửi cho ai:**
  - `nop_bai/p1/goc/2.json`, `nop_bai/p1/2.json`, `QUYET_DINH.md` → push GitHub cho **Duy** ghép & kiểm tra.
  - Danh sách lỗi kiểm chéo khúc `9–15` → gửi **Đức Cường** & **Mạnh Hùng**.

#### C. Giai đoạn Phase 2 & Nộp cuối (Phút 140–240)
- **Input & Lấy từ ai:**
  - Repo sau commit `Phase 1` từ **Duy** (`git pull`).
  - **Bảng `gid` tại Frame 4** từ **Duy** (lúc phút 155) — **chờ bảng này rồi mới đánh `gid`!**
  - Lỗi `khac_biet_p2.csv` (dòng `1-2`, `2-3`) từ **Duy** (lúc phút 205).
- **Việc cần làm:**
  1. Phút 140–155: `git pull` → chạy lệnh ghép Phase 1 để sinh `nhom_p1.zip` trên máy → tạo task **`P2`** từ `nhom_p1.zip`. Trong lúc chờ bảng `gid` từ Duy, **dùng `M` gộp sẵn toàn bộ cuboid thành Track trong frame `4–9`** (chưa cần điền `gid` ngay).
  2. Phút 155–170: Nhận bảng `gid` tại Frame 4 từ **Duy**:
     - Gán đúng `gid` cũ cho mọi vật đã có ở Frame 4 (kể cả vật chỉ xuất hiện 1 frame ở Frame 4 dưới dạng `CUBOID SHAPE`).
     - Với vật mới xuất hiện từ frame `5–9`, hỏi số `gid` tiếp theo từ **Đức Cường** (hoặc nối tiếp ngay sau max `gid` của Duy) và đánh số liên tiếp.
     - **Ngay lúc phút 170**, chụp ảnh/lập bảng `gid` tại **Frame 9** + danh sách `gid` mới cấp gửi ngay cho **Đức Cường**!
  3. Phút 170–198: Bật **Color by → Instance**, kiểm tra `Occluded (Q)` / `Outside (O)`, xuất `annotations.json` lưu vào `nop_bai/p2/goc/2.json` (**khóa cứng**) và `nop_bai/p2/2.json` → push trước phút 200.
  4. Phút 205–220: Xử lý mọi dòng lỗi liên quan đến người 2 trong `khac_biet_p2.csv` (chỉ ghi đè `nop_bai/p2/2.json`, không sửa `goc/2.json`). Nếu có ca ra khỏi vùng rồi quay lại không chắc chắn → chốt cách cấp `gid` mới và ghi vào `QUYET_DINH.md`.
  5. Phút 225–235: Rà soát `QUYET_DINH.md` sạch đẹp; viết `report/team/2A202603183_HoangNhatAnh.md` (xóa hết `...`); gửi 3 dòng tóm tắt cá nhân cho **Duy** điền `TEAM.md`; gửi 1 ca khó nhất (nếu có) cho **Mạnh Hùng** điền `group_report.md`.
  6. Phút 235–240: **Tự mở link repo public ở tab ẩn danh và tự nộp link lên LMS.**
- **Output & Gửi cho ai:**
  - Bảng `gid` tại **Frame 9** & ds `gid` mới khúc `4–9` → gửi **Đức Cường**.
  - `nop_bai/p2/goc/2.json`, `nop_bai/p2/2.json`, `QUYET_DINH.md`, `report/team/2A202603183_HoangNhatAnh.md` → GitHub.
  - Link repo public → tự nộp **LMS**.

---

### 👤 Thành viên 3: Nguyễn Đức Cường — MSSV: `2A202603040`
- **STT:** `3` | **Vai trò:** Giữ sổ ID (`SO_ID.csv`, điều phối số `gid` toàn nhóm)
- **Khúc phụ trách:** **Frame `9–15`** (7 frame: `9, 10, 11, 12, 13, 14, 15`)
- **Frame gối:** **Frame 9** (với **Nhật Anh – STT 2**) & **Frame 15** (với **Mạnh Hùng – STT 4**)
- **Kiểm chéo cho:** **Phạm Mạnh Hùng – STT 4** (khúc `15–24`) | **Được kiểm bởi:** **Hoàng Nhật Anh – STT 2**

#### A. Giai đoạn CP1 & CP2 (Phút 0–40)
- **Input & Lấy từ ai:**
  - Link repo nhóm từ **Duy** (phút 10–15) → `git clone`.
- **Việc cần làm:**
  1. Bật CVAT 2.81.0, tạo task `P1` từ `cvat/d26_nhom_backup.zip`.
  2. Kiểm tra file `SO_ID.csv` ở thư mục gốc có đúng 6 cột tiêu đề `gid,lop,mo_ta,frame_dau,frame_cuoi,nguoi_cap` (không đổi tên cột).
  3. Phút 20–40: Gán độc lập **frame 0 & frame 12**, so cùng cả nhóm để chốt `QUYET_DINH.md`. *(Lưu ý: Đức Cường phụ trách `9–15`, nên **giữ lại frame 12** đã chỉnh theo quyết định chung và chỉ xóa frame 0 cho gọn!)*
- **Output & Gửi cho ai:**
  - Kết quả đối chiếu frame 0 & 12 → gửi **Nhật Anh** ghi `QUYET_DINH.md`.

#### B. Giai đoạn Phase 1 (Phút 40–130)
- **Input & Lấy từ ai:**
  - `QUYET_DINH.md` từ **Nhật Anh** (`git pull`).
  - File `khac_biet_p1.csv` từ **Duy** (phút 108) — tập trung các dòng `2-3` (Frame 9) và `3-4` (Frame 15).
  - Lỗi kiểm chéo khúc `9–15` từ **Nhật Anh** (lúc phút 115).
- **Việc cần làm:**
  1. Phút 40–100: Gán cuboid chế độ **Shape** cho mọi vật trong **frame `9, 10, 11, 12, 13, 14, 15`** (để trống `gid`). Lưu `Ctrl+S` thường xuyên.
  2. Phút 100–105: Backup Task `P1` → giải nén ngoài repo → copy `annotations.json` vào **cả hai**:
     - `nop_bai/p1/goc/3.json` (**KHÓA CỨNG – KHÔNG SỬA NỮA**)
     - `nop_bai/p1/3.json`
     → `git pull --rebase` rồi commit & push.
  3. Phút 108–115: Kiểm chéo khúc `15–24` của **Mạnh Hùng**, gửi lỗi cụ thể (Frame, Vật, Vấn đề) cho **Mạnh Hùng** để sửa và ghi vào `KIEM_CHEO.md`.
  4. Phút 115–123: Sửa lỗi tại **Frame 9** (thống nhất với **Nhật Anh**), **Frame 15** (thống nhất với **Mạnh Hùng**) và lỗi kiểm chéo khúc `9–15` (do **Nhật Anh** báo) trên CVAT `P1`. Xuất đè **duy nhất vào `nop_bai/p1/3.json`** (không sửa `goc/3.json`) → push trước phút 123.
- **Output & Gửi cho ai:**
  - `nop_bai/p1/goc/3.json`, `nop_bai/p1/3.json` → push GitHub cho **Duy**.
  - Lỗi kiểm chéo khúc `15–24` → gửi **Mạnh Hùng**.

#### C. Giai đoạn Phase 2 & Nộp cuối (Phút 140–240)
- **Input & Lấy từ ai:**
  - Repo sau commit `Phase 1` từ **Duy** (`git pull`).
  - Danh sách `gid` của **Duy** (phút 155), **Nhật Anh** (phút 170 – kèm bảng Frame 9), và **Mạnh Hùng** (phút 198 – ds `gid` mới ở `16–24` + frame cuối thực tế).
  - File `khac_biet_p2.csv` từ **Duy** (phút 205).
- **Việc cần làm:**
  1. Phút 140–170: `git pull` → tự chạy lệnh ghép Phase 1 lấy `nhom_p1.zip` → tạo task **`P2`**. Trong lúc chờ bảng `gid` từ Nhật Anh:
     - **Dùng `M` gộp sẵn toàn bộ cuboid thành Track trong frame `9–15`**.
     - Đồng thời cập nhật sẵn các dòng `gid` của **Duy** (phút 155) vào `SO_ID.csv` (với `nguoi_cap = 1`).
  2. Phút 170–185: Nhận bảng `gid` tại **Frame 9** + `gid` mới từ **Nhật Anh**:
     - Nhập ngay các `gid` của Nhật Anh vào `SO_ID.csv` (`nguoi_cap = 2`) và cập nhật `frame_cuoi` cho các `gid` của Duy còn đi tiếp.
     - Gán đúng `gid` cũ cho mọi vật tại Frame 9 trong task `P2`, cấp số mới liên tiếp cho vật mới xuất hiện ở `10–15` (`nguoi_cap = 3`).
     - **Ngay lúc phút 185**, gửi bảng `gid` tại **Frame 15** + số `gid` kế tiếp cho **Mạnh Hùng**!
  3. Phút 185–198: Kiểm tra `Color by → Instance` khúc `9–15`, xuất `annotations.json` lưu vào `nop_bai/p2/goc/3.json` (**khóa cứng**) và `nop_bai/p2/3.json`. Nhận danh sách `gid` cuối từ **Mạnh Hùng**, cập nhật đủ `frame_dau`, `frame_cuoi` cho toàn bộ 25 frame vào `SO_ID.csv` → push `SO_ID.csv` và file P2 trước phút 200.
  4. Phút 205–220: Sửa mọi lỗi liên quan người 3 trong `khac_biet_p2.csv` (ghi đè `nop_bai/p2/3.json`, không sửa `goc/3.json`). Đối chiếu `SO_ID.csv` với `nop_bai/p2/nhom.json` đảm bảo: không có số 0 ở đầu (`1`, không phải `01`), không trùng `gid`, không sai tên lớp, cột header đúng nguyên bản.
  5. Phút 225–235: Viết `report/team/2A202603040_NguyenDucCuong.md` (xóa hết `...`); gửi 3 dòng cá nhân cho **Duy** điền `TEAM.md`.
  6. Phút 235–240: **Tự mở link repo public ở tab ẩn danh và tự nộp link lên LMS.**
- **Output & Gửi cho ai:**
  - Bảng `gid` tại **Frame 15** + số `gid` kế tiếp → gửi **Mạnh Hùng**.
  - `SO_ID.csv` (đầy đủ 100% Track của cả 25 frame), `nop_bai/p2/goc/3.json`, `nop_bai/p2/3.json`, `report/team/2A202603040_NguyenDucCuong.md` → GitHub.
  - Link repo public → tự nộp **LMS**.

---

### 👤 Thành viên 4: Phạm Mạnh Hùng — MSSV: `2A202603240`
- **STT:** `4` | **Vai trò:** **QC** kiêm **Kiểm hướng/kích thước** & **Viết báo cáo nhóm** (`KIEM_CHEO.md`, `report/team/group_report.md` — chuẩn vai gộp cho nhóm 4 người theo `PHOI_HOP.md`)
- **Khúc phụ trách:** **Frame `15–24`** (10 frame: `15, 16, 17, 18, 19, 20, 21, 22, 23, 24`)
- **Frame gối:** **Frame 15** (với **Đức Cường – STT 3**)
- **Kiểm chéo cho:** **Nguyễn Bá Duy – STT 1** (khúc `0–4`) | **Được kiểm bởi:** **Nguyễn Đức Cường – STT 3**

#### A. Giai đoạn CP1 & CP2 (Phút 0–40)
- **Input & Lấy từ ai:**
  - Link repo nhóm từ **Duy** (phút 10–15) → `git clone`.
- **Việc cần làm:**
  1. Bật CVAT 2.81.0, tạo task `P1` từ `cvat/d26_nhom_backup.zip`.
  2. Chuẩn bị sẵn `KIEM_CHEO.md` (cấu trúc 6 cột: `Phase | Người kiểm → chủ khúc | Frame | Vật | Vấn đề | Đã sửa`) và đọc trước khung `report/team/group_report.md` để biết cần thu thập số liệu gì xuyên suốt buổi lab.
  3. Phút 20–40: Gán độc lập **frame 0 & frame 12**, so cùng cả nhóm. **Ghi chú lại số điểm bất đồng ban đầu** ở bước hiệu chỉnh (để điền mục 2 trong `group_report.md`). Xóa frame 0 & 12 trong task `P1` của mình sau khi chốt.
- **Output & Gửi cho ai:**
  - Kết quả đối chiếu frame 0 & 12 → gửi **Nhật Anh** ghi `QUYET_DINH.md`.

#### B. Giai đoạn Phase 1 (Phút 40–130)
- **Input & Lấy từ ai:**
  - `QUYET_DINH.md` từ **Nhật Anh** (`git pull`).
  - `khac_biet_p1.csv` + số dòng bất đồng ban đầu từ **Duy** (phút 108).
  - Các phát hiện lỗi kiểm chéo từ **Duy** (kiểm 2), **Nhật Anh** (kiểm 3), **Đức Cường** (kiểm 4) lúc phút 112–115.
- **Việc cần làm:**
  1. Phút 40–100: Gán cuboid chế độ **Shape** cho mọi vật trong **frame `15–24`** (10 frame, ít vật hơn đầu đoạn nhưng cần đều tay, không bỏ sót vật xa ≤ 40 m). Để trống `gid`, bấm `Ctrl+S` thường xuyên.
  2. Phút 100–105: Backup Task `P1` → giải nén ngoài repo → copy `annotations.json` vào **cả hai**:
     - `nop_bai/p1/goc/4.json` (**KHÓA CỨNG – KHÔNG SỬA NỮA**)
     - `nop_bai/p1/4.json`
     → `git pull --rebase` rồi commit & push.
  3. Phút 108–115:
     - Kiểm chéo khúc `0–4` của **Duy** (chú ý mật độ vật đông, dễ thiếu khối hoặc ngược hướng mũi xe).
     - Tổng hợp lỗi kiểm chéo của cả 4 vòng (`1→2`, `2→3`, `3→4`, `4→1`) và rà các dòng lệch kích thước (>15%) / lệch hướng (>15°) trong `khac_biet_p1.csv` → ghi đầy đủ vào `KIEM_CHEO.md`.
  4. Phút 115–123:
     - Sửa lỗi tại **Frame 15** (thống nhất với **Đức Cường**) và lỗi kiểm chéo khúc `15–24` trên CVAT `P1`. Xuất đè **duy nhất vào `nop_bai/p1/4.json`** (không sửa `goc/4.json`).
     - Theo dõi xác nhận sửa của cả 4 người, cập nhật cột `Đã sửa` trong `KIEM_CHEO.md` → push `nop_bai/p1/4.json` và `KIEM_CHEO.md` trước phút 123.
     - Ghi lưu lại **số dòng `khac_biet_p1.csv` trước & sau xử lý** để viết `group_report.md`.
- **Output & Gửi cho ai:**
  - `nop_bai/p1/goc/4.json`, `nop_bai/p1/4.json`, `KIEM_CHEO.md` → push GitHub cho **Duy**.
  - Lỗi kiểm chéo khúc `0–4` → gửi **Duy**.

#### C. Giai đoạn Phase 2 & Nộp cuối (Phút 140–240)
- **Input & Lấy từ ai:**
  - Repo sau commit `Phase 1` từ **Duy** (`git pull`).
  - **Bảng `gid` tại Frame 15** + số `gid` kế tiếp từ **Đức Cường** (lúc phút 185).
  - `khac_biet_p2.csv` (số dòng ban đầu & sau xử lý) từ **Duy** (phút 205 & 220).
  - Các ca khó từ `QUYET_DINH.md` và góp ý của cả nhóm cho `group_report.md`.
- **Việc cần làm:**
  1. Phút 140–185: `git pull` → chạy lệnh ghép Phase 1 tạo `nhom_p1.zip` → tạo task **`P2`**. Trong lúc chờ bảng `gid` từ Đức Cường:
     - **Dùng `M` gộp sẵn toàn bộ cuboid thành Track trong frame `15–24`** (10 frame).
     - Viết trước khung mục 1, 2, 3 (dòng Phase 1), 4 (ca khó Phase 1) của `report/team/group_report.md` để cuối giờ không bị gấp!
  2. Phút 185–198: Nhận bảng `gid` tại Frame 15 từ **Đức Cường**:
     - Gán đúng `gid` cũ cho mọi vật có ở Frame 15; cấp số mới liên tiếp cho vật mới xuất hiện ở `16–24`.
     - Gửi ngay danh sách `gid` mới cấp + `frame_cuoi` thực tế của mọi `gid` trong khúc `15–24` cho **Đức Cường** chốt `SO_ID.csv`.
     - Bật **Color by → Instance** kiểm tra khúc `15–24`, xuất `annotations.json` vào `nop_bai/p2/goc/4.json` (**khóa cứng**) và `nop_bai/p2/4.json` → push trước phút 200.
  3. Phút 205–220: Cùng **Duy** rà `khac_biet_p2.csv` (đặc biệt độ ổn định kích thước Track và tráo/vỡ ID qua frame 4, 9, 15). Sửa lỗi người 4 vào `nop_bai/p2/4.json` (không sửa `goc/4.json`). Ghi các lỗi kiểm chéo Phase 2 vào `KIEM_CHEO.md`.
  4. Phút 220–235:
     - Hoàn thiện **100% `report/team/group_report.md`** (đủ 6 mục, điền bảng số liệu `khac_biet_p1.csv` & `khac_biet_p2.csv` trước/sau, 3 ca khó nhất, đề xuất bổ sung guideline; **xóa sạch mọi dấu `...`**).
     - Hoàn thiện `KIEM_CHEO.md` (cả Phase 1 & Phase 2, cột `Đã sửa` đầy đủ).
     - Viết `report/team/2A202603240_PhamManhHung.md` (xóa sạch `...`).
     - Gửi 3 dòng cá nhân cho **Duy** điền `TEAM.md` → push tất cả trước phút 235.
  5. Phút 235–240: **Tự mở link repo public ở tab ẩn danh và tự nộp link lên LMS.**
- **Output & Gửi cho ai:**
  - Danh sách `gid` mới + `frame_cuoi` khúc `15–24` → gửi **Đức Cường**.
  - `nop_bai/p2/goc/4.json`, `nop_bai/p2/4.json`, `KIEM_CHEO.md`, `report/team/group_report.md`, `report/team/2A202603240_PhamManhHung.md` → GitHub.
  - Link repo public → tự nộp **LMS**.

---

## 6. Bảng Tóm tắt Sản phẩm Cuối cùng & Điểm số Tương ứng

| Tệp / Thư mục | Người chịu trách nhiệm chính | Tiêu chí chấm ([RUBRIC.md](RUBRIC.md)) |
|---|---|---|
| `nop_bai/p1/nhom.json` (commit `Phase 1`) | Duy (ghép) + Cả 4 người | **C1 — 30đ nhóm** |
| `nop_bai/p1/goc/1..4.json` | Từng thành viên `1..4` (khóa cứng) | **C2 — 20đ cá nhân** |
| `nop_bai/p2/nhom.json` | Duy (ghép) + Cả 4 người | **C3 — 30đ nhóm** |
| `nop_bai/p2/goc/1..4.json` | Từng thành viên `1..4` (khóa cứng) | **C4 — 10đ cá nhân** |
| `QUYET_DINH.md`, `SO_ID.csv`, `KIEM_CHEO.md`, `report/team/group_report.md` | Nhật Anh, Đức Cường, Mạnh Hùng | **C5 — 10đ nhóm** |
| `TEAM.md` + 4 tệp `report/team/<MSSV>_<HoTen>.md` | Duy + từng thành viên | **Điều kiện bắt buộc** để tính C2, C4 |
| 4 lượt dán link repo public lên LMS | **Từng cá nhân tự nộp** | **Điều kiện bắt buộc** (không nộp = 0đ/nộp muộn) |

---
---

# 🎯 KẾ HOẠCH THỰC CHIẾN CHÍNH XÁC NHẤT CHO PHASE 1 (50/100 ĐIỂM)

> **Tại sao Phase 1 mang tính quyết định?**
> - Chiếm trực tiếp **50/100 điểm** (30đ nhóm `C1` + 20đ cá nhân `C2`).
> - Là **nền móng đầu vào cho toàn bộ Phase 2** (task `P2` mở từ `nhom_p1.zip`): nếu cuboid Phase 1 thiếu vật, sai lớp hoặc lệch kích thước/hướng, sang Phase 2 sẽ vỡ Track và tốn gấp đôi thời gian sửa.
> - Có **deadline cứng tại lớp trước phút 130** (`git commit -m "Phase 1"`), sau mốc này **tuyệt đối không được sửa `nop_bai/p1/`**.

---

## P1.1. Quy trình Chuẩn Hóa 1 Cuboid Đạt Điểm Tối Đa (Áp dụng cho Cả 4 Người)

Khi mở CVAT 2.81.0 ở task **`P1`**, với mỗi frame trong khúc của mình, thực hiện đúng **5 bước kiểm soát chất lượng**:

1. **Bước 1 — Sàng lọc đối tượng (Tránh bỏ sót & tránh vẽ khối ma):**
   - Chỉ gán vật thỏa mãn **ĐỒNG THỜI 3 điều kiện**:
     1. Nhìn thấy trong **ảnh camera** (không gán vật hoàn toàn nằm ngoài tầm nhìn ảnh hoặc bóng phản chiếu).
     2. Khoảng cách tới xe ghi hình **≤ 40 m** (dùng lưới/tọa độ X, Y trong point cloud: $\sqrt{x^2 + y^2} \le 40\text{ m}$).
     3. Có tối thiểu **≥ 10 điểm LiDAR** thuộc vật đó.
2. **Bước 2 — Chọn đúng lớp (5 lớp chuẩn trong `task.json`):**
   - `Car` *(xanh dương `#3399ff`)*: sedan, hatchback, SUV, MPV chở người. *(Tham khảo: ~4,0 × 1,8 × 1,5 m)*
   - `Van` *(cam `#ff9900`)*: xe thùng kín chở hàng, minibus cỡ nhỏ. *(Tham khảo: ~4,8 × 1,9 × 2,0 m)*
   - `Truck` *(tím `#cc33cc`)*: xe tải, đầu kéo. **Không gán** rơ-moóc rời đỗ không đầu kéo. *(Tham khảo: từ 6,0 × 2,3 × 2,8 m)*
   - `Pedestrian` *(xanh lá `#33cc33`)*: người đứng, đi, chạy, **người đang dắt xe đạp**. Tính cả balô/túi mang theo. **Không gán** người ngồi trong xe, hình trên biển quảng cáo. *(Tham khảo: ~0,6 × 0,6 × 1,75 m)*
   - `Cyclist` *(đỏ `#ff3333`)*: **người đang ngồi trên xe đạp**, gộp 1 khối cho cả người và xe. **Không gán** xe đạp dựng không người. *(Tham khảo: ~1,8 × 0,7 × 1,7 m)*
3. **Bước 3 — Vẽ chế độ `Shape` & căn đủ 3 hình chiếu (Top – Side – Front):**
   - **Bắt buộc chọn chế độ `Shape`** (tuyệt đối chưa dùng Track ở Phase 1).
   - **Ôm sát thân xe:** không tính gương chiếu hậu và ăng-ten.
   - **Đáy chạm mặt đường:** soi hình chiếu Side & Front — đáy cuboid vừa chạm điểm mặt đất (không lơ lửng, không chìm xuống đất).
   - **Vật chỉ thấy một phần (bị che / ở góc nghiêng):** **không co cuboid theo đám điểm ít ỏi!** Phải vẽ theo kích thước thật của xe/người (soi frame rõ nhất hoặc dùng kích thước tham khảo ở Bước 2).
4. **Bước 4 — Chốt hướng mũi khối (Yaw ≤ 15°):**
   - Mũi cuboid chỉ thẳng về **đầu xe** hoặc **phía mặt người**.
   - Nếu vật đứng xa/khó nhìn đầu–đuôi trên 1 frame, tua sang frame trước/sau để nhìn chiều di chuyển rồi xoay đúng hướng (lỗi ngược 180° sẽ bị `ghep.py` phạt ngay lập tức).
5. **Bước 5 — Điền 3 thuộc tính & để trống `gid`:**
   - `occlusion`: `0` (thấy gần đủ) | `1` (che < 50%) | `2` (che > 50%, vẫn còn ≥ 10 điểm).
   - `truncated`: `có` nếu bị cắt ở mép ảnh camera, ngược lại `không`.
   - `uncertain`: `có` nếu chưa chắc chắn lớp hoặc kích thước (đồng thời nhắn **Nhật Anh** để chốt), ngược lại `không`.
   - `gid`: **ĐỂ TRỐNG HOÀN TOÀN** ở Phase 1!
   - Nhấn **`Ctrl+S`** (Mac: `Cmd+S`) ngay sau mỗi frame.

---

## P1.2. Lịch trình Từng Mốc Phút Chính Xác Cho Phase 1 (Phút 0 → 130)

### Giai đoạn Tiền Phase 1 — Nền móng Đồng thuận (Phút 0–40)

| Mốc phút | Duy (STT 1 · `0–4`) | Nhật Anh (STT 2 · `4–9`) | Đức Cường (STT 3 · `9–15`) | Mạnh Hùng (STT 4 · `15–24`) |
|---|---|---|---|---|
| **0–15'** | Chốt tên repo public, mời 3 bạn, chép 3 sổ từ `mau/` ra gốc, điền `TEAM.md`, push khung. Mở CVAT 2.81.0 tạo task `P1`. | Gửi email cho Duy, chờ link → `git clone`, bật CVAT 2.81.0 tạo task `P1`. | Gửi email cho Duy, chờ link → `git clone`, bật CVAT 2.81.0 tạo task `P1`. | Gửi email cho Duy, chờ link → `git clone`, bật CVAT 2.81.0 tạo task `P1`. |
| **15–20'** | Cả 4 người mở job `P1`, xác nhận thấy đủ point cloud, ảnh camera, 5 lớp, frame `0–24` trống hoàn toàn. Đọc nhanh `GUIDELINE.md`. | *(nt)* | *(nt)* | *(nt)* |
| **20–32'** | Gán độc lập **frame 0 & frame 12** trong `P1`. | Gán độc lập **frame 0 & frame 12** trong `P1`. | Gán độc lập **frame 0 & frame 12** trong `P1`. | Gán độc lập **frame 0 & frame 12** trong `P1`. |
| **32–40'** | So chéo 4 máy: đếm số vật từng frame, đối chiếu từng ca lệch lớp/kích thước/hướng. Giữ frame 0, xóa frame 12. | **Chốt toàn bộ quy ước vào `QUYET_DINH.md`**, push lên GitHub. Xóa frame 0 & 12. | Đối chiếu xong giữ frame 12, xóa frame 0. | Ghi lại số điểm bất đồng ban đầu (dùng cho `group_report.md`). Xóa frame 0 & 12. |

### Giai đoạn Cốt lõi Phase 1 — Gán Độc lập, Khóa Bản Gốc, Kiểm chéo & Ghép (Phút 40–130)

> **Kỷ luật thời gian:** Mốc **Phút 100** là **giờ đóng sổ gán độc lập**. Phải chừa trọn **30 phút cuối (100–130')** cho xuất `goc/`, ghép lần 1, kiểm chéo, sửa `khac_biet_p1.csv`, ghép lần 2, chạy `kiem_tra.py` và push `Phase 1`. Không được kéo dài thời gian gán tới phút 115!

| Mốc phút | Duy (STT 1 · `0–4`) | Nhật Anh (STT 2 · `4–9`) | Đức Cường (STT 3 · `9–15`) | Mạnh Hùng (STT 4 · `15–24`) |
|---|---|---|---|---|
| **40–42'** | `git pull` đọc lại `QUYET_DINH.md` đã chốt. | Nhắc cả nhóm áp dụng đúng các dòng vừa chốt trong `QUYET_DINH.md`. | `git pull` đọc lại `QUYET_DINH.md`. | `git pull` đọc lại `QUYET_DINH.md`. |
| **42–70'** *(Block gán 1)* | Gán độc lập **frame 0, 1, 2** (~9–10p/frame vì đầu đoạn đông vật). Soi kỹ 3 hình chiếu. | Gán độc lập **frame 4, 5, 6** (~9p/frame). Trả lời nhanh ca khó nếu nhóm hỏi và ghi `QUYET_DINH.md`. | Gán độc lập **frame 9, 10, 11, 12** (~7p/frame; frame 12 đã có nền từ hiệu chỉnh). | Gán độc lập **frame 15, 16, 17, 18, 19** (~5–6p/frame). |
| **70–72'** *(Check-in nhanh)* | **Check-in 2 phút:** Báo tiến độ số frame đã xong trên chat nhóm; ai gặp ca khó/không chắc lớp báo ngay cho Nhật Anh chốt vào `QUYET_DINH.md`. | *(nt)* | *(nt)* | *(nt)* |
| **72–95'** *(Block gán 2)* | Gán độc lập **frame 3, 4**. Đảm bảo **Frame 4** (frame gối) cực kỳ chuẩn kích thước & hướng. | Gán độc lập **frame 7, 8, 9**. Đảm bảo **Frame 4 & Frame 9** chuẩn chỉnh. | Gán độc lập **frame 13, 14, 15**. Đảm bảo **Frame 9 & Frame 15** chuẩn chỉnh. | Gán độc lập **frame 20, 21, 22, 23, 24**. Đảm bảo **Frame 15** chuẩn chỉnh. |
| **95–100'** *(Tự soát cá nhân)* | Tự rà lại đủ 5 frame `0–4`: không sót vật ≤ 40m, đáy chạm đất, không ngược hướng, `gid` trống, bấm **`Ctrl+S`**. | Tự rà lại đủ 6 frame `4–9`: kiểm kỹ 3 hình chiếu, `occlusion`/`truncated`, `gid` trống, bấm **`Ctrl+S`**. | Tự rà lại đủ 7 frame `9–15`: kiểm kỹ 3 hình chiếu, `gid` trống, bấm **`Ctrl+S`**. | Tự rà lại đủ 10 frame `15–24`: kiểm kỹ 3 hình chiếu, `gid` trống, bấm **`Ctrl+S`**. |
| **100–105'** *(🔒 KHÓA BẢN GỐC `goc/`)* | **Backup Task `P1`** → giải nén ở thư mục **NGOÀI repo** → copy `annotations.json` thành **cả 2 file**: `nop_bai/p1/goc/1.json` (**KHÓA CỨNG**) và `nop_bai/p1/1.json` → commit & push. | Backup `P1` → giải nén ngoài repo → copy thành `nop_bai/p1/goc/2.json` (**KHÓA CỨNG**) và `nop_bai/p1/2.json` → `git pull --rebase` → push. | Backup `P1` → giải nén ngoài repo → copy thành `nop_bai/p1/goc/3.json` (**KHÓA CỨNG**) và `nop_bai/p1/3.json` → `git pull --rebase` → push. | Backup `P1` → giải nén ngoài repo → copy thành `nop_bai/p1/goc/4.json` (**KHÓA CỨNG**) và `nop_bai/p1/4.json` → `git pull --rebase` → push. |
| **105–108'** *(Ghép lần 1)* | `git pull` đủ 4 file → chạy `tools/ghep.py` lần 1 → mở `khac_biet_p1.csv`, **lưu số dòng lỗi ban đầu** và gửi ngay nội dung `khac_biet_p1.csv` lên chat nhóm. | `git pull` → tự chạy lệnh `tools/ghep.py` để có `nhom_p1.zip` trên máy (để kiểm chéo khúc 3). | `git pull` → tự chạy lệnh `tools/ghep.py` để có `nhom_p1.zip` trên máy (để kiểm chéo khúc 4). | `git pull` → tự chạy lệnh `tools/ghep.py` để có `nhom_p1.zip` trên máy (để kiểm chéo khúc 1). Lưu số dòng ban đầu của `khac_biet_p1.csv`. |
| **108–115'** *(Kiểm chéo vòng tròn)* | Mở `nhom_p1.zip` trên CVAT (tạo task tạm `Check_P1`) → **kiểm khúc `4–9` của Nhật Anh** → nhắn lỗi (Frame, Vật, Vấn đề) cho Nhật Anh & Mạnh Hùng. | Mở `nhom_p1.zip` → **kiểm khúc `9–15` của Đức Cường** → nhắn lỗi cho Đức Cường & Mạnh Hùng. | Mở `nhom_p1.zip` → **kiểm khúc `15–24` của Mạnh Hùng** → nhắn lỗi cho Mạnh Hùng. | Mở `nhom_p1.zip` → **kiểm khúc `0–4` của Duy** → nhắn lỗi cho Duy. **Tổng hợp toàn bộ lỗi 4 vòng + lệch kích thước/hướng vào `KIEM_CHEO.md`**. |
| **115–123'** *(Sửa sạch lỗi & đồng bộ frame gối)* | Cùng **Nhật Anh** chốt & sửa hết dòng `1-2` (Frame 4); sửa lỗi khúc `0–4` trên task `P1`. Xuất đè **CHỈ vào `nop_bai/p1/1.json`** (không sửa `goc/1.json`). | Cùng **Duy** sửa dòng `1-2` (Frame 4), cùng **Đức Cường** sửa dòng `2-3` (Frame 9), sửa lỗi khúc `4–9`. Cập nhật `QUYET_DINH.md` nếu có ca mới. Xuất đè **CHỈ vào `nop_bai/p1/2.json`** → push. | Cùng **Nhật Anh** sửa dòng `2-3` (Frame 9), cùng **Mạnh Hùng** sửa dòng `3-4` (Frame 15), sửa lỗi khúc `9–15`. Xuất đè **CHỈ vào `nop_bai/p1/3.json`** → push. | Cùng **Đức Cường** sửa dòng `3-4` (Frame 15), sửa lỗi khúc `15–24`. Xuất đè **CHỈ vào `nop_bai/p1/4.json`**. Đánh dấu `Đã sửa` trong `KIEM_CHEO.md` → push. |
| **123–127'** *(Ghép chốt lần 2)* | `git pull` đủ 4 bản sửa → chạy lại `tools/ghep.py` → kiểm tra `khac_biet_p1.csv` phải đạt **0 dòng lỗi** (nếu còn dòng nào, 2 người liên quan sửa nóng ngay trong 2 phút và ghép lại). Chép `nhom_p1.json` thành **`nop_bai/p1/nhom.json`**. | Trực chiến sửa nóng nếu còn sót lỗi `1-2` hoặc `2-3`. | Trực chiến sửa nóng nếu còn sót lỗi `2-3` hoặc `3-4`. | Lưu lại số dòng `khac_biet_p1.csv` sau xử lý (mục tiêu = `0`). Xác nhận `KIEM_CHEO.md` đã push đủ. |
| **127–130'** *(✅ Tự kiểm & Push `Phase 1`)* | Chạy `python tools/kiem_tra.py --phase 1 --so-nguoi 4` → **phải báo `ĐẠT Phase 1: 0 lỗi`**. Chạy `git status --short` kiểm tra sạch rác → `git add` đúng file → **`git commit -m "Phase 1"`** → `git push` **TRƯỚC PHÚT 130**. | Xác nhận trên GitHub thấy commit `Phase 1` đủ `2.json`, `goc/2.json`, `QUYET_DINH.md`. | Xác nhận trên GitHub thấy commit `Phase 1` đủ `3.json`, `goc/3.json`. | Xác nhận trên GitHub thấy commit `Phase 1` đủ `4.json`, `goc/4.json`, `KIEM_CHEO.md`. |

---

## P1.3. Giải mã 100% Lỗi trong `khac_biet_p1.csv` & Cách Xử lý Chính xác

Dựa trực tiếp trên logic đối sánh của `tools/ghep.py` tại các frame gối (`4`, `9`, `15`):

| Thông báo cột `van_de` | Nguyên nhân kỹ thuật trong `ghep.py` | Cặp xử lý | Cách xử lý dứt điểm |
|---|---|---|---|
| `chỉ người k gán` hoặc `chỉ người k+1 gán` | Một người bỏ sót vật (hoặc gán thừa khối ma), **hoặc** hai người gán cùng 1 vật nhưng tâm `(x, y)` lệch nhau **> 2,0 m** | Người `k` & `k+1` (cột `x, y` cho tọa độ chính xác) | Mở đúng `frame` tại tọa độ `(x, y)` trên ảnh camera & point cloud. Kiểm tra điều kiện 40 m + ≥ 10 điểm: nếu đủ điều kiện thì người thiếu bổ sung (hoặc căn lại tâm khối); nếu không đủ thì người thừa xóa. Bất đồng → **Nhật Anh** chốt vào `QUYET_DINH.md`. |
| `khác lớp: <A> / <B>` | Hai người gắn 2 tên lớp khác nhau cho cùng 1 vật (hay gặp nhất: `Car`/`Van`, `Van`/`Truck`, `Pedestrian`/`Cyclist`) | Người `k` & `k+1` | Xem kỹ ảnh camera đối chiếu `GUIDELINE.md` (người dắt xe đạp = `Pedestrian`, người ngồi trên xe đạp = `Cyclist`; xe thùng kín = `Van`). Cả hai sửa về cùng 1 lớp. |
| `kích thước lệch quá 15%` | Một trong 3 chiều Dài/Rộng/Cao chênh nhau $> 15\%$ so với chiều nhỏ hơn | Người `k` & `k+1` + **Mạnh Hùng (QC)** | So 3 chiều `(L, W, H)` ở bảng thuộc tính khối trên CVAT của hai máy (thường do 1 người co khối theo đám điểm bị che khuất). Thống nhất kích thước thật theo frame nhìn rõ nhất; cả hai nhập cùng kích thước đó. |
| `hướng lệch quá 15 độ` | Góc xoay `yaw` lệch $> 15^\circ$ (phổ biến nhất là ngược đầu–đuôi $180^\circ$) | Người `k` & `k+1` + **Mạnh Hùng (QC)** | Xem ảnh camera và hướng di chuyển ở frame liền trước/sau; xoay mũi cuboid về đúng đầu xe / mặt người cho cả hai máy. |

> **Mẹo xử lý nhanh khi sửa frame gối:** Vì `tools/ghep.py` lấy dữ liệu của **người đứng trước** tại frame gối (`4` lấy của Duy, `9` lấy của Nhật Anh, `15` lấy của Đức Cường) đưa vào `nhom.json`, sau khi hai người thống nhất khối nào đúng hơn, **cả hai người đều phải cập nhật lại giống nhau** trên file `nop_bai/p1/<số>.json` để lần chạy `ghep.py` thứ 2 báo `0` lỗi và khối ở frame nối khớp mượt khi chuyển sang Phase 2!

---

## P1.4. Bộ Lệnh Chuẩn Thực thi Phase 1 (Copy–Paste dùng ngay)

### Trên Windows (PowerShell)
```powershell
# 1. Ghép Phase 1 (chạy tại thư mục gốc repo)
python tools/ghep.py nop_bai/p1/1.json nop_bai/p1/2.json nop_bai/p1/3.json nop_bai/p1/4.json --goc cvat/d26_nhom_backup.zip --ra nhom_p1.zip --bao-cao khac_biet_p1.csv

# 2. Xem nhanh số dòng lỗi trong khac_biet_p1.csv (chỉ còn 1 dòng header = 0 lỗi!)
Get-Content khac_biet_p1.csv

# 3. Khi khac_biet_p1.csv đã sạch lỗi, chép nhom_p1.json thành nop_bai/p1/nhom.json
Copy-Item nhom_p1.json nop_bai/p1/nhom.json -Force

# 4. Chạy tự kiểm tra Phase 1 (BẮT BUỘC 0 LỖI)
python tools/kiem_tra.py --phase 1 --so-nguoi 4

# 5. Kiểm tra trạng thái Git sạch (KHÔNG có .zip mới, KHÔNG có data/pointcloud/, KHÔNG có annotations.json ở gốc)
git status --short

# 6. Commit đúng lời nhắn mốc Phase 1 và push trước phút 130
git add TEAM.md QUYET_DINH.md KIEM_CHEO.md nop_bai/p1/
git commit -m "Phase 1"
git push origin main
```

### Trên macOS / Linux (Bash/Zsh)
```bash
python3 tools/ghep.py nop_bai/p1/1.json nop_bai/p1/2.json nop_bai/p1/3.json nop_bai/p1/4.json --goc cvat/d26_nhom_backup.zip --ra nhom_p1.zip --bao-cao khac_biet_p1.csv
cat khac_biet_p1.csv
cp nhom_p1.json nop_bai/p1/nhom.json
python3 tools/kiem_tra.py --phase 1 --so-nguoi 4
git status --short
git add TEAM.md QUYET_DINH.md KIEM_CHEO.md nop_bai/p1/
git commit -m "Phase 1"
git push origin main
```

---

## P1.5. Cổng Nghiệm thu Phase 1 (Pre-Push Gate Trước Phút 130)

Trưởng nhóm (**Nguyễn Bá Duy**) tick đủ **10/10 ô** dưới đây trước khi gõ `git push` mốc `Phase 1`:

- [ ] `TEAM.md` đã điền đủ 4 thành viên (`STT 1..4`), **không còn** `<Level>`, `<TenNhom>`, `<HoVaTen>`, `<MSSV>`, `<số>`, hay `...`.
- [ ] `QUYET_DINH.md` ở thư mục gốc đã có các dòng quyết định từ buổi hiệu chỉnh frame 0 & 12 (và các ca phát sinh).
- [ ] `KIEM_CHEO.md` ở thư mục gốc đã ghi lỗi kiểm chéo Phase 1 và đánh dấu đã sửa.
- [ ] Có đủ 4 file bản gốc cá nhân `nop_bai/p1/goc/1.json` .. `4.json` — **đảm bảo nguyên bản trước khi sửa kiểm chéo**, không rỗng.
- [ ] Có đủ 4 file bản sau sửa `nop_bai/p1/1.json` .. `4.json` — đã sửa xong kiểm chéo và frame gối.
- [ ] Đã đổi tên/copy thành **`nop_bai/p1/nhom.json`** (tuyệt đối **không** để tồn tại file `nop_bai/p1/nhom_p1.json`).
- [ ] `khac_biet_p1.csv` lần ghép chốt cuối cùng còn **0 dòng lỗi** (và đã ghi lại số dòng lần đầu & lần cuối cho **Mạnh Hùng**).
- [ ] Chạy `python tools/kiem_tra.py --phase 1 --so-nguoi 4` in ra: **`ĐẠT Phase 1: 0 lỗi`**.
- [ ] `git status --short` xác nhận **không stage** bất kỳ tệp `.zip` nào (như `nhom_p1.zip`, backup CVAT), không stage `khac_biet_p1.csv`, `annotations.json`, `task.json`, `data/pointcloud/`.
- [ ] Push thành công commit có lời nhắn **`Phase 1`** lên repo công khai **trước phút 130**, và từ thời điểm này **đóng băng hoàn toàn thư mục `nop_bai/p1/`**!
