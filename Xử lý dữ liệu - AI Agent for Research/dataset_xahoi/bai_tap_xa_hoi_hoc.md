# 👨‍👩‍👧‍👦 HƯỚNG DẪN THỰC HÀNH — PHÂN TÍCH DỮ LIỆU XÃ HỘI HỌC
## Công cụ: Claude Code + VS Code
### Chủ đề: Khảo sát Chất lượng Cuộc sống Hộ gia đình Việt Nam 2024

---

## 🗂️ CẤU TRÚC DỮ LIỆU

```
dataset_xahoi/
├── Khao_Sat_Chat_Luong_CuocSong_2024.xlsx   ← File dữ liệu chính (4 sheets)
└── bai_tap_xa_hoi_hoc.md                     ← File này
```

### Mô tả các sheet trong file Excel

| Sheet | Nội dung | Số dòng | Đơn vị quan sát |
|-------|---------|---------|----------------|
| `HO_GIA_DINH` | Thông tin chung về hộ: địa chỉ, loại hộ, nhà ở | ~206 | Hộ gia đình |
| `THANH_VIEN` | Thông tin từng thành viên: tuổi, học vấn, nghề nghiệp | ~845 | Cá nhân |
| `KINH_TE_HO` | Thu nhập, chi tiêu, tài sản của hộ | ~206 | Hộ gia đình |
| `HOAT_DONG_XH` | Tham gia cộng đồng, mạng lưới xã hội, hài lòng cuộc sống | ~203 | Hộ gia đình |

> ⚠️ **Lưu ý thiết kế:** Đây là dữ liệu **hai cấp** (nested/hierarchical):
> - Cấp hộ (HO_GIA_DINH, KINH_TE_HO, HOAT_DONG_XH): mỗi dòng = 1 hộ
> - Cấp cá nhân (THANH_VIEN): nhiều dòng = 1 hộ
> - Hai cấp được liên kết qua cột `ma_ho`

### Mô tả biến chính trong các sheet

**Sheet HO_GIA_DINH:**

| Tên cột | Ý nghĩa | Ghi chú |
|---------|---------|---------|
| `ma_ho` | Mã hộ gia đình (HO001–HO200) | Khóa nối |
| `tinh_thanh` | Tỉnh/Thành phố | 15 tỉnh đại diện |
| `khu_vuc` | Thành thị / Nông thôn | |
| `loai_ho` | Loại hộ gia đình | Cần chuẩn hóa |
| `so_thanh_vien` | Số thành viên trong hộ | |
| `loai_nha_o` | Kiên cố / Bán kiên cố / Tạm | |
| `dien_tich_m2` | Diện tích nhà ở (m²) | Có outlier |

**Sheet THANH_VIEN:**

| Tên cột | Ý nghĩa | Ghi chú |
|---------|---------|---------|
| `ma_ho` | Mã hộ (để nối với HO_GIA_DINH) | Khóa ngoại |
| `ma_thanh_vien` | Mã thành viên | |
| `quan_he_chu_ho` | Quan hệ với chủ hộ | |
| `nam_sinh` | Năm sinh | |
| `tuoi` | Tuổi | **Cần kiểm tra:** có khớp với năm sinh? |
| `gioi_tinh` | Giới tính | Nhiều cách viết |
| `trinh_do_hv` | Trình độ học vấn | Nhiều cách viết, cần chuẩn hóa |
| `nghe_nghiep` | Nghề nghiệp | Không chuẩn hóa |
| `tinh_trang_hn` | Tình trạng hôn nhân | |

**Sheet KINH_TE_HO:**

| Tên cột | Ý nghĩa | Ghi chú |
|---------|---------|---------|
| `thu_nhap_thang` | Thu nhập hàng tháng | **Đơn vị lộn xộn:** triệu/nghìn/đồng |
| `chi_tieu_thang` | Chi tiêu hàng tháng | Tương tự |
| `tiet_kiem_thang` | Tiết kiệm hàng tháng | Có thể âm → cần kiểm tra |
| `nguon_thu_nhap_chinh` | Nguồn thu nhập chính | |
| `co_vay_ngan_hang` | Có vay ngân hàng không | **Boolean lộn xộn** |
| `gia_tri_tai_san_trieu` | Giá trị tài sản (triệu VND) | |

**Sheet HOAT_DONG_XH:**

| Tên cột | Ý nghĩa | Ghi chú |
|---------|---------|---------|
| `tham_gia_hoi_doan` | Tham gia hội/đoàn thể | Boolean |
| `so_lan_tham_gia_thang` | Số lần tham gia/tháng | |
| `muc_do_hl_cuoc_song` | Hài lòng cuộc sống (1–5) | Likert, có thể lẫn text |
| `muc_do_an_toan` | Cảm giác an toàn (1–5) | Likert |
| `muc_do_hanh_phuc` | Chỉ số hạnh phúc (1–5) | Likert |
| `tiep_can_internet` | Có tiếp cận internet | Boolean |
| `so_thiet_bi_di_dong` | Số thiết bị di động | |

---

## 🚨 CÁC VẤN ĐỀ DỮ LIỆU CẦN LÀM SẠCH

| # | Loại lỗi | Sheet | Ví dụ cụ thể |
|---|---------|-------|-------------|
| 1 | **Boolean không nhất quán** | KINH_TE_HO, HOAT_DONG_XH | `"Có"`, `"có"`, `"CO"`, `"Yes"`, `"1"`, `"True"`, `"x"` vs `"Không"`, `"0"`, `"No"` |
| 2 | **Trình độ học vấn lộn xộn** | THANH_VIEN | `"Đại học"`, `"ĐH"`, `"DH"`, `"University"`, `"Cử nhân"` là một; `"Cao đẳng"`, `"CĐ"`, `"CD"` là một |
| 3 | **Tuổi vs năm sinh không khớp** | THANH_VIEN | `tuoi = 35` nhưng `nam_sinh = 1975` → không khớp với năm khảo sát 2024 |
| 4 | **Đơn vị thu nhập lộn xộn** | KINH_TE_HO | `thu_nhap_thang`: `15000000` (đồng), `15000` (nghìn đồng), `15` (triệu đồng) — cùng mức lương nhưng 3 con số khác nhau |
| 5 | **Giá trị âm vô lý** | KINH_TE_HO | `thu_nhap_thang = -5` hoặc `tiet_kiem_thang = -999` |
| 6 | **Nhiều giá trị trong 1 ô** | THANH_VIEN | `nghe_nghiep = "Công nhân, làm thêm buổi tối"` → không chuẩn hóa được |
| 7 | **Likert lẫn text** | HOAT_DONG_XH | `muc_do_hl_cuoc_song`: `3`, `4`, `"Bình thường"`, `"Khá hài lòng"` |
| 8 | **Tên tỉnh không chuẩn** | HO_GIA_DINH | Tương tự dataset kinh tế |
| 9 | **Missing values dạng text** | Tất cả | `"N/A"`, `"Không biết"`, `"Bỏ trống"`, `"-"`, `"..."` |
| 10 | **Hộ trong HO_GIA_DINH nhưng không có thành viên** | HO_GIA_DINH + THANH_VIEN | Một số `ma_ho` không có dòng nào trong THANH_VIEN |
| 11 | **Thành viên không có hộ tương ứng** | THANH_VIEN | Một số `ma_ho` trong THANH_VIEN không tồn tại trong HO_GIA_DINH |
| 12 | **Số thành viên không khớp** | HO_GIA_DINH + THANH_VIEN | `so_thanh_vien = 4` nhưng thực tế chỉ có 3 dòng trong THANH_VIEN |

---

## 🚀 CÁCH MỞ DỰ ÁN

1. Mở VS Code → File → Open Folder → chọn thư mục `dataset_xahoi`
2. Mở Claude Code panel ở sidebar
3. Gõ prompt tiếng Việt → Claude Code viết Python → bấm Run

> 💡 **Thư viện cần có:** pandas, openpyxl, matplotlib, seaborn
> Nếu chưa cài: `pip install pandas openpyxl matplotlib seaborn`

---

## 📋 BUỔI 1 — KHÁM PHÁ CẤU TRÚC DỮ LIỆU HAI CẤP

### Mục tiêu
- Hiểu khái niệm dữ liệu nhiều cấp (hộ gia đình và thành viên)
- Đọc file Excel nhiều sheet
- Phát hiện vấn đề chất lượng dữ liệu

---

### Bài tập 1.1 — Đọc và khám phá cấu trúc

**Prompt gợi ý:**

```
Đọc file "Khao_Sat_Chat_Luong_CuocSong_2024.xlsx" và:
1. Liệt kê tên và kích thước (số dòng × cột) của từng sheet
2. In ra 5 dòng đầu của sheet HO_GIA_DINH
3. In ra 10 dòng đầu của sheet THANH_VIEN (để thấy nhiều thành viên/hộ)
4. Từ THANH_VIEN, đếm số thành viên trung bình mỗi hộ
```

---

### Bài tập 1.2 — Phát hiện lỗi Boolean

**Prompt gợi ý:**

```
Trong sheet KINH_TE_HO, tìm cột "co_vay_ngan_hang":
1. Liệt kê tất cả các giá trị duy nhất trong cột này
2. Phân loại: giá trị nào có nghĩa là "Có"? Giá trị nào là "Không"?
3. Có giá trị nào không rõ nghĩa không?
4. Tương tự, kiểm tra cột "tiep_can_internet" trong sheet HOAT_DONG_XH
```

---

### Bài tập 1.3 — Phát hiện lỗi trình độ học vấn

**Prompt gợi ý:**

```
Trong sheet THANH_VIEN, cột "trinh_do_hv":
1. Đếm số lần xuất hiện của mỗi giá trị duy nhất
2. Nhận xét: có bao nhiêu cách viết khác nhau cho cùng một trình độ?
3. Thử phân nhóm: đâu là "Đại học", đâu là "Cao đẳng", đâu là "THPT"...?
```

---

### Bài tập 1.4 — Kiểm tra tính nhất quán giữa 2 sheet

**Prompt gợi ý:**

```
Kiểm tra tính nhất quán giữa sheet HO_GIA_DINH và THANH_VIEN:
1. Tìm các mã hộ (ma_ho) có trong HO_GIA_DINH nhưng không có trong THANH_VIEN
2. Tìm các mã hộ có trong THANH_VIEN nhưng không có trong HO_GIA_DINH
3. Với mỗi hộ, đếm số thành viên thực tế trong THANH_VIEN,
   so sánh với cột "so_thanh_vien" trong HO_GIA_DINH
4. Liệt kê các hộ có số liệu không khớp
```

---

## 🧹 BUỔI 2 — LÀM SẠCH DỮ LIỆU

### Mục tiêu
- Chuẩn hóa Boolean, học vấn, đơn vị thu nhập
- Xử lý giá trị thiếu và giá trị vô lý
- Sửa lỗi tuổi/năm sinh không khớp

---

### Bài tập 2.1 — Chuẩn hóa cột Boolean

**Prompt gợi ý:**

```
Trong sheet KINH_TE_HO, chuẩn hóa cột "co_vay_ngan_hang":
1. Xem tất cả giá trị duy nhất
2. Tạo bảng mapping: giá trị cũ → True/False
   (ví dụ: "Có", "có", "CO", "Yes", "1", "True", "x" → True)
   (ví dụ: "Không", "không", "No", "0", "False" → False)
3. Áp dụng mapping, các giá trị không rõ → NaN
4. In kết quả và số lượng True/False/NaN
5. Làm tương tự cho cột "tiep_can_internet" trong sheet HOAT_DONG_XH
```

---

### Bài tập 2.2 — Chuẩn hóa trình độ học vấn

**Prompt gợi ý:**

```
Chuẩn hóa cột "trinh_do_hv" trong sheet THANH_VIEN theo thang sau:
- Cấp 1 (Tiểu học): gồm "Tiểu học", "Cap 1", "TH", "Primary"...
- Cấp 2 (THCS): gồm "THCS", "Cap 2", "Trung cơ sở"...
- Cấp 3 (THPT): gồm "THPT", "Cap 3", "Trung pho thong"...
- Trung cấp / Nghề: gồm "Trung cấp", "TC", "Nghề", "Vocational"...
- Cao đẳng: gồm "Cao đẳng", "CĐ", "CD", "College"...
- Đại học: gồm "Đại học", "ĐH", "DH", "University", "Cử nhân"...
- Sau đại học: gồm "Thạc sĩ", "Tiến sĩ", "Master", "PhD"...

Hãy:
1. Tạo hàm chuẩn hóa
2. Áp dụng cho toàn bộ cột
3. Kiểm tra: còn giá trị nào chưa được phân loại không?
4. Vẽ biểu đồ cột phân phối trình độ học vấn sau chuẩn hóa
```

---

### Bài tập 2.3 — Phát hiện và sửa lỗi tuổi/năm sinh

**Prompt gợi ý:**

```
Trong sheet THANH_VIEN:
1. Năm khảo sát là 2024. Tính tuổi kỳ vọng = 2024 - nam_sinh
2. So sánh tuổi kỳ vọng với cột "tuoi" — chênh lệch bao nhiêu?
3. Phát hiện các dòng có chênh lệch > 2 tuổi (lỗi nhập liệu)
4. In ra các dòng sai, hiển thị: ma_ho, nam_sinh, tuoi_nhap, tuoi_dung
5. Tạo cột "tuoi_chinh_xac" = 2024 - nam_sinh và dùng cột này thay thế
```

---

### Bài tập 2.4 — Chuẩn hóa đơn vị thu nhập

**Prompt gợi ý:**

```
Trong sheet KINH_TE_HO, cột "thu_nhap_thang" có đơn vị lộn xộn
(một số hộ nhập bằng đồng, một số bằng nghìn đồng, một số bằng triệu đồng).

Phân tích:
1. Vẽ histogram phân phối thu_nhap_thang → phát hiện bất thường
2. Nhận xét: mức thu nhập bình thường ở Việt Nam 2024 là bao nhiêu triệu/tháng?
3. Phân loại từng dòng theo đơn vị:
   - Nếu thu_nhap > 1,000,000 → nhập bằng đồng → chia 1,000,000
   - Nếu thu_nhap > 1,000 → nhập bằng nghìn đồng → chia 1,000
   - Nếu thu_nhap trong khoảng 1–50 → nhập bằng triệu đồng → giữ nguyên
   - Nếu thu_nhap âm hoặc = 0 → đánh dấu là NaN (cần xác minh)
4. Tạo cột "thu_nhap_trieu" đã chuẩn hóa
5. In thống kê: min, max, median của thu nhập (triệu đồng)
```

---

### Bài tập 2.5 — Xử lý cột Likert lẫn text

**Prompt gợi ý:**

```
Trong sheet HOAT_DONG_XH, cột "muc_do_hl_cuoc_song":
1. Liệt kê tất cả giá trị duy nhất
2. Phân loại:
   - Giá trị số (1–5): giữ nguyên
   - Text mô tả: map sang số tương ứng
     * "Rất không hài lòng" → 1
     * "Không hài lòng" → 2
     * "Bình thường" → 3
     * "Hài lòng"/"Khá hài lòng" → 4
     * "Rất hài lòng" → 5
   - Ngoài khoảng 1–5 → NaN
3. Áp dụng chuẩn hóa, đảm bảo cột cuối cùng là kiểu số
4. Làm tương tự cho "muc_do_an_toan" và "muc_do_hanh_phuc"
```

---

## 📊 BUỔI 3 — PHÂN TÍCH DỮ LIỆU XÃ HỘI HỌC

### Mục tiêu
- Phân tích đặc điểm nhân khẩu học
- Khám phá bất bình đẳng thu nhập
- Tìm hiểu mối liên hệ giữa các chỉ số chất lượng cuộc sống

---

### Bài tập 3.1 — Hồ sơ nhân khẩu học

**Prompt gợi ý:**

```
Kết hợp sheet HO_GIA_DINH và THANH_VIEN (nối theo ma_ho):
1. Phân bố giới tính của chủ hộ (theo khu vực: thành thị/nông thôn)
2. Phân bố trình độ học vấn (đã chuẩn hóa) theo độ tuổi
   → Vẽ stacked bar chart theo nhóm tuổi: <25, 25-40, 40-60, >60
3. Tỷ lệ lao động có việc làm theo tỉnh/khu vực
4. Số thành viên trung bình mỗi hộ theo tỉnh thành
```

---

### Bài tập 3.2 — Phân tích bất bình đẳng thu nhập

**Prompt gợi ý:**

```
Từ sheet KINH_TE_HO (đã chuẩn hóa thu nhập):
1. Tính thu nhập trung bình và trung vị theo:
   - Khu vực (thành thị/nông thôn)
   - Tỉnh/thành phố
   - Trình độ học vấn của chủ hộ
2. Tính hệ số Gini hoặc chênh lệch Q5/Q1 để đo bất bình đẳng
3. Vẽ boxplot thu nhập theo khu vực (thành thị vs nông thôn)
4. Vẽ biểu đồ cột thu nhập trung bình theo 15 tỉnh (sắp xếp từ cao đến thấp)
```

---

### Bài tập 3.3 — Chỉ số chất lượng cuộc sống

**Prompt gợi ý:**

```
Kết hợp sheet KINH_TE_HO và HOAT_DONG_XH:
1. Tính điểm chất lượng cuộc sống tổng hợp:
   muc_do_hl_cuoc_song + muc_do_an_toan + muc_do_hanh_phuc (chia 3)
2. Vẽ heatmap tương quan giữa:
   - Thu nhập hộ
   - Số thành viên
   - Tiếp cận internet
   - 3 chỉ số hài lòng (cuộc sống, an toàn, hạnh phúc)
3. Nhận xét: yếu tố nào liên quan mạnh nhất đến hạnh phúc?
```

---

### Bài tập 3.4 — Phân tích chủ đề với AI

**Prompt gợi ý:**

```
Đây là bài tập nâng cao — dùng khả năng AI của Claude Code.

Đọc cột "nghe_nghiep" trong sheet THANH_VIEN.
Phân loại tất cả nghề nghiệp vào một trong các nhóm sau:
- NONG_LAM_NGU: Nông dân, ngư dân, lâm nghiệp
- CONG_NHAN: Công nhân nhà máy, khu công nghiệp
- DICH_VU: Buôn bán, bán hàng, dịch vụ, nhà hàng
- VAN_PHONG: Nhân viên văn phòng, kế toán, hành chính
- CHUYEN_MON: Bác sĩ, giáo viên, kỹ sư, luật sư...
- TU_KINH_DOANH: Chủ doanh nghiệp nhỏ, kinh doanh tự do
- THAT_NGHIEP_HOC: Thất nghiệp, sinh viên, học sinh
- KHAC: Không phân loại được

Xuất kết quả thành 2 cột: ma_thanh_vien và nhom_nghe_nghiep.
Đếm và vẽ biểu đồ phân phối nghề nghiệp theo khu vực thành thị/nông thôn.
```

---

## 📝 BUỔI 4 — MIXED METHODS VÀ BÁO CÁO

### Mục tiêu
- Kết hợp tất cả dữ liệu thành dataset hoàn chỉnh
- So sánh thành thị và nông thôn
- Tạo báo cáo chính sách

---

### Bài tập 4.1 — Tạo dataset tổng hợp cấp hộ

**Prompt gợi ý:**

```
Tạo một bảng dữ liệu tổng hợp cấp hộ gia đình bằng cách kết hợp:
1. Từ HO_GIA_DINH: ma_ho, tinh_thanh, khu_vuc, so_thanh_vien
2. Từ THANH_VIEN (tổng hợp lên cấp hộ):
   - Tuổi trung bình thành viên
   - Số thành viên đi học
   - Số thành viên đang đi làm
   - Trình độ học vấn cao nhất trong hộ
3. Từ KINH_TE_HO: thu_nhap_trieu, chi_tieu_thang, co_vay_ngan_hang
4. Từ HOAT_DONG_XH: muc_do_hl_cuoc_song, muc_do_hanh_phuc, tiep_can_internet

Lưu bảng tổng hợp vào "dataset_tong_hop_ho.xlsx"
```

---

### Bài tập 4.2 — So sánh thành thị và nông thôn

**Prompt gợi ý:**

```
Từ dataset tổng hợp cấp hộ:
1. So sánh thành thị vs nông thôn trên các chỉ tiêu:
   - Thu nhập trung bình hộ
   - Tỷ lệ tiếp cận internet
   - Điểm hài lòng cuộc sống
   - Trình độ học vấn cao nhất trong hộ
2. Kiểm định t-test để xem sự khác biệt có ý nghĩa thống kê không (α = 0.05)
3. Vẽ biểu đồ so sánh song song (grouped bar chart) với giá trị và p-value
4. Kết luận: bất bình đẳng thành thị – nông thôn tồn tại ở những khía cạnh nào?
```

---

### Bài tập 4.3 — Báo cáo chính sách

**Prompt gợi ý:**

```
Dựa trên toàn bộ phân tích đã thực hiện, hãy viết báo cáo chính sách
lưu vào file "bao_cao_chat_luong_cuoc_song.txt":

1. TÓM TẮT ĐIỀU HÀNH (Executive Summary):
   - 3 phát hiện quan trọng nhất
   - Đối tượng chính sách cần ưu tiên

2. ĐẶC ĐIỂM MẪU NGHIÊN CỨU:
   - Cơ cấu hộ gia đình, nhân khẩu học
   - Phân bố địa lý (15 tỉnh)

3. KẾT QUẢ CHÍNH:
   - Thu nhập và bất bình đẳng
   - Trình độ học vấn theo thế hệ
   - Chất lượng cuộc sống: các yếu tố quyết định

4. KHUYẾN NGHỊ CHÍNH SÁCH (3 khuyến nghị):
   - Ưu tiên 1: ...
   - Ưu tiên 2: ...
   - Ưu tiên 3: ...

Viết bằng tiếng Việt, phong cách báo cáo học thuật.
```

---

## 💡 TIPS LÀM VIỆC VỚI DỮ LIỆU XÃ HỘI HỌC

| Tình huống | Cách xử lý |
|-----------|------------|
| Dữ liệu hai cấp (hộ + thành viên) | Dùng `groupby('ma_ho').agg()` để tổng hợp lên cấp hộ |
| Boolean nhiều dạng | Tạo dictionary mapping, dùng `df['col'].map(dict)` |
| Chuẩn hóa text phức tạp | Dùng `.str.lower().str.strip()` trước, rồi mới map |
| Likert lẫn text | `pd.to_numeric(df['col'], errors='coerce')` cho số, map riêng text |
| Thiếu giá trị trong dữ liệu xã hội | Cân nhắc kỹ: xóa dòng vs điền giá trị trung bình |
| So sánh nhóm | T-test (2 nhóm), ANOVA (>2 nhóm), Chi-square (biến phân loại) |

---

## 📋 CHECKLIST HỌC VIÊN

### Buổi 1 — Khám phá
- [ ] Đọc được tất cả 4 sheet từ file Excel
- [ ] Hiểu cấu trúc dữ liệu 2 cấp (hộ + thành viên)
- [ ] Phát hiện được lỗi liên kết giữa 2 sheet
- [ ] Nhận ra ít nhất 5 loại vấn đề dữ liệu

### Buổi 2 — Làm sạch
- [ ] Chuẩn hóa cột Boolean về True/False
- [ ] Chuẩn hóa trình độ học vấn về 7 cấp
- [ ] Sửa lỗi tuổi/năm sinh không khớp
- [ ] Chuẩn hóa đơn vị thu nhập về triệu VND

### Buổi 3 — Phân tích
- [ ] Vẽ biểu đồ nhân khẩu học
- [ ] Phân tích bất bình đẳng thu nhập
- [ ] Tính tương quan giữa các chỉ số cuộc sống
- [ ] Phân loại nghề nghiệp bằng AI

### Buổi 4 — Tổng hợp
- [ ] Tạo dataset tổng hợp cấp hộ từ 4 sheet
- [ ] Kiểm định thống kê thành thị vs nông thôn
- [ ] Viết báo cáo chính sách hoàn chỉnh

---

## 📚 KIẾN THỨC XÃ HỘI HỌC HỮU ÍCH

| Khái niệm | Giải thích | Liên quan |
|-----------|------------|-----------|
| **Dữ liệu nhiều cấp** | Dữ liệu có cấu trúc lồng nhau (hộ → thành viên) | Tất cả bài tập |
| **Biến Boolean** | Biến chỉ có 2 giá trị (Có/Không) | Bài 2.1 |
| **Thang đo Likert** | Thang đo 1–5 đo lường thái độ/cảm nhận | Bài 2.5, 3.3 |
| **T-test** | Kiểm định sự khác biệt trung bình 2 nhóm | Bài 4.2 |
| **Bất bình đẳng** | Chênh lệch thu nhập/điều kiện sống giữa các nhóm | Bài 3.2 |
| **Mixed methods** | Kết hợp định lượng (con số) và định tính (phân loại) | Bài 3.4, 4.3 |
| **Tổng hợp dữ liệu** | Gộp dữ liệu cá nhân → cấp hộ bằng aggregation | Bài 4.1 |

---

*Tài liệu được chuẩn bị cho chương trình đào tạo Nghiên cứu Khoa học — CESGLOBAL*
*Phiên bản: 1.0 | Tháng 5/2026*
