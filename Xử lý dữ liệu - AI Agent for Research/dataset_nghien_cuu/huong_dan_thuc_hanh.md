# 📚 HƯỚNG DẪN THỰC HÀNH — XỬ LÝ DỮ LIỆU NGHIÊN CỨU KHOA HỌC
## Công cụ: Claude Code + VS Code
### Chủ đề: Phân tích sự hài lòng nhân viên tại doanh nghiệp Việt Nam

---

## 🗂️ CẤU TRÚC DỮ LIỆU

```
dataset_nghien_cuu/
├── survey_quantitative.csv   ← Dữ liệu ĐỊNH LƯỢNG (150 nhân viên)
├── survey_qualitative.csv    ← Dữ liệu ĐỊNH TÍNH (câu hỏi mở)
├── interview_transcripts.txt ← Transcript PHỎNG VẤN SÂU (5 người)
└── huong_dan_thuc_hanh.md    ← File này
```

### Mô tả các biến trong `survey_quantitative.csv`

| Tên cột | Ý nghĩa | Kiểu dữ liệu |
|---------|---------|--------------|
| `ma_so` | Mã nhân viên (NV001–NV150) | Text |
| `gioi_tinh` | Nam / Nữ | Categorical |
| `tuoi` | Tuổi (22–55) | Số nguyên |
| `phong_ban` | Kinh doanh / Marketing / Kế toán / Nhân sự / Sản xuất / IT | Categorical |
| `vi_tri` | Nhân viên / Chuyên viên / Trưởng nhóm / Quản lý | Categorical |
| `tham_nien_nam` | Số năm làm việc | Số thực |
| `hl_luong` | Hài lòng với lương (1–5) | Likert |
| `hl_moi_truong` | Hài lòng với môi trường làm việc (1–5) | Likert |
| `hl_lanh_dao` | Hài lòng với lãnh đạo (1–5) | Likert |
| `hl_thang_tien` | Hài lòng với cơ hội thăng tiến (1–5) | Likert |
| `hl_dong_nghiep` | Hài lòng với đồng nghiệp (1–5) | Likert |
| `hl_cong_viec` | Hài lòng với tính chất công việc (1–5) | Likert |
| `hl_phuc_loi` | Hài lòng với phúc lợi (1–5) | Likert |
| `hl_can_bang` | Hài lòng với cân bằng công việc–cuộc sống (1–5) | Likert |
| `hl_chung` | Hài lòng chung (1–5) | Likert |
| `y_dinh_o_lai` | Ý định ở lại công ty (1–5) | Likert |

---

## 🚀 CÁCH MỞ DỰ ÁN TRONG VS CODE + CLAUDE CODE

1. Mở VS Code → File → Open Folder → chọn thư mục `dataset_nghien_cuu`
2. Cài Claude Code extension (nếu chưa có): Extensions → tìm "Claude Code"
3. Mở Claude Code panel ở sidebar
4. Gõ prompt bằng tiếng Việt → Claude Code sẽ viết code Python → bấm Run

> 💡 **Mẹo:** Không cần biết Python! Chỉ cần mô tả bằng tiếng Việt điều bạn muốn làm.

---

## 📊 BUỔI 1 — LÀM QUEN VỚI DỮ LIỆU

### Mục tiêu
- Đọc và khám phá cấu trúc dữ liệu
- Hiểu các loại biến trong nghiên cứu định lượng
- Thực hành prompt cơ bản với Claude Code

### Bài tập 1.1 — Đọc và xem dữ liệu

**Prompt gợi ý (copy và paste vào Claude Code):**

```
Hãy đọc file survey_quantitative.csv và:
1. Cho tôi biết có bao nhiêu dòng và bao nhiêu cột
2. Hiển thị 5 dòng đầu tiên
3. Cho tôi biết kiểu dữ liệu của từng cột
4. Kiểm tra xem có giá trị bị thiếu (missing values) không
```

### Bài tập 1.2 — Phân phối mẫu

**Prompt gợi ý:**

```
Từ file survey_quantitative.csv, hãy:
1. Đếm số nhân viên theo từng phòng ban và vẽ biểu đồ cột (bar chart)
2. Đếm số nhân viên theo giới tính và vẽ biểu đồ tròn (pie chart)
3. Vẽ biểu đồ phân phối tuổi (histogram) với tiêu đề tiếng Việt
Lưu các biểu đồ thành file PNG.
```

---

## 📈 BUỔI 2 — PHÂN TÍCH ĐỊNH LƯỢNG

### Mục tiêu
- Tính thống kê mô tả
- Khám phá tương quan giữa các biến
- So sánh nhóm và kiểm định giả thuyết

### Bài tập 2.1 — Thống kê mô tả

**Prompt gợi ý:**

```
Từ file survey_quantitative.csv, hãy tính thống kê mô tả
(mean, median, std, min, max) cho tất cả các biến Likert
từ hl_luong đến y_dinh_o_lai.
Xuất kết quả thành bảng đẹp và lưu vào file thong_ke_mo_ta.csv.
```

### Bài tập 2.2 — So sánh giữa các phòng ban

**Prompt gợi ý:**

```
Vẽ biểu đồ cột so sánh điểm hài lòng chung (hl_chung) trung bình
của 6 phòng ban. Mỗi cột có màu khác nhau, có giá trị hiển thị
trên đầu cột, tiêu đề bằng tiếng Việt. Sắp xếp từ cao đến thấp.
```

### Bài tập 2.3 — Heatmap tương quan

**Prompt gợi ý:**

```
Vẽ heatmap ma trận tương quan (correlation matrix) cho tất cả
các biến Likert. Dùng màu đỏ-xanh, hiển thị giá trị tương quan
trong từng ô. Biến nào tương quan mạnh nhất với y_dinh_o_lai?
```

### Bài tập 2.4 — Kiểm định T-test

**Prompt gợi ý:**

```
Kiểm định t-test để so sánh điểm hài lòng chung (hl_chung)
giữa nhân viên Nam và Nữ. In ra:
- Điểm trung bình của từng nhóm
- Giá trị t-statistic và p-value
- Kết luận: có sự khác biệt có ý nghĩa thống kê không? (α = 0.05)
```

### Bài tập 2.5 — Hồi quy tuyến tính

**Prompt gợi ý:**

```
Xây dựng mô hình hồi quy tuyến tính để dự đoán y_dinh_o_lai
từ các biến hl_luong, hl_lanh_dao, hl_thang_tien, hl_chung.
In ra hệ số hồi quy, R-squared, và p-value của từng biến.
Biến nào ảnh hưởng mạnh nhất đến ý định ở lại?
```

---

## 💬 BUỔI 3 — PHÂN TÍCH ĐỊNH TÍNH

### Mục tiêu
- Làm sạch và xử lý văn bản tiếng Việt
- Phân tích tần suất từ khóa
- Thực hiện phân tích chủ đề (Thematic Analysis) với AI

### Bài tập 3.1 — Khám phá dữ liệu định tính

**Prompt gợi ý:**

```
Đọc file survey_qualitative.csv. Cho tôi biết:
1. Có bao nhiêu phản hồi cho mỗi câu hỏi?
2. Độ dài trung bình của mỗi câu trả lời (số từ)?
3. Hiển thị 5 ví dụ ngẫu nhiên từ cột q2_dieu_muon_thay_doi
```

### Bài tập 3.2 — Phân tích từ khóa

**Prompt gợi ý:**

```
Từ cột q2_dieu_muon_thay_doi trong survey_qualitative.csv,
hãy đếm tần suất các từ khóa quan trọng (bỏ các từ dừng như:
là, và, có, không, của, với, tôi, được, rất...).
Tạo bảng top 20 từ/cụm từ xuất hiện nhiều nhất.
Lưu kết quả vào file tu_khoa.csv.
```

### Bài tập 3.3 — Phân tích chủ đề tự động

**Prompt gợi ý (dùng khả năng AI của Claude Code):**

```
Đọc tất cả câu trả lời trong cột q2_dieu_muon_thay_doi
từ survey_qualitative.csv.

Hãy phân loại từng câu trả lời vào một trong các chủ đề sau:
- LUONG_THUONG: Liên quan đến lương, thưởng, thu nhập
- MOI_TRUONG: Liên quan đến cơ sở vật chất, không gian làm việc
- QUAN_LY: Liên quan đến phong cách quản lý, lãnh đạo
- PHAT_TRIEN: Liên quan đến đào tạo, thăng tiến, học hỏi
- CONG_NGHE: Liên quan đến thiết bị, công nghệ, phần mềm
- KHAC: Không thuộc các chủ đề trên

Xuất kết quả thành file voi 2 cột: 'ma_so' và 'chu_de'.
Sau đó đếm số lượng mỗi chủ đề và vẽ biểu đồ.
```

### Bài tập 3.4 — Phân tích transcript phỏng vấn

**Prompt gợi ý:**

```
Đọc file interview_transcripts.txt.
Hãy tóm tắt cho từng phỏng vấn viên:
1. Điểm hài lòng/không hài lòng chính
2. Ý định ở lại (cao/trung bình/thấp)
3. Một quote (trích dẫn) tiêu biểu nhất

Xuất kết quả thành bảng markdown đẹp.
```

---

## 🔀 BUỔI 4 — MIXED METHODS & BÁO CÁO

### Mục tiêu
- Kết hợp phân tích định lượng và định tính
- Tìm pattern giữa điểm số và nội dung phản hồi
- Tạo báo cáo tổng hợp

### Bài tập 4.1 — Kết hợp hai nguồn dữ liệu

**Prompt gợi ý:**

```
Kết hợp survey_quantitative.csv và survey_qualitative.csv
theo cột ma_so. Sau đó so sánh:
- Nhóm hài lòng thấp (hl_chung ≤ 2): họ thường nói gì trong q2?
- Nhóm hài lòng cao (hl_chung ≥ 4): họ thường nói gì trong q2?

Liệt kê 5 câu trả lời tiêu biểu của mỗi nhóm.
```

### Bài tập 4.2 — Tạo báo cáo tổng hợp

**Prompt gợi ý:**

```
Tạo một báo cáo phân tích hoàn chỉnh lưu vào file bao_cao.txt
gồm các phần:
1. Tổng quan mẫu nghiên cứu (số lượng, phân phối)
2. Kết quả định lượng: bảng thống kê mô tả, phòng ban hài lòng nhất/thấp nhất
3. Kết quả định tính: 3 chủ đề nổi bật từ phản hồi mở
4. Kết luận và kiến nghị: 3 điều công ty cần ưu tiên cải thiện

Viết bằng tiếng Việt, phong cách học thuật.
```

---

## 💡 TIPS KHI DÙNG CLAUDE CODE

| Tình huống | Cách xử lý |
|-----------|------------|
| Code bị lỗi | Paste lỗi vào chat: "Code này bị lỗi: [paste lỗi]. Hãy sửa giúp tôi" |
| Biểu đồ xấu | "Làm biểu đồ này đẹp hơn: font lớn hơn, màu chuyên nghiệp hơn" |
| Muốn giải thích | "Giải thích kết quả này có nghĩa là gì trong ngữ cảnh nghiên cứu?" |
| Muốn xuất file | "Lưu kết quả vào file Excel tên ket_qua.xlsx" |
| Code chạy chậm | "Code này chạy chậm, tối ưu hóa giúp tôi" |

---

## 📋 CHECKLIST HỌC VIÊN

### Buổi 1
- [ ] Mở được VS Code và kết nối Claude Code
- [ ] Đọc được file CSV thành công
- [ ] Vẽ được 2 biểu đồ cơ bản

### Buổi 2
- [ ] Tính thống kê mô tả đầy đủ
- [ ] Vẽ được heatmap tương quan
- [ ] Thực hiện được t-test và diễn giải kết quả

### Buổi 3
- [ ] Đọc và khám phá dữ liệu định tính
- [ ] Phân loại câu trả lời theo chủ đề
- [ ] Tóm tắt được transcript phỏng vấn

### Buổi 4
- [ ] Kết hợp được hai nguồn dữ liệu
- [ ] Tạo được báo cáo hoàn chỉnh
- [ ] Có thể trình bày kết quả và giải thích ý nghĩa

---

*Tài liệu được chuẩn bị cho chương trình đào tạo Nghiên cứu Khoa học — CESGLOBAL*
*Phiên bản: 1.0 | Tháng 5/2024*
