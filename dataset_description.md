# Mô tả bộ dữ liệu thô (data/raw)

**Dự án:** FBG-BK
**Ngày cập nhật:** 2026-03-05

---

## 1. Tổng quan

Thư mục `data/raw/` chứa dữ liệu thô thu thập từ hệ thống cảm biến FBG (Fiber Bragg Grating) và gia tốc kế PCB (Piezoelectric accelerometer). Dữ liệu được tổ chức thành **5 phiên đo** (v1 → v5), mỗi phiên tương ứng với một lần thí nghiệm riêng biệt.

Mỗi phiên đo gồm hai loại dữ liệu:

| Loại dữ liệu | Thiết bị | Thư mục | Tần số lấy mẫu | Số kênh |
|---|---|---|---|---|
| **FBG** | Bộ giải điều chế FBG | `fbg_raw/` | 800 Hz | 14 bước sóng |
| **PCB** (gia tốc kế) | NI DAQ | `pcb_raw/` (v2–v5) hoặc `fcb_raw/` (v1) | 2000 Hz | 8 kênh |

Mỗi phiên đo gồm **8 setup** (cấu hình đo), mỗi setup thu thập đồng thời dữ liệu FBG và PCB.

---

## 2. Chi tiết từng phiên đo

### 2.1. v1 — Phiên đo ngày 02/03/2026

- **Ngày đo:** 02/03/2026
- **FBG:** 8 file CSV (`setup1.csv` → `setup8.csv`), phân tách bằng dấu phẩy
- **PCB:** Thư mục `fcb_raw/`, 8 file CSV (ví dụ: `setup1_20260302_155424.csv`)
- **Thời lượng mỗi setup:** ~5,5 phút (FBG: 250.000 mẫu × 312,5 s; PCB: ~666.000 mẫu × 333 s)
- **Lưu ý:** Phiên đo duy nhất sử dụng tên thư mục `fcb_raw` thay vì `pcb_raw`

### 2.2. v2 — Phiên đo sáng ngày 03/03/2026

- **Ngày đo:** 03/03/2026 (buổi sáng)
- **FBG:** 8 file không có phần mở rộng (`setup1` → `setup8`), phân tách bằng **tab**
- **PCB:** Thư mục `pcb_raw/`, 8 file CSV
- **Thời lượng mỗi setup:** ~5,5 phút (FBG: 250.000 mẫu; PCB: ~660.000 mẫu × 330 s)

### 2.3. v3 — Phiên đo chiều ngày 03/03/2026 (lần 1)

- **Ngày đo:** 03/03/2026 (buổi chiều, ~16h)
- **FBG:** 8 file không có phần mở rộng + 1 file `setup1.csv` (bản sao dạng CSV, phân tách bằng dấu phẩy); các file còn lại phân tách bằng **tab**
- **PCB:** Thư mục `pcb_raw/`, 8 file CSV
- **Thời lượng mỗi setup:** ~5,1 phút (FBG: 250.000 mẫu; PCB: ~614.000 mẫu × 307 s)

### 2.4. v4 — Phiên đo chiều ngày 03/03/2026 (lần 2)

- **Ngày đo:** 03/03/2026 (buổi chiều, ~17h)
- **FBG:** 8 file không có phần mở rộng, phân tách bằng **tab**
- **PCB:** Thư mục `pcb_raw/`, 8 file CSV
- **Thời lượng mỗi setup:** ~5,6 phút (FBG: 250.000 mẫu; PCB: ~670.000 mẫu × 335 s)

### 2.5. v5 — Phiên đo ngày 04/03/2026

- **Ngày đo:** 04/03/2026
- **FBG:** 8 file không có phần mở rộng, phân tách bằng **tab**
- **PCB:** Thư mục `pcb_raw/`, 8 file CSV
- **Thời lượng mỗi setup:** thay đổi, từ ~5,4 đến ~12,1 phút (PCB: 652.000 → 1.452.000 mẫu)
- **Lưu ý:** Setup 1 có thời lượng dài hơn đáng kể so với các setup còn lại (~12 phút so với ~5–6 phút)

---

## 3. Định dạng dữ liệu

### 3.1. Dữ liệu FBG

Tất cả các file FBG đều có cấu trúc:

| Cột | Ý nghĩa |
|---|---|
| `Time [sec]` | Thời gian tương đối (bắt đầu từ 0) |
| `Wavelength 1[nm]` → `Wavelength 14[nm]` | Bước sóng Bragg của 14 kênh cảm biến (đơn vị: nm) |

- **Tần số lấy mẫu:** 800 Hz (bước thời gian ≈ 0,00125 s)
- **Số mẫu mỗi setup:** 250.000 (thời lượng ≈ 312,5 s)
- **Phân tách:** dấu phẩy (v1, v3 `setup1.csv`) hoặc tab (v2–v5)

### 3.2. Dữ liệu PCB (gia tốc kế)

File CSV có phần header (5 dòng bắt đầu bằng `#`) chứa metadata:

```
# NI DAQ Data Acquisition
# Start Time (UTC): 2026-03-02 08:54:24 UTC
# Sample Rate: 2000 Hz
# Channels: 8
#
```

Tiếp theo là dòng tiêu đề cột và dữ liệu:

| Cột | Ý nghĩa |
|---|---|
| `Time (UTC epoch s)` | Thời gian tuyệt đối (Unix epoch, đơn vị: giây) |
| `Channel 1 (g)` → `Channel 8 (g)` | Gia tốc đo được từ 8 kênh cảm biến (đơn vị: g) |

- **Tần số lấy mẫu:** 2000 Hz (bước thời gian = 0,0005 s)
- **Phân tách:** dấu phẩy

---

## 4. Tóm tắt so sánh các phiên đo

| Phiên | Ngày đo | FBG separator | Tên thư mục PCB | Thời lượng PCB/setup | Ghi chú |
|---|---|---|---|---|---|
| **v1** | 02/03/2026 | dấu phẩy | `fcb_raw` | ~5,5 phút | Tên thư mục khác (`fcb_raw`) |
| **v2** | 03/03/2026 sáng | tab | `pcb_raw` | ~5,5 phút | |
| **v3** | 03/03/2026 chiều | tab (+ 1 CSV) | `pcb_raw` | ~5,1 phút | Có file `setup1.csv` bổ sung |
| **v4** | 03/03/2026 chiều | tab | `pcb_raw` | ~5,6 phút | |
| **v5** | 04/03/2026 | tab | `pcb_raw` | 5,4–12,1 phút | Thời lượng không đồng nhất |

---

## 5. Dữ liệu khác trong `data/raw/`

Ngoài 5 phiên đo chính, thư mục `data/raw/` còn chứa:

- **`20260302.rar`, `20260303.rar`, `20260303_afternoon_magnet.rar`**: File nén chứa dữ liệu gốc
- **`20260303_afternoon_hand/`**: Dữ liệu đo kích thích bằng tay, gồm 8 thư mục `TH1` → `TH8`
- **`20260304_5min/`**: Dữ liệu đo 5 phút, gồm 8 thư mục `TH1` → `TH8` (mỗi thư mục chứa ảnh cấu hình và dữ liệu setup)
- **`raw_0203to0403.rar`**: File nén tổng hợp dữ liệu từ 02/03 đến 04/03

