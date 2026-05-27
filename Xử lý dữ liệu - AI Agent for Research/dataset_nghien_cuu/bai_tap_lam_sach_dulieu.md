# 🧹 BÀI TẬP: LÀM SẠCH VÀ CHUẨN HOÁ DỮ LIỆU
## File thực hành: `Khao_sat_Hai_long_NhanVien_2024.xlsx`
### Công cụ: Claude Code + VS Code + Python (pandas)

---

> **📌 Tình huống thực tế:**
> Bạn vừa nhận file Excel từ bộ phận Nhân sự. File được tổng hợp thủ công
> từ nhiều nguồn trong 2 tháng, nhiều người cùng nhập liệu.
> Nhiệm vụ: **tìm, ghi nhận và xử lý tất cả vấn đề dữ liệu** trước khi phân tích.

---

## 🗂️ CẤU TRÚC FILE EXCEL

| Sheet | Nội dung | Số dòng |
|-------|---------|---------|
| DANH SACH NHAN VIEN | Thông tin cá nhân + phân loại | ~157 |
| KET QUA KHAO SAT | Điểm Likert 10 câu hỏi | ~152 |
| PHAN HOI MO | 3 câu hỏi mở dạng văn bản | 150 |
| GHI CHU | Data dictionary | — |

---

## 📋 DANH SÁCH 10 VẤN ĐỀ CẦN TÌM & XỬ LÝ

### ❶ Giá trị không nhất quán — Categorical

**Mô tả:** Cùng một giá trị nhưng được nhập theo nhiều cách khác nhau.

| Cột | Ví dụ lỗi | Giá trị đúng |
|-----|-----------|-------------|
| Giới tính | `"nam"`, `"NAM"`, `"N"`, `"Male"`, `"M"`, `"1"` | `"Nam"` |
| Giới tính | `"nữ"`, `"NU"`, `"F"`, `"Female"`, `"0"` | `"Nữ"` |
| Phòng ban | `"KD"`, `"Sales"`, `"KINH DOANH"`, `"Kinh Donh"` | `"Kinh doanh"` |
| Phòng ban | `"CNTT"`, `"I.T"`, `"Công nghệ TT"` | `"IT"` |
| Vị trí | `"NV"`, `"Staff"`, `"nhan vien"` | `"Nhân viên"` |
| Vị trí | `"QL"`, `"Manager"`, `"MGR"` | `"Quản lý"` |

---

### ❷ Khoảng trắng thừa (Trailing / Leading Spaces)

**Mô tả:** Dữ liệu có dấu cách vô hình ở đầu hoặc cuối chuỗi.

```
" Nam "  ≠  "Nam"
"Kinh doanh  "  ≠  "Kinh doanh"
```
Lỗi này khiến các phép so sánh, group-by bị sai kết quả mà rất khó phát hiện bằng mắt thường.

---

### ❸ Dữ liệu thiếu — Missing Values

**Mô tả:** Ô bỏ trống, ghi "N/A", "Không biết", hoặc dòng rỗng hoàn toàn.

- `None`, `NaN` (pandas tự nhận diện)
- `""` (chuỗi rỗng)
- `"N/A"`, `"Không biết"`, `"..."` (cần chuyển về `NaN`)
- Dòng rỗng hoàn toàn (4 dòng)

---

### ❹ Dòng trùng lặp — Duplicates

**Mô tả:** Cùng một người được nhập 2 lần do copy nhầm.

- Sheet 1 (Danh sách NV): **4 dòng** bị duplicate
- Sheet 2 (Kết quả KS): **2 dòng** bị duplicate

---

### ❺ Kiểu dữ liệu sai — Wrong Data Types

**Mô tả:** Số được lưu dưới dạng text, không thể tính toán trực tiếp.

| Cột | Lỗi | Kết quả kỳ vọng |
|-----|-----|----------------|
| Tuổi | `"25 tuổi"`, `"28.0"` | `25`, `28` (int) |
| Thâm niên | `"3 năm"`, `"5 years"` | `3.0`, `5.0` (float) |
| Likert Q1–Q10 | `"4"`, `" 3 "`, `"4.0"` | `4`, `3`, `4` (int) |

---

### ❻ Giá trị ngoại lệ — Outliers

**Mô tả:** Giá trị tồn tại về mặt kỹ thuật nhưng phi thực tế.

| Cột | Lỗi | Ghi chú |
|-----|-----|---------|
| Tuổi | `5`, `150` | Nhân viên không thể 5 tuổi hoặc 150 tuổi |
| Thâm niên | `-1.5`, `-3.0` | Thâm niên âm vô nghĩa |

---

### ❼ Likert ngoài thang đo (1–5)

**Mô tả:** Giá trị điểm đánh giá nằm ngoài thang 1–5 hợp lệ.

```
0  → không hợp lệ (nhỏ hơn 1)
6  → không hợp lệ (lớn hơn 5)
"Đồng ý"  → text, không phải số
"TB"       → viết tắt, không phải số
```

---

### ❽ Ngày tháng không thống nhất định dạng

**Mô tả:** Cùng là ngày khảo sát nhưng 4 định dạng khác nhau:

```
30/03/2024   (DD/MM/YYYY)  ← chuẩn Việt Nam
03-30-2024   (MM-DD-YYYY)  ← kiểu Mỹ
2024/03/30   (YYYY/MM/DD)  ← kiểu ISO
30.03.2024   (DD.MM.YYYY)  ← kiểu châu Âu
```

---

### ❾ Dấu phẩy/chấm thập phân không nhất quán

**Mô tả:** Một số máy tính dùng dấu phẩy (`,`) thay vì dấu chấm (`.`) cho số thập phân.

```
"3,5"  →  cần đổi thành  3.5
"2,0"  →  cần đổi thành  2.0
```

---

### ❿ Phản hồi mở — Vấn đề định tính

**Mô tả (Sheet PHAN HOI MO):**

| Lỗi | Ví dụ | Xử lý |
|-----|-------|-------|
| ALL CAPS | `"MỨC LƯƠNG CHƯA TƯƠNG XỨNG..."` | Normalize về Title Case hoặc Sentence case |
| Trả lời cụt | `"ok"`, `"..."`, `"Không biết"` | Gán nhãn `"Không có phản hồi"` |
| Khoảng trắng thừa | `"  Đồng nghiệp rất tốt  "` | Strip whitespace |
| Ô trống | `None` | Gán nhãn `"Bỏ trống"` |
| Bị cắt cụt | `"Mức lương chưa tươn"` | Ghi nhận là không đầy đủ |

---

## 🚀 THỰC HÀNH: PROMPT TỪNG BƯỚC VỚI CLAUDE CODE

> Mở VS Code → mở folder `dataset_nghien_cuu` → Claude Code panel → paste prompt

---

### BƯỚC 0 — Cài đặt và đọc file

```
Đọc file Excel 'Khao_sat_Hai_long_NhanVien_2024.xlsx'.
Hiển thị tên các sheet, số dòng và số cột của từng sheet.
Cài thư viện cần thiết nếu chưa có.
```

---

### BƯỚC 1 — Tổng quan chất lượng dữ liệu

```
Đọc sheet 'DANH SACH NHAN VIEN' từ file Excel.
Tạo báo cáo chất lượng dữ liệu gồm:
1. Số dòng, số cột
2. Kiểu dữ liệu từng cột
3. Số giá trị thiếu (NaN) theo từng cột, kèm phần trăm
4. Số dòng trùng lặp hoàn toàn
5. Giá trị unique của các cột: Giới tính, Phòng ban, Vị trí
In kết quả ra màn hình theo định dạng dễ đọc.
```

---

### BƯỚC 2 — Xóa dòng trống và duplicate

```
Từ sheet 'DANH SACH NHAN VIEN':
1. Xóa tất cả dòng trống hoàn toàn (tất cả cột đều NaN)
2. Xóa các dòng trùng lặp, giữ lại dòng xuất hiện đầu tiên
3. In số dòng đã xóa mỗi bước
4. Lưu kết quả vào biến df_nv
```

---

### BƯỚC 3 — Xử lý khoảng trắng thừa

```
Với dataframe df_nv, áp dụng cho tất cả cột dạng text:
- Xóa khoảng trắng đầu và cuối chuỗi (strip)
- Chuẩn hoá khoảng trắng bên trong (xóa double space)
In số ô đã được chỉnh sửa.
```

---

### BƯỚC 4 — Chuẩn hoá Giới tính

```
Trong df_nv, chuẩn hoá cột 'Giới tính' theo quy tắc:
- Tất cả biến thể của "Nam": nam, NAM, N, Male, M, 1, Nam  → "Nam"
- Tất cả biến thể của "Nữ":  nữ, NU, F, Female, 0, Nũ     → "Nữ"
- Giá trị khác/không xác định → NaN

In bảng so sánh trước/sau và số lượng mỗi nhóm.
```

---

### BƯỚC 5 — Chuẩn hoá Phòng ban và Vị trí

```
Trong df_nv, chuẩn hoá cột 'Phòng ban' theo mapping:
- Kinh doanh: KD, Sales, KINH DOANH, kinh doanh, Kinh Donh → "Kinh doanh"
- Marketing:  MKT, MARKETING, marketing, Mkt               → "Marketing"
- Kế toán:    KT, ke toan, Accounting, KeToan              → "Kế toán"
- Nhân sự:    HR, nhan su, Human Resource, Nhân Sự         → "Nhân sự"
- Sản xuất:   SX, san xuat, Production, SanXuat            → "Sản xuất"
- IT:         CNTT, Công nghệ TT, i.t, Information Technology → "IT"

Tương tự cho cột 'Vị trí':
- Nhân viên:   NV, Staff, nhan vien          → "Nhân viên"
- Chuyên viên: CV, Specialist, chuyen vien  → "Chuyên viên"
- Trưởng nhóm: TN, Team Lead, TL           → "Trưởng nhóm"
- Quản lý:     QL, Manager, MGR, quan ly   → "Quản lý"

In kết quả unique sau khi chuẩn hoá.
```

---

### BƯỚC 6 — Xử lý cột Tuổi và Thâm niên

```
Trong df_nv, làm sạch cột 'Tuổi':
1. Xóa chữ "tuổi" nếu có (ví dụ "25 tuổi" → 25)
2. Chuyển về kiểu số nguyên (int)
3. Gán NaN cho các giá trị không thể chuyển đổi
4. Thay thế giá trị bất thường (tuổi < 18 hoặc > 65) bằng NaN
5. In thống kê: min, max, mean, số NaN

Làm tương tự cho cột 'Thâm niên (năm)':
1. Xóa chữ "năm", "years" nếu có
2. Đổi dấu phẩy thành dấu chấm thập phân ("3,5" → 3.5)
3. Chuyển về float
4. Gán NaN cho giá trị âm
```

---

### BƯỚC 7 — Làm sạch dữ liệu Likert (Sheet KS)

```
Đọc sheet 'KET QUA KHAO SAT'. Với tất cả cột từ Q1 đến Q10:
1. Xóa khoảng trắng nếu là dạng " 3 "
2. Chuyển về số nguyên (int)
3. Gán NaN cho các giá trị không thể chuyển (text như "Đồng ý", "TB", "N/A")
4. Gán NaN cho giá trị ngoài thang 1–5 (0 hoặc 6)
5. In báo cáo: số NaN và số giá trị bất thường đã xử lý mỗi cột

Lưu kết quả vào df_ks.
```

---

### BƯỚC 8 — Chuẩn hoá ngày tháng

```
Trong df_ks, xử lý cột 'Ngày KS':
Chuyển tất cả định dạng ngày khác nhau (DD/MM/YYYY, MM-DD-YYYY,
YYYY/MM/DD, DD.MM.YYYY) về một định dạng thống nhất: DD/MM/YYYY

In 5 ví dụ trước và sau khi chuyển đổi.
Đếm số dòng chuyển đổi thành công và số dòng lỗi.
```

---

### BƯỚC 9 — Làm sạch phản hồi mở (Sheet Định tính)

```
Đọc sheet 'PHAN HOI MO'. Xử lý 3 cột câu trả lời:
1. Strip khoảng trắng đầu cuối
2. Với ô bỏ trống (NaN, ""): gán "Không có phản hồi"
3. Với các câu trả lời quá ngắn (< 5 ký tự) như "ok", "...": gán "Phản hồi không hợp lệ"
4. Chuyển ALL CAPS về Sentence case (chỉ in hoa chữ cái đầu câu)
5. In thống kê: số "Không có phản hồi", số "Phản hồi không hợp lệ", số hợp lệ

Lưu kết quả vào df_phan_hoi.
```

---

### BƯỚC 10 — Tổng hợp & Xuất file sạch

```
Kết hợp 3 bảng đã làm sạch (df_nv, df_ks, df_phan_hoi) theo cột 'Mã NV'.
Xuất ra file Excel mới tên 'Du_lieu_SACH_2024.xlsx' với 3 sheet riêng biệt.
In báo cáo tổng kết:
- Số dòng trước và sau làm sạch mỗi sheet
- Tổng số vấn đề đã xử lý
- Phần trăm dữ liệu bị ảnh hưởng
```

---

## 🏆 BÀI TẬP NÂNG CAO

### Thử thách 1 — Viết hàm kiểm tra tự động
```
Viết một hàm Python tên 'kiem_tra_chat_luong(df)' nhận vào một
DataFrame và trả về báo cáo chất lượng dữ liệu dạng dict gồm:
- tong_dong, tong_cot
- so_missing (theo cột)
- so_duplicate
- so_outlier_likert (giá trị ngoài 1-5 ở các cột Q)
- danh_sach_van_de (list các vấn đề phát hiện được)
```

### Thử thách 2 — So sánh trước & sau
```
Tạo một báo cáo HTML so sánh trực quan dữ liệu trước và sau làm sạch:
- Bảng số liệu: dòng bị xóa, cột được chuyển đổi, giá trị được thay thế
- Biểu đồ cột: số missing values trước vs sau theo từng cột
Lưu vào file bao_cao_lam_sach.html
```

---

## 📊 KẾT QUẢ KỲ VỌNG SAU KHI LÀM SẠCH

| Chỉ số | Trước làm sạch | Sau làm sạch |
|--------|---------------|-------------|
| Số dòng (Sheet 1) | 157 | ~150 |
| Dòng trùng lặp | 4 | 0 |
| Dòng trống | 4 | 0 |
| Giá trị unique Giới tính | ~12 | 2 |
| Giá trị unique Phòng ban | ~15 | 6 |
| Giá trị Likert ngoài 1–5 | Nhiều | 0 |
| Missing values Tuổi | Có | Xử lý/gán NaN |
| Định dạng ngày | 4 loại | 1 loại thống nhất |

---

## 💡 GHI NHỚ: QUY TRÌNH CHUẨN DATA CLEANING

```
RAW DATA
    │
    ▼
1. KHÁM PHÁ  → Hiểu cấu trúc, kiểu dữ liệu, thống kê cơ bản
    │
    ▼
2. PHÁT HIỆN → Tìm missing, duplicate, outlier, inconsistency
    │
    ▼
3. XỬ LÝ    → Xóa, điền, chuẩn hoá, chuyển đổi
    │
    ▼
4. KIỂM TRA  → Xác nhận dữ liệu đã sạch (chạy lại kiểm tra)
    │
    ▼
5. LƯU TRỮ  → Lưu file sạch, ghi lại log các thay đổi
    │
    ▼
CLEAN DATA → SẴN SÀNG PHÂN TÍCH
```

---

*Bài tập này mô phỏng tình huống thực tế trong doanh nghiệp.*
*Dữ liệu đã được ẩn danh hoàn toàn. Chỉ dùng cho mục đích học tập.*
