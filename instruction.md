# instruction.md — Dự Án Ebook: Làm Chủ AI Agent với Claude

> **Bản đồ dự án** — Đọc file này trước khi viết bất kỳ chương nào.

---

## 1. Tổng Quan Dự Án

| Mục | Nội dung |
|---|---|
| **Tên ebook** | Làm Chủ AI Agent với Claude: Hướng Dẫn Thực Hành Từ Công Việc Thực Tế |
| **Ngôn ngữ** | Tiếng Việt |
| **Đối tượng** | Người đi làm đã dùng ChatGPT, muốn nâng lên dùng Claude & AI Agent chuyên nghiệp |
| **Độ dài mục tiêu** | 60–75 trang A4 (font 12pt, line spacing 1.5) |
| **Format xuất bản** | PDF tĩnh (thiết kế sau bằng Canva / Word / LaTeX) |
| **Cập nhật lần cuối** | 2026-05-27 |

### Mục tiêu ebook

Sau khi đọc xong, độc giả có thể:
1. Hiểu AI Agent là gì và tại sao Claude khác biệt so với ChatGPT
2. Cài đặt và cấu hình Claude để làm việc hiệu quả
3. Xây dựng ít nhất 1 workflow tự động từ công việc thực tế của họ
4. Áp dụng ngay vào lĩnh vực của mình (xây dựng, PCCC, nghiên cứu, văn phòng)

### Triết lý viết

> "Thực hành trước, lý thuyết sau." — Độc giả thấy kết quả ngay từ Chương 1, rồi mới học tại sao nó hoạt động.

---

## 2. Cấu Trúc Chương

### Chương 0 — Lời Mở Đầu *(3–4 trang)*

**Mục tiêu:** Tạo kỳ vọng đúng, kéo độc giả vào câu chuyện.

**Nội dung:**
- Câu chuyện mở: 1 tình huống thực tế bạn dùng Claude tiết kiệm 3 giờ làm việc
- Claude khác ChatGPT như thế nào? (3 điểm cốt lõi)
- Bản đồ ebook: độc giả sẽ học được gì ở mỗi chương
- Cách đọc ebook hiệu quả nhất

**Nguồn tài liệu:**
- Notebook `Ces-Claude` → file `AI AGENT & SECOND BRAIN - CLAUDE AI.pdf`
- Notebook `Tổng Quan Về NotebookLM Dưới 13 Phút`

---

### Chương 1 — Quick Win: Thực Hành Ngay Hôm Nay *(10–12 trang)*

**Mục tiêu:** Độc giả hoàn thành 1 task thực tế với Claude trong 30 phút đầu tiên.

**Nội dung:**
- Case Study: Dùng Claude phân tích hồ sơ thiết kế PCCC (Goertek)
  - Bước 1: Upload tài liệu → đặt câu hỏi
  - Bước 2: Yêu cầu tóm tắt, trích xuất thông số kỹ thuật
  - Bước 3: Tạo checklist nghiệm thu tự động
- Kết quả: so sánh trước/sau (làm tay vs dùng Claude)
- Hộp **"Thử ngay"**: bài tập áp dụng với tài liệu của độc giả

**Nguồn tài liệu:**
- Notebook `01. CV PCCC FSP` → hồ sơ thực tế
- Notebook `Biên bản kiểm tra nghiệm thu PCCC Nhà máy Goertek Bắc Ninh`
- Notebook `Hồ Sơ Thiết Kế PCCC Nhà Xưởng B1-X1 Goertek`

**Prompt mẫu cho chương này:**
```
Viết Chương 1 với giọng văn thực hành, bước đầu là câu chuyện ngắn
3-4 đoạn về tình huống xử lý hồ sơ PCCC. Sau đó hướng dẫn từng bước
cụ thể. Kết thúc bằng hộp "Thử ngay" với 3 bài tập ngắn.
```

---

### Chương 2 — AI Agent Là Gì? *(8–10 trang)*

**Mục tiêu:** Giải thích lý thuyết rút ra từ Chương 1 — không khô khan, dùng analogy.

**Nội dung:**
- AI Agent vs AI Chat: sự khác biệt cốt lõi (analogy: nhân viên nhận lệnh vs nhân viên tự chủ)
- Vòng lặp Think → Act → Observe: giải thích bằng hình minh họa
- 4 loại AI Agent phổ biến: Conversational, Task, Research, Workflow
- Claude trong hệ sinh thái AI Agent: điểm mạnh và hạn chế
- Khi nào nên dùng Agent, khi nào không cần thiết

**Nguồn tài liệu:**
- Notebook `Agent Skills in VS Code` → PDF học thuật về Agent taxonomy
- Notebook `[20-05] Ứng dụng AI Agent cho nghiên cứu khoa học` → AI Agent.pdf
- Notebook `AI Agent Trong Xây Dựng (Bim, cad)`

**Prompt mẫu cho chương này:**
```
Viết Chương 2 giải thích AI Agent bằng ngôn ngữ đơn giản cho người
đi làm (không phải kỹ sư). Dùng analogy "nhân viên tự chủ vs nhân viên
nhận lệnh". Tránh thuật ngữ kỹ thuật, nếu phải dùng thì giải thích ngay.
```

---

### Chương 3 — Claude: Bộ Công Cụ Cốt Lõi *(15–18 trang)*

**Mục tiêu:** Hướng dẫn thực hành đầy đủ các tính năng Claude quan trọng nhất.

**Nội dung (5 mục):**

**3.1 — Bắt đầu với Claude**
- So sánh Claude.ai vs Claude Desktop vs Claude Code
- Cài đặt Claude Desktop (Windows/Mac)
- Giao diện và các chế độ làm việc

**3.2 — Nghệ thuật Prompting với Claude**
- Tại sao prompt cho Claude khác với ChatGPT
- Cấu trúc prompt 4 phần: Role + Context + Task + Format
- 10 pattern prompt hiệu quả nhất (có ví dụ thực tế)
- Hộp **"Lưu ý"**: 5 lỗi prompt người mới hay mắc

**3.3 — CLAUDE.md: Bộ nhớ dài hạn**
- CLAUDE.md là gì và tại sao quan trọng
- Cách viết CLAUDE.md cho công việc của bạn
- Ví dụ CLAUDE.md cho kỹ sư PCCC / quản lý dự án

**3.4 — Skills & MCP: Mở rộng sức mạnh**
- Skills là gì: Claude làm được thêm gì nhờ Skills
- MCP (Model Context Protocol): kết nối Claude với công cụ khác
- Ví dụ: Claude + Google Drive, Claude + NotebookLM

**3.5 — Làm việc với tài liệu dài**
- Upload PDF, Word, Excel vào Claude
- Kỹ thuật xử lý tài liệu lớn (chunking, summarization)
- Ví dụ: phân tích bộ tiêu chuẩn PCCC 200 trang

**Nguồn tài liệu:**
- Notebook `Claude Couse 2026` → Module 01-04 (100+ bài Markdown)
- Notebook `Học Claude, buổi 1` → các bài thực hành
- Notebook `Danh Mục Kỹ Năng Claude Code 2026` → CATALOG.md
- Notebook `Nghệ Thuật Kỹ Thuật Câu Lệnh Prompt Engineering` → PDF

**Prompt mẫu cho chương này:**
```
Viết mục 3.2 về Prompting. Bắt đầu bằng câu hỏi "Tại sao prompt
của bạn chưa hiệu quả?" rồi giải thích cấu trúc 4 phần. Mỗi pattern
phải có 1 ví dụ thực tế từ ngành xây dựng hoặc văn phòng.
```

---

### Chương 4 — Xây Dựng Workflow Tự Động *(12–15 trang)*

**Mục tiêu:** Độc giả biết cách kết nối Claude với các công cụ khác để tạo workflow.

**Nội dung:**
- Tư duy workflow: từ task đơn lẻ đến quy trình tự động
- Workflow 1: Claude + NotebookLM → tóm tắt và hỏi đáp tài liệu
- Workflow 2: Claude + Google Drive → xử lý và phân loại file
- Workflow 3: Claude + n8n (giới thiệu cơ bản) → tự động hóa email, báo cáo
- Thiết kế workflow của riêng bạn: template 5 bước
- Hộp **"Thử ngay"**: xây dựng 1 workflow đơn giản trong 1 giờ

**Nguồn tài liệu:**
- Notebook `Ces-Claude` → Buổi 2: Thiết kế Hệ AI Agent cho doanh nghiệp
- Notebook `Agent Skills-Opencode` → 01-12 bài học về Skills & Workflow
- Notebook `Học n8n`
- Notebook `Hệ Điều Hành OpenFang` → Agent Templates

**Prompt mẫu cho chương này:**
```
Viết Chương 4 với cấu trúc: mỗi workflow có (1) sơ đồ text-based
minh họa luồng dữ liệu, (2) hướng dẫn từng bước, (3) ví dụ đầu vào
và đầu ra cụ thể. Không yêu cầu code, chỉ dùng giao diện.
```

---

### Chương 5 — Case Studies Chuyên Sâu *(10–12 trang)*

**Mục tiêu:** 3 case study hoàn chỉnh từ thực tế, mỗi case có bài học rút ra.

**Case A — Kỹ sư PCCC & Xây dựng**
- Bài toán: xử lý hồ sơ thiết kế, kiểm tra tuân thủ tiêu chuẩn
- Giải pháp: Claude + NotebookLM + bộ tiêu chuẩn
- Kết quả: tiết kiệm bao nhiêu giờ/tuần

**Case B — Nghiên cứu Khoa học**
- Bài toán: review tài liệu, phân tích dữ liệu khảo sát
- Giải pháp: Claude + dataset thực tế + PhD Research Suite
- Kết quả: quy trình nghiên cứu được rút ngắn

**Case C — Quản lý Dự án & Văn phòng**
- Bài toán: tổng hợp báo cáo, soạn thảo công văn, theo dõi tiến độ
- Giải pháp: Claude + workflow email/tài liệu
- Kết quả: nâng cao năng suất cá nhân

**Nguồn tài liệu:**
- Notebook `[20-05] Ứng dụng AI Agent cho nghiên cứu khoa học` → toàn bộ
- `Xử lý dữ liệu - AI Agent for Research\dataset_nghien_cuu\` → dataset thực
- Notebook `Goertek`, `NOXH Bắc Giang` → hồ sơ thực tế
- Notebook `02. Học tập AI Quản Lý Dự Án Xây Dựng_Nhất Nghệ`

---

### Phụ lục — Prompt Templates & Checklist *(5–6 trang)*

**Nội dung:**
- **20+ Prompt sẵn dùng** theo nhóm công việc:
  - Nhóm 1: Phân tích tài liệu (5 prompts)
  - Nhóm 2: Soạn thảo văn bản (5 prompts)
  - Nhóm 3: Nghiên cứu & tổng hợp (5 prompts)
  - Nhóm 4: Kiểm tra & review (5 prompts)
- **Checklist Triển Khai** (1 trang):
  - Cài đặt Claude Desktop ☐
  - Viết CLAUDE.md đầu tiên ☐
  - Tạo notebook NotebookLM đầu tiên ☐
  - Xây dựng workflow đầu tiên ☐
- **Tài nguyên tiếp tục học** — link, notebook, cộng đồng

---

## 3. Quy Tắc Viết

### Giọng văn
- **Tông:** Đồng nghiệp giàu kinh nghiệm chia sẻ, không phải giáo viên giảng bài
- **Xưng hô:** "Bạn" (độc giả) và "tôi" (tác giả)
- **Câu:** Ngắn gọn, mỗi đoạn tối đa 4-5 câu
- **Tránh:** Thuật ngữ học thuật không giải thích, câu bị động quá nhiều

### Cấu trúc mỗi chương
```
[STORY HOOK] — Tình huống thực tế 1-2 đoạn
[NỘI DUNG CHÍNH] — Chia mục rõ ràng với heading
[HỘP THỬ NGAY] — Bài tập 5-30 phút, cụ thể
[TÓM TẮT CHƯƠNG] — 3-5 bullet points
```

### Các hộp nội dung đặc biệt

| Hộp | Ký hiệu | Dùng khi |
|---|---|---|
| Thử ngay | ▶ THỬ NGAY | Bài tập thực hành cuối mục |
| Lưu ý | ⚠ LƯU Ý | Cảnh báo lỗi phổ biến |
| Mẹo hay | 💡 MẸO | Kỹ thuật tiết kiệm thời gian |
| Ví dụ thực tế | 📋 VÍ DỤ | Case study ngắn trong mục |

### Formatting Markdown
- Heading: `##` cho mục chính, `###` cho mục con
- Prompt mẫu: dùng code block ` ``` `
- Danh sách bước: dùng số thứ tự `1. 2. 3.`
- Điểm nhấn quan trọng: **in đậm**

---

## 4. Nguồn Tài Liệu Theo Chương

| Chương | Notebook ID | Tên notebook |
|---|---|---|
| Ch.0 | `a13d33a5` | Ces-Claude |
| Ch.0 | `ae8be087` | Tổng Quan Về NotebookLM Dưới 13 Phút |
| Ch.1 | `97d7ed4b` | 01. CV PCCC FSP |
| Ch.1 | `c2ce2d7e` | Biên bản nghiệm thu PCCC Goertek |
| Ch.2 | `a9c623ea` | Agent Skills in VS Code |
| Ch.2 | `874cffad` | [20-05] AI Agent nghiên cứu khoa học |
| Ch.3 | `2a42eeff` | Claude Couse 2026 |
| Ch.3 | `35ac58c2` | Học Claude, buổi 1 |
| Ch.3 | `fd40aaa1` | Danh Mục Kỹ Năng Claude Code 2026 |
| Ch.4 | `7b0e17c7` | Agent Skills-Opencode |
| Ch.4 | `a13d33a5` | Ces-Claude |
| Ch.5 | `874cffad` | [20-05] AI Agent nghiên cứu khoa học |
| Ch.5 | `a5dfd6a3` | Goertek |
| Ch.5 | `624e3e2b` | 02. Học tập AI Quản Lý Dự Án |

**Dataset thực hành (local):**
```
Xử lý dữ liệu - AI Agent for Research\
├── dataset_nghien_cuu\survey_quantitative.csv
├── dataset_nghien_cuu\survey_qualitative.csv
├── dataset_nghien_cuu\interview_transcripts.txt
├── dataset_kinhtevimo\Kinh_Te_Vi_Mo_VietNam_2015_2024.xlsx
└── dataset_xahoi\Khao_Sat_Chat_Luong_CuocSong_2024.xlsx
```

---

## 5. Checklist Tiến Độ

### Giai đoạn 1 — Khung sườn
- [ ] Viết xong `instruction.md` (file này)
- [ ] Tạo cấu trúc thư mục dự án
- [ ] Thu thập tài liệu nguồn từ các notebook

### Giai đoạn 2 — Viết nội dung
- [ ] Chương 0 — Lời mở đầu
- [ ] Chương 1 — Quick Win (PCCC case study)
- [ ] Chương 2 — AI Agent là gì?
- [ ] Chương 3 — Claude bộ công cụ cốt lõi
- [ ] Chương 4 — Workflow tự động
- [ ] Chương 5 — Case Studies chuyên sâu
- [ ] Phụ lục — Prompt Templates

### Giai đoạn 3 — Hoàn thiện
- [ ] Review toàn bộ, kiểm tra tính nhất quán
- [ ] Bổ sung ảnh minh họa / sơ đồ
- [ ] Thiết kế PDF (Canva hoặc Word)
- [ ] Xuất bản lần đầu

---

## 6. Prompt Mẫu Để AI Hỗ Trợ Viết

### Prompt viết chương mới
```
Bạn đang hỗ trợ tôi viết ebook "Làm Chủ AI Agent với Claude"
hướng đến người đi làm đã biết ChatGPT, muốn nâng cấp lên Claude.

Viết [TÊN CHƯƠNG] với:
- Giọng văn: đồng nghiệp chia sẻ kinh nghiệm, không hàn lâm
- Bắt đầu bằng 1 tình huống thực tế (story hook)
- Có hộp "THỬ NGAY" ở cuối
- Độ dài: [X] trang A4
- Dùng ví dụ từ lĩnh vực: [PCCC / xây dựng / nghiên cứu]
```

### Prompt review và chỉnh sửa
```
Review đoạn văn sau từ ebook của tôi. Kiểm tra:
1. Giọng văn có thân thiện, dễ hiểu không?
2. Có thuật ngữ nào cần giải thích thêm không?
3. Ví dụ có đủ cụ thể, thực tế không?
4. Độ dài có phù hợp không?
Đề xuất chỉnh sửa cụ thể.
```

### Prompt tạo prompt template (Phụ lục)
```
Tạo 5 prompt mẫu cho nhóm "[TÊN NHÓM]" dùng với Claude.
Mỗi prompt phải: (1) có tên gợi nhớ, (2) cấu trúc rõ ràng với
placeholder [  ], (3) ví dụ đầu ra mẫu ngắn gọn.
Hướng đến người dùng văn phòng / kỹ thuật Việt Nam.
```

---

*Cập nhật instruction.md mỗi khi thay đổi hướng đi dự án.*
