# 📊 HƯỚNG DẪN THỰC HÀNH — PHÂN TÍCH KINH TẾ VĨ MÔ VIỆT NAM
## Công cụ: Claude Code + VS Code
### Chủ đề: Xử lý và phân tích dữ liệu kinh tế vĩ mô 2015–2024

---

## 🗂️ CẤU TRÚC DỮ LIỆU

```
dataset_kinhtevimo/
├── Kinh_Te_Vi_Mo_VietNam_2015_2024.xlsx   ← File dữ liệu chính (4 sheets)
└── bai_tap_kinh_te_vimo.md                 ← File này
```

### Mô tả các sheet trong file Excel

| Sheet | Nội dung | Số dòng | Đơn vị thời gian |
|-------|---------|---------|-----------------|
| `CHI_TIEU_KINH_TE` | GDP, lạm phát, thất nghiệp, FDI, xuất nhập khẩu | ~12 | Năm (2015–2024) |
| `THUONG_MAI_QUY` | Xuất khẩu, nhập khẩu, cán cân thương mại theo quý | ~43 | Quý |
| `TC_TY_GIA` | Tỷ giá USD/VND, lãi suất, dự trữ ngoại hối | ~60 | Tháng (2020–2024) |
| `SO_LIEU_TINH` | GDP, dân số, lao động, FDI theo 63 tỉnh thành | ~65 | Năm (cắt ngang) |

### Mô tả các biến trong `CHI_TIEU_KINH_TE`

| Tên cột | Ý nghĩa | Đơn vị (cần kiểm tra!) |
|---------|---------|----------------------|
| `nam` | Năm | 2015–2024 |
| `gdp_trillion_vnd` | Tổng sản phẩm quốc nội | Nghìn tỷ VND |
| `tang_truong_gdp` | Tốc độ tăng trưởng GDP | % (nhưng có thể bị lẫn dạng thập phân) |
| `lam_phat_cpi` | Chỉ số giá tiêu dùng | % YoY |
| `that_nghiep` | Tỷ lệ thất nghiệp | % |
| `xuat_khau_usd` | Kim ngạch xuất khẩu | Tỷ USD (nhưng có hàng tính bằng triệu USD) |
| `nhap_khau_usd` | Kim ngạch nhập khẩu | Tỷ USD |
| `fdi_dang_ky_trieu_usd` | FDI đăng ký | Triệu USD |
| `lai_suat_co_ban` | Lãi suất cơ bản NHNN | % |

---

## 🚨 CÁC VẤN ĐỀ DỮ LIỆU CẦN LÀM SẠCH

Dữ liệu trong file này mô phỏng dữ liệu thực tế từ nhiều nguồn khác nhau, nên có các lỗi phổ biến sau:

| # | Loại lỗi | Sheet bị ảnh hưởng | Ví dụ cụ thể |
|---|---------|-------------------|--------------|
| 1 | **Lẫn đơn vị đo** | CHI_TIEU_KINH_TE, THUONG_MAI_QUY | Xuất khẩu một số năm ghi bằng triệu USD thay vì tỷ USD (chênh lệch 1000 lần) |
| 2 | **Tỷ lệ % vs thập phân** | CHI_TIEU_KINH_TE | `tang_truong_gdp`: hàng ghi `7.08` (%), hàng ghi `0.0708` (thập phân) |
| 3 | **Giá trị thiếu dạng text** | Tất cả | `"N/A"`, `"TBD"`, `"Chưa có số liệu"`, `"-"`, `"?"` thay vì ô trống |
| 4 | **Dòng trùng lặp** | CHI_TIEU_KINH_TE | Năm 2020 xuất hiện 2 lần với số liệu hơi khác nhau |
| 5 | **Định dạng quý không thống nhất** | THUONG_MAI_QUY | `"Q1/2023"`, `"2023-Q1"`, `"Quý 1 2023"`, `"1/2023"` |
| 6 | **Định dạng tháng không thống nhất** | TC_TY_GIA | `"01/2020"`, `"Jan-20"`, `"2020-01"`, `"Tháng 1/2020"` |
| 7 | **Tên tỉnh không chuẩn** | SO_LIEU_TINH | `"Tp. HCM"`, `"TP HCM"`, `"TP.HCM"`, `"Hồ Chí Minh"`, `"TPHCM"` |
| 8 | **Outlier cực đoan** | SO_LIEU_TINH | Một tỉnh có FDI = 999,999 (lỗi nhập liệu) |
| 9 | **Kiểu dữ liệu sai** | Tất cả | Cột số bị lưu dạng text (có dấu chấm phẩy, dấu phẩy ngàn) |
| 10 | **Tên cột có khoảng trắng** | THUONG_MAI_QUY | `" xuat_khau_usd "` (thừa space đầu/cuối) |
| 11 | **Đơn vị GDP lẫn lộn** | SO_LIEU_TINH | Một số tỉnh ghi GDP bằng tỷ VND, số khác bằng nghìn tỷ VND |
| 12 | **Giá trị âm vô lý** | TC_TY_GIA | Tỷ giá hoặc lãi suất âm tại một vài dòng |

---

## 🚀 CÁCH MỞ DỰ ÁN

1. Mở VS Code → File → Open Folder → chọn thư mục `dataset_kinhtevimo`
2. Mở Claude Code panel ở sidebar
3. Gõ prompt bằng tiếng Việt → Claude Code viết Python → bấm Run
4. Xem kết quả và thảo luận ý nghĩa kinh tế

> 💡 **Thư viện cần có:** pandas, openpyxl, matplotlib, seaborn
> Nếu chưa cài: `pip install pandas openpyxl matplotlib seaborn`

---

## 📋 BUỔI 1 — KHÁM PHÁ VÀ KIỂM TRA CHẤT LƯỢNG DỮ LIỆU

### Mục tiêu
- Đọc file Excel nhiều sheet
- Phát hiện các vấn đề chất lượng dữ liệu
- Hiểu cấu trúc dữ liệu kinh tế vĩ mô

---

### Bài tập 1.1 — Đọc tất cả các sheet

**Prompt gợi ý:**

```
Đọc file "Kinh_Te_Vi_Mo_VietNam_2015_2024.xlsx" và:
1. Liệt kê tên tất cả các sheet trong file
2. Với mỗi sheet: in ra số dòng, số cột, và tên các cột
3. Hiển thị 3 dòng đầu của sheet CHI_TIEU_KINH_TE
4. Kiểm tra kiểu dữ liệu (dtype) của từng cột trong CHI_TIEU_KINH_TE
```

---

### Bài tập 1.2 — Phát hiện missing values

**Prompt gợi ý:**

```
Từ file "Kinh_Te_Vi_Mo_VietNam_2015_2024.xlsx", sheet CHI_TIEU_KINH_TE:
1. Đếm số giá trị thiếu (NaN) trong từng cột
2. Tìm tất cả các ô có giá trị text như "N/A", "TBD", "Chưa có số liệu", "-", "?"
   và đếm chúng theo từng cột
3. In ra các dòng chứa những giá trị đặc biệt này
```

---

### Bài tập 1.3 — Phát hiện dòng trùng lặp

**Prompt gợi ý:**

```
Trong sheet CHI_TIEU_KINH_TE:
1. Kiểm tra xem có dòng nào bị trùng lặp hoàn toàn không?
2. Kiểm tra cột "nam" — có năm nào xuất hiện nhiều hơn 1 lần không?
3. Nếu có, in ra các dòng trùng để so sánh sự khác nhau giữa chúng
4. Nhận xét: nên giữ dòng nào và bỏ dòng nào?
```

---

### Bài tập 1.4 — Phát hiện lỗi định dạng ngày tháng

**Prompt gợi ý:**

```
Đọc sheet THUONG_MAI_QUY và TC_TY_GIA:
1. Tìm cột chứa thông tin thời gian (quý/tháng)
2. Liệt kê tất cả các định dạng khác nhau đang được dùng
   (ví dụ: "Q1/2023", "2023-Q1", "Quý 1 2023"...)
3. Đếm số dòng cho mỗi định dạng
4. Kết luận: cần chuẩn hóa về định dạng nào?
```

---

## 📈 BUỔI 2 — LÀM SẠCH DỮ LIỆU

### Mục tiêu
- Xử lý missing values đúng cách
- Chuẩn hóa đơn vị đo lường
- Phát hiện và xử lý outlier

---

### Bài tập 2.1 — Thay thế giá trị text bằng NaN

**Prompt gợi ý:**

```
Đọc sheet CHI_TIEU_KINH_TE từ file Excel. Làm sạch như sau:
1. Thay thế tất cả các giá trị "N/A", "TBD", "Chưa có số liệu", "-", "?"
   bằng NaN (giá trị trống thực sự của Python)
2. Chuyển đổi tất cả cột số sang kiểu float (tránh lỗi dấu phẩy ngàn)
3. In ra bảng dữ liệu sau khi làm sạch
4. Lưu kết quả vào file "chi_tieu_da_lam_sach.csv"
```

---

### Bài tập 2.2 — Chuẩn hóa đơn vị tỷ lệ %

**Prompt gợi ý:**

```
Trong sheet CHI_TIEU_KINH_TE, cột tang_truong_gdp và lam_phat_cpi
bị lẫn lộn giữa dạng % (ví dụ: 7.08) và dạng thập phân (0.0708).
Hãy:
1. Phát hiện các hàng bị nhập sai (giá trị < 1 cho tăng trưởng GDP)
2. Nhân các giá trị đó với 100 để chuẩn hóa về dạng %
3. Kiểm tra lại: tất cả giá trị tăng trưởng GDP có hợp lý không (từ 2% đến 10%)?
4. In bảng so sánh trước/sau chuẩn hóa
```

---

### Bài tập 2.3 — Phát hiện và xử lý outlier

**Prompt gợi ý:**

```
Trong sheet SO_LIEU_TINH:
1. Tính thống kê mô tả cho cột FDI (mean, std, min, max, quartiles)
2. Phát hiện outlier bằng phương pháp IQR (giá trị > Q3 + 3×IQR)
3. In ra tên tỉnh/thành có FDI bất thường
4. Xử lý: thay thế outlier bằng NaN (đánh dấu là số liệu cần xác minh)
5. Vẽ boxplot cho cột FDI trước và sau xử lý
```

---

### Bài tập 2.4 — Chuẩn hóa tên tỉnh thành

**Prompt gợi ý:**

```
Trong sheet SO_LIEU_TINH, cột ten_tinh có nhiều cách viết khác nhau
cho cùng một tỉnh (ví dụ: "Tp. HCM", "TP HCM", "TPHCM"...).
Hãy:
1. Liệt kê tất cả các tên tỉnh duy nhất
2. Nhóm các tên giống nhau lại (cùng tỉnh nhưng viết khác)
3. Tạo bảng mapping: tên cũ → tên chuẩn (theo Bộ Nội vụ)
4. Áp dụng chuẩn hóa và kiểm tra kết quả
5. Có bao nhiêu tỉnh thành sau khi đã gộp lại?
```

---

### Bài tập 2.5 — Chuẩn hóa cột thời gian

**Prompt gợi ý:**

```
Trong sheet THUONG_MAI_QUY, cột thời gian (quý) có nhiều định dạng khác nhau.
Hãy chuẩn hóa về định dạng thống nhất "YYYY-QN" (ví dụ: "2023-Q1"):
1. Viết hàm Python nhận vào chuỗi quý bất kỳ và trả về định dạng chuẩn
2. Áp dụng hàm cho toàn bộ cột
3. Kiểm tra: sau khi chuẩn hóa có còn định dạng nào sai không?
4. Sắp xếp dữ liệu theo thứ tự thời gian tăng dần
```

---

## 📊 BUỔI 3 — PHÂN TÍCH VÀ TRỰC QUAN HÓA

### Mục tiêu
- Vẽ biểu đồ xu hướng kinh tế theo thời gian
- Tính toán các chỉ số phân tích
- So sánh các tỉnh thành

---

### Bài tập 3.1 — Biểu đồ tăng trưởng GDP theo năm

**Prompt gợi ý:**

```
Từ sheet CHI_TIEU_KINH_TE (đã làm sạch):
1. Vẽ biểu đồ đường (line chart) tốc độ tăng trưởng GDP từ 2015–2024
2. Đánh dấu năm 2020 (năm COVID) bằng đường dọc màu đỏ
3. Thêm annotation "COVID-19" tại điểm thấp nhất
4. Tiêu đề và nhãn trục bằng tiếng Việt
5. Lưu biểu đồ thành file "tang_truong_gdp.png"
```

---

### Bài tập 3.2 — Biểu đồ cán cân thương mại theo quý

**Prompt gợi ý:**

```
Từ sheet THUONG_MAI_QUY (đã chuẩn hóa định dạng quý):
1. Tính cán cân thương mại = Xuất khẩu - Nhập khẩu cho từng quý
2. Vẽ biểu đồ cột (bar chart) thể hiện cán cân thương mại:
   - Cột màu xanh = thặng dư (xuất > nhập)
   - Cột màu đỏ = thâm hụt (nhập > xuất)
3. Thêm đường trung bình động 4 quý (moving average)
4. Tiêu đề: "Cán cân Thương mại Việt Nam theo Quý"
```

---

### Bài tập 3.3 — Bản đồ nhiệt so sánh tỉnh thành

**Prompt gợi ý:**

```
Từ sheet SO_LIEU_TINH (đã làm sạch):
1. Chọn top 15 tỉnh/thành có GDP cao nhất
2. Tạo bảng so sánh 4 chỉ tiêu: GDP, dân số, FDI, tỷ lệ thất nghiệp
3. Chuẩn hóa từng chỉ tiêu về thang 0–1 (min-max normalization)
4. Vẽ heatmap với tên tỉnh trên trục dọc, chỉ tiêu trên trục ngang
5. Nhận xét: tỉnh nào phát triển toàn diện nhất?
```

---

### Bài tập 3.4 — Phân tích tương quan lạm phát – lãi suất

**Prompt gợi ý:**

```
Kết hợp sheet CHI_TIEU_KINH_TE và TC_TY_GIA:
1. Tổng hợp lãi suất và lạm phát theo năm (tính trung bình các tháng)
2. Tính hệ số tương quan Pearson giữa lạm phát và lãi suất cơ bản
3. Vẽ scatter plot với đường hồi quy tuyến tính
4. Nhận xét: mối quan hệ giữa lạm phát và lãi suất ở Việt Nam?
```

---

## 📝 BUỔI 4 — BÁO CÁO TỔNG HỢP

### Bài tập 4.1 — Tạo dataset đã làm sạch hoàn chỉnh

**Prompt gợi ý:**

```
Tổng hợp tất cả các bước làm sạch đã thực hiện:
1. Đọc file Excel gốc
2. Làm sạch từng sheet theo thứ tự:
   - Xóa dòng trùng lặp (năm 2020 bị lặp)
   - Thay "N/A", "TBD"... bằng NaN
   - Chuẩn hóa % vs thập phân
   - Chuẩn hóa định dạng quý/tháng
   - Chuẩn hóa tên tỉnh thành
   - Xử lý outlier (thay bằng NaN)
3. Lưu tất cả 4 sheet đã sạch vào file mới:
   "Kinh_Te_Vi_Mo_DaLamSach.xlsx"
4. In báo cáo: "Đã xử lý X dòng, X giá trị thiếu, X outlier"
```

---

### Bài tập 4.2 — Viết báo cáo phân tích kinh tế

**Prompt gợi ý:**

```
Dựa trên dữ liệu kinh tế vĩ mô Việt Nam 2015–2024 đã làm sạch,
hãy tạo báo cáo phân tích lưu vào file "bao_cao_kinh_te_vimo.txt":

1. Tổng quan kinh tế Việt Nam 2015–2024:
   - Tốc độ tăng trưởng GDP trung bình
   - Năm có tăng trưởng cao nhất/thấp nhất và lý do
   - Lạm phát: xu hướng và mức kiểm soát

2. Tác động COVID-19 (2020–2021):
   - GDP sụt giảm bao nhiêu %?
   - Phục hồi như thế nào năm 2022?

3. Thương mại quốc tế:
   - Tổng xuất khẩu/nhập khẩu giai đoạn
   - Cán cân thương mại: thặng dư hay thâm hụt?

4. Top 5 tỉnh thành về thu hút FDI

Viết bằng tiếng Việt, phong cách báo cáo kinh tế chuyên nghiệp.
```

---

## 💡 TIPS KHI LÀM VIỆC VỚI DỮ LIỆU KINH TẾ

| Tình huống | Cách xử lý |
|-----------|------------|
| Cột số bị đọc nhầm thành text | `pd.to_numeric(df['col'], errors='coerce')` |
| Tìm outlier kinh tế | Dùng IQR hoặc ngưỡng kiến thức chuyên môn |
| Lỗi đơn vị đo khác nhau | Luôn in min/max để kiểm tra độ hợp lý |
| Muốn so sánh theo thời gian | Chuẩn hóa về cùng năm gốc (base year) |
| Dữ liệu tỉnh thành không khớp | Dùng bộ tên chuẩn từ Tổng cục Thống kê |

---

## 📋 CHECKLIST HỌC VIÊN

### Buổi 1 — Khám phá
- [ ] Đọc được tất cả 4 sheet từ file Excel
- [ ] Phát hiện được ít nhất 5 loại lỗi dữ liệu
- [ ] Liệt kê được các định dạng thời gian khác nhau

### Buổi 2 — Làm sạch
- [ ] Thay thế giá trị text (N/A...) bằng NaN
- [ ] Chuẩn hóa đơn vị % thành công
- [ ] Phát hiện và xử lý outlier FDI
- [ ] Chuẩn hóa tên tỉnh thành

### Buổi 3 — Phân tích
- [ ] Vẽ được biểu đồ xu hướng GDP
- [ ] Tính được cán cân thương mại
- [ ] Phân tích tương quan lạm phát–lãi suất

### Buổi 4 — Báo cáo
- [ ] Tạo được file Excel đã làm sạch hoàn chỉnh
- [ ] Viết được báo cáo phân tích kinh tế

---

## 📚 KIẾN THỨC KINH TẾ HỮU ÍCH

| Thuật ngữ | Giải thích |
|-----------|------------|
| **GDP** | Tổng sản phẩm quốc nội — đo lường tổng giá trị hàng hóa/dịch vụ |
| **CPI** | Chỉ số giá tiêu dùng — đo lạm phát qua giỏ hàng hóa tiêu dùng |
| **FDI** | Đầu tư trực tiếp nước ngoài |
| **Cán cân thương mại** | Xuất khẩu trừ nhập khẩu (+ = thặng dư, - = thâm hụt) |
| **Lãi suất cơ bản** | Mức lãi suất NHNN quy định — ảnh hưởng toàn bộ hệ thống tín dụng |
| **Tỷ giá USD/VND** | Số VND đổi được 1 USD |

---

*Tài liệu được chuẩn bị cho chương trình đào tạo Nghiên cứu Khoa học — CESGLOBAL*
*Phiên bản: 1.0 | Tháng 5/2026*
