# Ebook "Làm Chủ AI Agent với Claude" — Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Viết hoàn chỉnh ebook 60–75 trang "Làm Chủ AI Agent với Claude" theo đúng spec trong `instruction.md`, đầu ra là các file Markdown chương sẵn sàng thiết kế PDF.

**Architecture:** 7 chương viết tuần tự. Mỗi chương trải qua 4 giai đoạn: (1) thu thập nguồn từ NotebookLM, (2) tạo skeleton có cấu trúc đầy đủ, (3) viết nội dung từng mục, (4) review checklist. File Markdown riêng mỗi chương, sau cùng assembly thành 1 file tổng hợp.

**Tech Stack:** `notebooklm-py` CLI (`D:\Workspace\CES_GLOBAL\Notebooklm\Scripts\notebooklm.exe`), Markdown, PowerShell

---

## Cấu Trúc File

```
d:\Workspace\CES_GLOBAL\Notebooklm\
├── instruction.md                          [TỒN TẠI — spec dự án]
├── ebook\
│   ├── PROGRESS.md                         [TẠO MỚI — tracking tiến độ]
│   ├── sources\                            [TẠO MỚI — tài liệu trích xuất]
│   │   ├── ch0-ces-claude.md
│   │   ├── ch1-pccc-sources.md
│   │   ├── ch2-agent-sources.md
│   │   ├── ch3-claude-course-sources.md
│   │   ├── ch4-workflow-sources.md
│   │   └── ch5-casestudy-sources.md
│   ├── chuong-0-loi-mo-dau.md             [TẠO MỚI]
│   ├── chuong-1-quick-win.md              [TẠO MỚI]
│   ├── chuong-2-ai-agent-la-gi.md         [TẠO MỚI]
│   ├── chuong-3-claude-cot-loi.md         [TẠO MỚI]
│   ├── chuong-4-workflow-tu-dong.md       [TẠO MỚI]
│   ├── chuong-5-case-studies.md           [TẠO MỚI]
│   ├── phu-luc-prompt-templates.md        [TẠO MỚI]
│   └── FULL-EBOOK.md                      [TẠO MỚI — assembly cuối]
└── docs\superpowers\plans\
    └── 2026-05-27-ebook-lam-chu-ai-agent.md  [FILE NÀY]
```

---

## Task 1: Setup Cấu Trúc Thư Mục

**Files:**
- Create: `d:\Workspace\CES_GLOBAL\Notebooklm\ebook\`
- Create: `d:\Workspace\CES_GLOBAL\Notebooklm\ebook\sources\`
- Create: `d:\Workspace\CES_GLOBAL\Notebooklm\ebook\PROGRESS.md`

- [ ] **Step 1.1: Tạo thư mục ebook và sources**

```powershell
New-Item -ItemType Directory -Force "d:\Workspace\CES_GLOBAL\Notebooklm\ebook"
New-Item -ItemType Directory -Force "d:\Workspace\CES_GLOBAL\Notebooklm\ebook\sources"
```

Expected: `Directory: d:\Workspace\CES_GLOBAL\Notebooklm\ebook` và `...ebook\sources`

- [ ] **Step 1.2: Kiểm tra notebooklm CLI hoạt động**

```powershell
& "D:\Workspace\CES_GLOBAL\Notebooklm\Scripts\notebooklm.exe" list 2>&1 | Select-String -NotMatch "platform independent"
```

Expected: danh sách notebooks hiển thị, có các tên như `Ces-Claude`, `Claude Couse 2026`, v.v.

- [ ] **Step 1.3: Xác nhận 10 notebook cần thiết tồn tại**

Kiểm tra output bước 1.2 có chứa đủ partial IDs sau:
- `a13d33a5` — Ces-Claude
- `97d7ed4b` — 01. CV PCCC FSP
- `c2ce2d7e` — Biên bản nghiệm thu PCCC Goertek
- `a9c623ea` — Agent Skills in VS Code
- `874cffad` — [20-05] AI Agent nghiên cứu khoa học
- `2a42eeff` — Claude Couse 2026
- `35ac58c2` — Học Claude, buổi 1
- `7b0e17c7` — Agent Skills-Opencode
- `a5dfd6a3` — Goertek (hồ sơ xây dựng)
- `624e3e2b` — 02. Học tập AI Quản Lý Dự Án

Nếu bất kỳ ID nào thiếu, chạy lại `list` và ghi lại ID thực tế vào `instruction.md`.

- [ ] **Step 1.4: Tạo file PROGRESS.md**

Tạo `d:\Workspace\CES_GLOBAL\Notebooklm\ebook\PROGRESS.md`:

```markdown
# Tiến Độ Ebook — Làm Chủ AI Agent với Claude

## Giai Đoạn 1 — Setup
- [x] Tạo instruction.md
- [ ] Tạo cấu trúc thư mục (Task 1)
- [ ] Thu thập nguồn Ch.0+1 (Task 2)

## Giai Đoạn 2 — Viết Nội Dung
- [ ] Chương 0 — Lời Mở Đầu (Task 3)
- [ ] Chương 1 — Quick Win (Task 4)
- [ ] Chương 2 — AI Agent là gì? (Task 6)
- [ ] Chương 3 — Claude bộ công cụ cốt lõi (Task 7)
- [ ] Chương 4 — Workflow tự động (Task 9)
- [ ] Chương 5 — Case Studies (Task 10)
- [ ] Phụ lục — Prompt Templates (Task 11)

## Giai Đoạn 3 — Hoàn Thiện
- [ ] Review toàn bộ + kiểm tra nhất quán (Task 12)
- [ ] Assembly FULL-EBOOK.md (Task 12)
- [ ] Đếm trang, kiểm tra độ dài (Task 12)
```

---

## Task 2: Thu Thập Nguồn Chương 0 & 1

**Files:**
- Create: `d:\Workspace\CES_GLOBAL\Notebooklm\ebook\sources\ch0-ces-claude.md`
- Create: `d:\Workspace\CES_GLOBAL\Notebooklm\ebook\sources\ch1-pccc-sources.md`

- [ ] **Step 2.1: Hỏi notebook Ces-Claude về nội dung giới thiệu**

```powershell
& "D:\Workspace\CES_GLOBAL\Notebooklm\Scripts\notebooklm.exe" ask a13d33a5 "Claude khác ChatGPT ở những điểm cốt lõi nào? Liệt kê 3-5 điểm khác biệt chính dành cho người đi làm không phải kỹ sư." 2>&1 | Select-String -NotMatch "platform independent"
```

Lưu output vào `ebook\sources\ch0-ces-claude.md` phần **Khác biệt Claude vs ChatGPT**.

- [ ] **Step 2.2: Hỏi notebook Ces-Claude về story hook**

```powershell
& "D:\Workspace\CES_GLOBAL\Notebooklm\Scripts\notebooklm.exe" ask a13d33a5 "Có tình huống thực tế nào về việc dùng Claude tiết kiệm thời gian đáng kể trong công việc văn phòng hoặc kỹ thuật không? Mô tả cụ thể." 2>&1 | Select-String -NotMatch "platform independent"
```

Lưu vào `ch0-ces-claude.md` phần **Story Hook candidates**.

- [ ] **Step 2.3: Hỏi notebook PCCC FSP về hồ sơ Goertek**

```powershell
& "D:\Workspace\CES_GLOBAL\Notebooklm\Scripts\notebooklm.exe" ask 97d7ed4b "Tóm tắt nội dung chính của hồ sơ PCCC này: loại công trình, quy mô, các thông số kỹ thuật quan trọng." 2>&1 | Select-String -NotMatch "platform independent"
```

Lưu vào `ebook\sources\ch1-pccc-sources.md` phần **Hồ sơ PCCC FSP**.

- [ ] **Step 2.4: Hỏi notebook Biên bản nghiệm thu PCCC Goertek**

```powershell
& "D:\Workspace\CES_GLOBAL\Notebooklm\Scripts\notebooklm.exe" ask c2ce2d7e "Liệt kê các hạng mục kiểm tra trong biên bản nghiệm thu PCCC này. Đây là dữ liệu cho ví dụ checklist tự động." 2>&1 | Select-String -NotMatch "platform independent"
```

Lưu vào `ch1-pccc-sources.md` phần **Checklist nghiệm thu Goertek**.

- [ ] **Step 2.5: Kiểm tra file sources đã đủ nội dung**

```powershell
Get-Content "d:\Workspace\CES_GLOBAL\Notebooklm\ebook\sources\ch0-ces-claude.md" | Measure-Object -Line
Get-Content "d:\Workspace\CES_GLOBAL\Notebooklm\ebook\sources\ch1-pccc-sources.md" | Measure-Object -Line
```

Expected: mỗi file ít nhất 20 dòng. Nếu ít hơn, chạy thêm câu hỏi khác.

---

## Task 3: Viết Chương 0 — Lời Mở Đầu *(3–4 trang)*

**Files:**
- Create: `d:\Workspace\CES_GLOBAL\Notebooklm\ebook\chuong-0-loi-mo-dau.md`

- [ ] **Step 3.1: Tạo skeleton Chương 0**

Tạo `d:\Workspace\CES_GLOBAL\Notebooklm\ebook\chuong-0-loi-mo-dau.md` với nội dung:

```markdown
# Lời Mở Đầu

## [STORY HOOK — Tình huống thực tế tiết kiệm 3 giờ]

[TODO: Câu chuyện 2-3 đoạn, dùng dữ liệu từ ch0-ces-claude.md]

## Claude Khác ChatGPT Như Thế Nào?

### 1. [TODO: Điểm khác biệt 1]
### 2. [TODO: Điểm khác biệt 2]
### 3. [TODO: Điểm khác biệt 3]

## Bản Đồ Ebook

[TODO: Mô tả ngắn mỗi chương, 2-3 câu/chương]

## Cách Đọc Ebook Này Hiệu Quả Nhất

[TODO: 3-4 gợi ý cụ thể]
```

- [ ] **Step 3.2: Kiểm tra skeleton có đủ 4 mục bắt buộc**

```powershell
Select-String -Path "d:\Workspace\CES_GLOBAL\Notebooklm\ebook\chuong-0-loi-mo-dau.md" -Pattern "STORY HOOK|Khác ChatGPT|Bản Đồ Ebook|Cách Đọc"
```

Expected: 4 matches. Nếu thiếu, bổ sung vào skeleton.

- [ ] **Step 3.3: Viết phần STORY HOOK**

Dựa vào `ch0-ces-claude.md` phần Story Hook candidates, viết đoạn mở đầu:
- Tình huống: người kỹ sư/nhân viên gặp deadline với tài liệu dày
- Hành động: dùng Claude trong 15 phút
- Kết quả: tiết kiệm 3 giờ làm tay
- Giọng văn: kể chuyện, không giảng bài, dùng "bạn"

Thay `[TODO]` phần Story Hook bằng đoạn văn đã viết.

- [ ] **Step 3.4: Viết phần 3 điểm khác biệt Claude vs ChatGPT**

Dùng dữ liệu từ `ch0-ces-claude.md` phần Khác biệt. Mỗi điểm:
- Tên điểm khác biệt (heading `###`)
- Giải thích 2-3 câu bằng ngôn ngữ không kỹ thuật
- 1 ví dụ cụ thể (không cần hộp đặc biệt)

- [ ] **Step 3.5: Viết Bản Đồ Ebook và Cách Đọc**

Bản đồ ebook: 1 bảng hoặc danh sách mô tả ngắn từng chương.
Cách đọc: 4 gợi ý (ví dụ: "Làm bài tập THỬ NGAY trước khi đọc tiếp", "Đọc với tài liệu thực của bạn", v.v.)

- [ ] **Step 3.6: Review Chương 0 theo checklist**

Kiểm tra từng tiêu chí — đánh ✓ hoặc ghi vấn đề:
```
[ ] Có story hook thực tế, không trừu tượng
[ ] Không có [TODO] còn sót
[ ] Giọng văn: dùng "bạn/tôi", không "người dùng/độc giả"
[ ] Không có thuật ngữ kỹ thuật chưa giải thích
[ ] Câu ngắn, mỗi đoạn ≤ 5 câu
[ ] Độ dài 3-4 trang A4 (~600-800 chữ)
```

Đếm chữ: `(Get-Content "...chuong-0-loi-mo-dau.md" | Measure-Object -Word).Words`

Expected: 600–800 words. Nếu ít hơn 600: bổ sung thêm ví dụ. Nếu hơn 800: cắt bớt.

- [ ] **Step 3.7: Đánh dấu hoàn thành trong PROGRESS.md**

Cập nhật `ebook\PROGRESS.md` dòng `- [ ] Chương 0` thành `- [x] Chương 0 — Lời Mở Đầu ✓`

---

## Task 4: Viết Chương 1 — Quick Win *(10–12 trang)*

**Files:**
- Create: `d:\Workspace\CES_GLOBAL\Notebooklm\ebook\chuong-1-quick-win.md`

- [ ] **Step 4.1: Tạo skeleton Chương 1**

Tạo `d:\Workspace\CES_GLOBAL\Notebooklm\ebook\chuong-1-quick-win.md`:

```markdown
# Chương 1: Quick Win — Thực Hành Ngay Hôm Nay

## [STORY HOOK — Tình huống hồ sơ PCCC Goertek]

[TODO: 1-2 đoạn tình huống thực tế]

## Case Study: Phân Tích Hồ Sơ PCCC với Claude

### Bước 1: Upload Tài Liệu và Đặt Câu Hỏi

[TODO: Hướng dẫn cụ thể với ví dụ prompt thực]

### Bước 2: Yêu Cầu Tóm Tắt và Trích Xuất Thông Số

[TODO: Prompt mẫu + output mẫu từ hồ sơ Goertek]

### Bước 3: Tạo Checklist Nghiệm Thu Tự Động

[TODO: Prompt mẫu + checklist output thực tế]

## Kết Quả: Trước và Sau

[TODO: Bảng so sánh: làm tay vs dùng Claude — thời gian, chất lượng]

▶ THỬ NGAY

[TODO: 3 bài tập cụ thể với tài liệu của độc giả]

## Tóm Tắt Chương 1

[TODO: 3-5 bullet points]
```

- [ ] **Step 4.2: Kiểm tra skeleton đủ cấu trúc bắt buộc**

```powershell
Select-String -Path "d:\Workspace\CES_GLOBAL\Notebooklm\ebook\chuong-1-quick-win.md" -Pattern "STORY HOOK|Bước 1|Bước 2|Bước 3|THỬ NGAY|Tóm Tắt"
```

Expected: 6 matches.

- [ ] **Step 4.3: Viết STORY HOOK từ dữ liệu hồ sơ PCCC**

Dùng thông tin từ `ch1-pccc-sources.md` — hồ sơ PCCC nhà máy Goertek Bắc Ninh. Kịch bản:
- Kỹ sư nhận hồ sơ 200+ trang cần review trong 2 ngày
- Câu hỏi: cần kiểm tra gì, thiếu gì, có sai so với QCVN không?
- Mở bài = câu hỏi "Bạn đã bao giờ nhận một chồng hồ sơ 200 trang và cần review xong buổi chiều?"

- [ ] **Step 4.4: Viết Bước 1 — Upload và đặt câu hỏi**

Bao gồm:
- Screenshot-like text minh họa giao diện Claude (dùng code block để mô phỏng)
- Prompt ví dụ thực tế:
  ```
  Tôi vừa upload hồ sơ thiết kế PCCC nhà xưởng B1-X1 Goertek.
  Hãy đọc và cho tôi biết: công trình này thuộc nhóm nguy hiểm cháy nổ
  nào, và cần kiểm tra những hệ thống PCCC gì theo QCVN 06:2022?
  ```
- Output mẫu (tổng hợp từ `ch1-pccc-sources.md`)

- [ ] **Step 4.5: Viết Bước 2 — Tóm tắt và trích xuất thông số**

Bao gồm:
- Prompt tóm tắt: `"Tóm tắt thông số kỹ thuật chính: diện tích, số tầng, tải trọng, hệ thống chữa cháy được thiết kế"`
- Output mẫu dạng bảng
- 💡 MẸO: "Dùng từ 'dạng bảng' trong prompt để Claude tự format output thành bảng"

- [ ] **Step 4.6: Viết Bước 3 — Tạo checklist nghiệm thu**

Dùng dữ liệu từ `ch1-pccc-sources.md` phần Checklist nghiệm thu Goertek:
- Prompt: `"Dựa trên hồ sơ này, tạo checklist kiểm tra nghiệm thu PCCC theo QCVN 06:2022. Format: checkbox markdown, nhóm theo hệ thống"`
- Output mẫu 10-15 dòng checklist thực tế từ dữ liệu Goertek
- ⚠ LƯU Ý: "Luôn kiểm tra lại checklist với kỹ sư có kinh nghiệm trước khi dùng chính thức"

- [ ] **Step 4.7: Viết bảng so sánh Trước/Sau**

```markdown
| Công việc | Làm tay | Dùng Claude | Tiết kiệm |
|---|---|---|---|
| Đọc hiểu hồ sơ 200 trang | 3-4 giờ | 20 phút | ~3 giờ |
| Tạo checklist nghiệm thu | 45 phút | 5 phút | ~40 phút |
| Tìm điểm thiếu sót | 1-2 giờ | 10 phút | ~1.5 giờ |
| **Tổng** | **~5-7 giờ** | **~35 phút** | **~5 giờ** |
```

- [ ] **Step 4.8: Viết hộp THỬ NGAY**

Ba bài tập cụ thể:
```markdown
▶ THỬ NGAY — 3 bài tập (30 phút)

**Bài 1 (5 phút):** Upload 1 tài liệu PDF từ công việc của bạn.
Hỏi Claude: "Tóm tắt 5 điểm quan trọng nhất trong tài liệu này."

**Bài 2 (10 phút):** Từ tài liệu đó, yêu cầu Claude tạo checklist
kiểm tra công việc phù hợp với lĩnh vực của bạn.

**Bài 3 (15 phút):** Đặt câu hỏi kỹ thuật/chuyên môn về nội dung
tài liệu. So sánh câu trả lời với hiểu biết của bạn.
```

- [ ] **Step 4.9: Viết Tóm Tắt Chương 1**

5 bullet points tóm tắt bài học:
- Claude xử lý tài liệu kỹ thuật dài nhanh hơn đọc thủ công ~10x
- Prompt cụ thể → output cụ thể (tránh câu hỏi mơ hồ)
- Checklist tự động giúp tiết kiệm 40+ phút/hồ sơ
- Luôn review output của Claude trước khi dùng chính thức
- [bullet 5 từ thực tế case study]

- [ ] **Step 4.10: Review Chương 1 theo checklist**

```
[ ] Story hook dùng tình huống PCCC thực tế (không hư cấu)
[ ] Có đủ 3 bước hướng dẫn với prompt ví dụ thực tế
[ ] Có bảng so sánh trước/sau với số liệu cụ thể
[ ] Có hộp THỬ NGAY với 3 bài tập
[ ] Có tóm tắt chương 5 bullet
[ ] Không có [TODO] còn sót
[ ] Độ dài 2000–2400 chữ (10-12 trang)
```

Đếm chữ: `(Get-Content "...chuong-1-quick-win.md" | Measure-Object -Word).Words`

- [ ] **Step 4.11: Cập nhật PROGRESS.md**

---

## Task 5: Thu Thập Nguồn Chương 2 & 3

**Files:**
- Create: `d:\Workspace\CES_GLOBAL\Notebooklm\ebook\sources\ch2-agent-sources.md`
- Create: `d:\Workspace\CES_GLOBAL\Notebooklm\ebook\sources\ch3-claude-course-sources.md`

- [ ] **Step 5.1: Hỏi notebook Agent Skills về AI Agent taxonomy**

```powershell
& "D:\Workspace\CES_GLOBAL\Notebooklm\Scripts\notebooklm.exe" ask a9c623ea "Giải thích AI Agent là gì theo cách đơn giản nhất. Phân biệt AI Agent với AI Chat thông thường. Nêu các loại Agent phổ biến." 2>&1 | Select-String -NotMatch "platform independent"
```

Lưu vào `ch2-agent-sources.md` phần **Định nghĩa và phân loại**.

- [ ] **Step 5.2: Hỏi notebook AI Agent nghiên cứu khoa học về Think-Act-Observe**

```powershell
& "D:\Workspace\CES_GLOBAL\Notebooklm\Scripts\notebooklm.exe" ask 874cffad "Vòng lặp Think-Act-Observe trong AI Agent hoạt động như thế nào? Giải thích bằng ví dụ cụ thể." 2>&1 | Select-String -NotMatch "platform independent"
```

Lưu vào `ch2-agent-sources.md` phần **Think-Act-Observe loop**.

- [ ] **Step 5.3: Hỏi notebook Claude Course 2026 về prompting**

```powershell
& "D:\Workspace\CES_GLOBAL\Notebooklm\Scripts\notebooklm.exe" ask 2a42eeff "Tổng hợp các kỹ thuật prompting hiệu quả nhất với Claude. Đặc biệt cấu trúc prompt 4 phần và các pattern hay dùng." 2>&1 | Select-String -NotMatch "platform independent"
```

Lưu vào `ch3-claude-course-sources.md` phần **Prompting techniques**.

- [ ] **Step 5.4: Hỏi notebook Claude Course 2026 về CLAUDE.md**

```powershell
& "D:\Workspace\CES_GLOBAL\Notebooklm\Scripts\notebooklm.exe" ask 2a42eeff "CLAUDE.md là gì? Cách viết CLAUDE.md hiệu quả? Cho ví dụ cụ thể." 2>&1 | Select-String -NotMatch "platform independent"
```

Lưu vào `ch3-claude-course-sources.md` phần **CLAUDE.md**.

- [ ] **Step 5.5: Hỏi notebook Học Claude buổi 1 về Skills và MCP**

```powershell
& "D:\Workspace\CES_GLOBAL\Notebooklm\Scripts\notebooklm.exe" ask 35ac58c2 "Skills và MCP trong Claude là gì? Cho ví dụ tích hợp Claude với các công cụ khác như Google Drive, NotebookLM." 2>&1 | Select-String -NotMatch "platform independent"
```

Lưu vào `ch3-claude-course-sources.md` phần **Skills và MCP**.

- [ ] **Step 5.6: Hỏi notebook Danh Mục Kỹ Năng Claude Code 2026**

```powershell
& "D:\Workspace\CES_GLOBAL\Notebooklm\Scripts\notebooklm.exe" ask fd40aaa1 "Liệt kê các nhóm kỹ năng/tính năng chính của Claude Code. Kỹ năng nào hữu ích nhất cho người dùng không phải lập trình viên?" 2>&1 | Select-String -NotMatch "platform independent"
```

Lưu vào `ch3-claude-course-sources.md` phần **Danh mục kỹ năng**.

---

## Task 6: Viết Chương 2 — AI Agent Là Gì? *(8–10 trang)*

**Files:**
- Create: `d:\Workspace\CES_GLOBAL\Notebooklm\ebook\chuong-2-ai-agent-la-gi.md`

- [ ] **Step 6.1: Tạo skeleton Chương 2**

Tạo `chuong-2-ai-agent-la-gi.md`:

```markdown
# Chương 2: AI Agent Là Gì?

## [STORY HOOK — Analogy nhân viên tự chủ vs nhận lệnh]

[TODO: 1-2 đoạn so sánh]

## AI Agent vs AI Chat: Sự Khác Biệt Cốt Lõi

[TODO: Giải thích qua analogy, không dùng thuật ngữ kỹ thuật]

## Vòng Lặp Think → Act → Observe

[TODO: Giải thích + sơ đồ text-based ASCII]

## 4 Loại AI Agent Phổ Biến

### 1. Conversational Agent
[TODO]
### 2. Task Agent
[TODO]
### 3. Research Agent
[TODO]
### 4. Workflow Agent
[TODO]

## Claude Trong Hệ Sinh Thái AI Agent

[TODO: Điểm mạnh và hạn chế của Claude]

## Khi Nào Nên Dùng Agent, Khi Nào Không?

[TODO: Bảng hoặc danh sách có/không]

▶ THỬ NGAY

[TODO: Bài tập nhận dạng loại Agent phù hợp với công việc]

## Tóm Tắt Chương 2

[TODO: 4-5 bullet]
```

- [ ] **Step 6.2: Viết STORY HOOK — Analogy nhân viên**

```markdown
Hãy tưởng tượng bạn có hai loại nhân viên:

**Nhân viên A** — mỗi khi cần gì, bạn phải gọi điện, giải thích,
chờ kết quả, rồi lại gọi cho bước tiếp theo. Không bao giờ tự
chủ động, không nhớ hôm qua bạn nói gì.

**Nhân viên B** — bạn chỉ cần nói "Chuẩn bị báo cáo tháng". Họ
tự tìm dữ liệu, tự tổng hợp, tự kiểm tra, rồi đưa bản hoàn chỉnh
cho bạn. Khi thiếu thông tin, họ hỏi thêm. Khi có vấn đề, họ
báo cáo.

ChatGPT là Nhân viên A. AI Agent (với Claude) là Nhân viên B.
```

- [ ] **Step 6.3: Viết phần Think-Act-Observe với sơ đồ ASCII**

Dùng dữ liệu từ `ch2-agent-sources.md`. Sơ đồ text-based:

```
THINK ──→ ACT ──→ OBSERVE
  ↑                  │
  └──────────────────┘
         (lặp lại)

THINK: Claude đọc yêu cầu, lên kế hoạch hành động
ACT:   Claude thực hiện: tìm kiếm, viết, tính toán, gọi tool
OBSERVE: Claude đọc kết quả, quyết định bước tiếp theo
```

Giải thích mỗi bước bằng ví dụ công việc văn phòng.

- [ ] **Step 6.4: Viết 4 loại AI Agent**

Mỗi loại: tên + định nghĩa 1 câu + ví dụ thực tế từ công việc VN:
- Conversational: Claude.ai chat, hỏi đáp tài liệu NotebookLM
- Task: Claude tự động tạo báo cáo từ template
- Research: Claude + web search tổng hợp thông tin
- Workflow: Claude + n8n tự động hóa quy trình

- [ ] **Step 6.5: Viết bảng Khi Nào Dùng / Không Dùng Agent**

```markdown
| Tình huống | Dùng Agent? | Tại sao |
|---|---|---|
| Hỏi 1 câu hỏi đơn giản | ❌ Không cần | Chat thường đủ |
| Xử lý 50 file PDF | ✅ Nên dùng | Agent xử lý tuần tự |
| Viết 1 email | ❌ Không cần | Chat nhanh hơn |
| Tự động hóa báo cáo hàng tuần | ✅ Nên dùng | Tiết kiệm thời gian |
| Nghiên cứu + tổng hợp tài liệu | ✅ Nên dùng | Research Agent |
```

- [ ] **Step 6.6: Viết hộp THỬ NGAY và Tóm Tắt**

THỬ NGAY — bài tập nhận dạng:
```
Liệt kê 3 công việc lặp đi lặp lại mỗi tuần của bạn.
Với mỗi công việc, trả lời:
- Có cần xử lý nhiều bước không? (→ Task/Workflow Agent)
- Có cần tìm và tổng hợp thông tin không? (→ Research Agent)
- Chỉ cần hỏi đáp? (→ Chat thường là đủ)
```

- [ ] **Step 6.7: Review Chương 2**

```
[ ] Analogy nhân viên A/B xuất hiện ở đầu và được nhắc lại
[ ] Không dùng thuật ngữ kỹ thuật chưa giải thích
[ ] Sơ đồ ASCII Think-Act-Observe đúng định dạng
[ ] 4 loại Agent có ví dụ thực tế Việt Nam
[ ] Bảng Khi Nào Dùng/Không đầy đủ ít nhất 5 hàng
[ ] Không có [TODO] còn sót
[ ] Độ dài 1600–2000 chữ (8-10 trang)
```

- [ ] **Step 6.8: Cập nhật PROGRESS.md**

---

## Task 7: Viết Chương 3 — Claude: Bộ Công Cụ Cốt Lõi *(15–18 trang)*

**Files:**
- Create: `d:\Workspace\CES_GLOBAL\Notebooklm\ebook\chuong-3-claude-cot-loi.md`

*Chương dài nhất — chia thành 5 mục, viết tuần tự.*

- [ ] **Step 7.1: Tạo skeleton Chương 3**

Tạo `chuong-3-claude-cot-loi.md` với đầy đủ 5 mục heading và `[TODO]` tương ứng.

```markdown
# Chương 3: Claude — Bộ Công Cụ Cốt Lõi

## 3.1 Bắt Đầu với Claude

### So Sánh Claude.ai vs Claude Desktop vs Claude Code
[TODO]

### Cài Đặt Claude Desktop
[TODO: Windows và Mac]

### Giao Diện và Các Chế Độ Làm Việc
[TODO]

## 3.2 Nghệ Thuật Prompting với Claude

### Tại Sao Prompt cho Claude Khác ChatGPT?
[TODO]

### Cấu Trúc Prompt 4 Phần: Role + Context + Task + Format
[TODO]

### 10 Pattern Prompt Hiệu Quả Nhất
[TODO: mỗi pattern có ví dụ ngành xây dựng/văn phòng]

⚠ LƯU Ý: 5 Lỗi Prompt Người Mới Hay Mắc
[TODO]

## 3.3 CLAUDE.md: Bộ Nhớ Dài Hạn

### CLAUDE.md Là Gì và Tại Sao Quan Trọng?
[TODO]

### Cách Viết CLAUDE.md Cho Công Việc Của Bạn
[TODO]

📋 VÍ DỤ: CLAUDE.md cho Kỹ Sư PCCC
[TODO]

📋 VÍ DỤ: CLAUDE.md cho Quản Lý Dự Án
[TODO]

## 3.4 Skills & MCP: Mở Rộng Sức Mạnh

### Skills Là Gì?
[TODO]

### MCP (Model Context Protocol)
[TODO]

📋 VÍ DỤ: Claude + Google Drive
[TODO]

📋 VÍ DỤ: Claude + NotebookLM
[TODO]

## 3.5 Làm Việc với Tài Liệu Dài

### Upload PDF, Word, Excel vào Claude
[TODO]

### Kỹ Thuật Xử Lý Tài Liệu Lớn
[TODO: chunking, summarization]

📋 VÍ DỤ: Phân Tích Tiêu Chuẩn PCCC 200 Trang
[TODO]

▶ THỬ NGAY

[TODO: 3 bài tập thực hành]

## Tóm Tắt Chương 3

[TODO: 5 bullet]
```

- [ ] **Step 7.2: Viết mục 3.1 — Bắt đầu với Claude**

Bảng so sánh 3 phiên bản:

```markdown
| | Claude.ai | Claude Desktop | Claude Code |
|---|---|---|---|
| Truy cập | Trình duyệt web | Ứng dụng máy tính | Terminal/IDE |
| Phù hợp | Dùng ngay, không cài | Tích hợp sâu vào máy | Lập trình viên |
| Tính năng MCP | Hạn chế | ✅ Đầy đủ | ✅ Đầy đủ |
| Đối tượng | Mọi người | Người dùng nâng cao | Developer |
```

Hướng dẫn cài Claude Desktop: link + 3 bước đơn giản (không dài hơn 1/2 trang).

- [ ] **Step 7.3: Viết mục 3.2 — Prompting**

Dùng dữ liệu từ `ch3-claude-course-sources.md`. Viết:
- Phần "Tại sao khác ChatGPT": 1 đoạn so sánh trực tiếp
- Cấu trúc 4 phần: Role + Context + Task + Format (ví dụ đầy đủ)
- 10 pattern: mỗi pattern có tên + prompt template + ví dụ ngành VN

Ví dụ 1 pattern:
```
**Pattern 3: "Phân tích theo tiêu chí"**
Prompt: "Đóng vai [chuyên gia X]. Phân tích [tài liệu/dữ liệu] theo
các tiêu chí: [tiêu chí 1], [tiêu chí 2], [tiêu chí 3].
Format: bảng so sánh."

Ví dụ thực tế (kỹ sư PCCC):
"Đóng vai kiểm tra viên PCCC. Phân tích hồ sơ thiết kế này theo
tiêu chí: tuân thủ QCVN 06:2022, đầy đủ bản vẽ, tính toán đủ hệ
thống. Format: bảng ✅/❌ với ghi chú."
```

- [ ] **Step 7.4: Viết mục 3.3 — CLAUDE.md**

Dùng dữ liệu từ `ch3-claude-course-sources.md`. Bao gồm:
- Giải thích CLAUDE.md = "bộ nhớ tổ chức" của Claude trong dự án
- 2 ví dụ CLAUDE.md thực tế:

```markdown
📋 VÍ DỤ: CLAUDE.md cho Kỹ Sư PCCC

# Context
Tôi là kỹ sư PCCC với 10 năm kinh nghiệm tại Việt Nam.
Tôi làm việc với các công trình xây dựng dân dụng và công nghiệp.

# Tiêu Chuẩn Áp Dụng
- QCVN 06:2022 (PCCC)
- TCVN 5738:2021 (hệ thống báo cháy)
- TCVN 7336:2021 (hệ thống phun nước)

# Phong Cách Làm Việc
- Luôn trả lời bằng tiếng Việt
- Trích dẫn điều khoản cụ thể khi đề cập tiêu chuẩn
- Format checklist khi liệt kê hạng mục kiểm tra
```

- [ ] **Step 7.5: Viết mục 3.4 — Skills & MCP**

Giải thích Skills = "kỹ năng mở rộng" (analogy: plugin/add-on)
MCP = "cầu nối với công cụ khác" (analogy: USB adapter)

2 ví dụ tích hợp thực tế:
- Claude + Google Drive: tìm và đọc file từ Drive
- Claude + NotebookLM: hỏi đáp tài liệu trong notebook

- [ ] **Step 7.6: Viết mục 3.5 — Tài liệu dài**

Kỹ thuật:
- Chunking: chia PDF thành phần, upload từng phần
- Summarization pyramid: tóm tắt → hỏi chi tiết
- Ví dụ thực tế: tiêu chuẩn QCVN 06:2022 200 trang

- [ ] **Step 7.7: Viết hộp THỬ NGAY và Tóm Tắt Chương 3**

3 bài tập:
1. Cài Claude Desktop (nếu chưa) — 10 phút
2. Thử prompt 4 phần với 1 nhiệm vụ thực tế — 10 phút
3. Viết CLAUDE.md đầu tiên cho công việc của bạn — 15 phút

- [ ] **Step 7.8: Review Chương 3**

```
[ ] Bảng so sánh 3 phiên bản Claude đầy đủ, đúng
[ ] 10 pattern prompt mỗi cái có ví dụ thực tế ngành VN
[ ] Có 2 ví dụ CLAUDE.md hoàn chỉnh
[ ] Giải thích Skills/MCP không dùng thuật ngữ kỹ thuật khó
[ ] Không có [TODO] còn sót
[ ] Độ dài 3000–3600 chữ (15-18 trang)
```

- [ ] **Step 7.9: Cập nhật PROGRESS.md**

---

## Task 8: Thu Thập Nguồn Chương 4 & 5

**Files:**
- Create: `d:\Workspace\CES_GLOBAL\Notebooklm\ebook\sources\ch4-workflow-sources.md`
- Create: `d:\Workspace\CES_GLOBAL\Notebooklm\ebook\sources\ch5-casestudy-sources.md`

- [ ] **Step 8.1: Hỏi notebook Agent Skills-Opencode về workflow**

```powershell
& "D:\Workspace\CES_GLOBAL\Notebooklm\Scripts\notebooklm.exe" ask 7b0e17c7 "Cách thiết kế workflow kết hợp Claude với các công cụ khác. Cho ví dụ workflow cụ thể từ 3-5 bước." 2>&1 | Select-String -NotMatch "platform independent"
```

Lưu vào `ch4-workflow-sources.md`.

- [ ] **Step 8.2: Hỏi Ces-Claude về workflow doanh nghiệp**

```powershell
& "D:\Workspace\CES_GLOBAL\Notebooklm\Scripts\notebooklm.exe" ask a13d33a5 "Thiết kế hệ AI Agent cho doanh nghiệp: các thành phần chính, cách kết nối, ví dụ thực tế." 2>&1 | Select-String -NotMatch "platform independent"
```

Lưu vào `ch4-workflow-sources.md`.

- [ ] **Step 8.3: Hỏi notebook AI Agent nghiên cứu về case study nghiên cứu**

```powershell
& "D:\Workspace\CES_GLOBAL\Notebooklm\Scripts\notebooklm.exe" ask 874cffad "Mô tả quy trình ứng dụng AI Agent trong nghiên cứu khoa học: từ thu thập dữ liệu đến phân tích. Kết quả đạt được là gì?" 2>&1 | Select-String -NotMatch "platform independent"
```

Lưu vào `ch5-casestudy-sources.md`.

- [ ] **Step 8.4: Đọc dataset nghiên cứu thực tế**

```powershell
Get-Content "d:\Workspace\CES_GLOBAL\Notebooklm\Xử lý dữ liệu - AI Agent for Research\dataset_nghien_cuu\survey_quantitative.csv" -TotalCount 10
```

Ghi lại cấu trúc dataset (cột, số hàng mẫu) vào `ch5-casestudy-sources.md` phần **Dataset thực tế**.

- [ ] **Step 8.5: Hỏi Goertek notebook về case study xây dựng**

```powershell
& "D:\Workspace\CES_GLOBAL\Notebooklm\Scripts\notebooklm.exe" ask a5dfd6a3 "Tóm tắt dự án Goertek: loại công trình, quy mô, các vấn đề PCCC/xây dựng nổi bật." 2>&1 | Select-String -NotMatch "platform independent"
```

Lưu vào `ch5-casestudy-sources.md` phần **Case A Goertek**.

---

## Task 9: Viết Chương 4 — Xây Dựng Workflow Tự Động *(12–15 trang)*

**Files:**
- Create: `d:\Workspace\CES_GLOBAL\Notebooklm\ebook\chuong-4-workflow-tu-dong.md`

- [ ] **Step 9.1: Tạo skeleton Chương 4**

```markdown
# Chương 4: Xây Dựng Workflow Tự Động

## [STORY HOOK — Từ task lặp đi lặp lại đến quy trình tự động]

[TODO]

## Tư Duy Workflow: Từ Task Đơn Lẻ Đến Quy Trình

[TODO: Giải thích tại sao cần workflow, khi nào worth it]

## Workflow 1: Claude + NotebookLM → Tóm Tắt Tài Liệu

[TODO: sơ đồ text + hướng dẫn từng bước + ví dụ I/O]

## Workflow 2: Claude + Google Drive → Xử Lý File

[TODO: sơ đồ text + hướng dẫn từng bước + ví dụ I/O]

## Workflow 3: Claude + n8n → Tự Động Hóa Báo Cáo

[TODO: giới thiệu cơ bản n8n + 1 ví dụ workflow đơn giản]

## Template 5 Bước: Thiết Kế Workflow Của Bạn

[TODO: framework có thể tái sử dụng]

▶ THỬ NGAY

[TODO: xây 1 workflow trong 1 giờ]

## Tóm Tắt Chương 4

[TODO]
```

- [ ] **Step 9.2: Viết STORY HOOK**

Tình huống: nhân viên văn phòng mỗi thứ Hai tổng hợp báo cáo từ 5 email + 3 file Google Drive + cuộc họp → 3 giờ làm tay. Với workflow Claude + Drive + email: 15 phút.

- [ ] **Step 9.3: Viết 3 workflow với sơ đồ text-based**

Mỗi workflow theo format:
```
[Sơ đồ luồng dữ liệu]
INPUT → [Claude/Tool 1] → [Claude/Tool 2] → OUTPUT

[Hướng dẫn từng bước — đánh số]
1. ...
2. ...

[Ví dụ cụ thể]
INPUT: "..."
OUTPUT: "..."
```

**Workflow 1** — Claude + NotebookLM:
```
PDF/Tài liệu → [NotebookLM: lưu trữ] → [Claude: hỏi đáp] → Báo cáo
```

**Workflow 2** — Claude + Google Drive (qua MCP):
```
Google Drive → [Claude đọc file] → [Claude xử lý] → Tóm tắt/Phân loại
```

**Workflow 3** — Claude + n8n (cơ bản):
```
Trigger (lịch/email) → [n8n: kích hoạt] → [Claude: viết nội dung] → [n8n: gửi]
```

- [ ] **Step 9.4: Viết Template 5 Bước**

```markdown
## Template 5 Bước: Thiết Kế Workflow

**Bước 1: Xác định task lặp lại** — Công việc gì bạn làm hàng tuần?
**Bước 2: Vẽ luồng hiện tại** — INPUT là gì → bạn làm gì → OUTPUT là gì?
**Bước 3: Tìm điểm tự động hóa** — Bước nào Claude làm được?
**Bước 4: Chọn công cụ kết nối** — Chỉ Claude? Claude + Drive? Claude + n8n?
**Bước 5: Test và cải thiện** — Chạy thử với dữ liệu thật, đo thời gian tiết kiệm
```

- [ ] **Step 9.5: Viết THỬ NGAY và Tóm Tắt**

THỬ NGAY: "Trong 1 giờ, build Workflow 1 (Claude + NotebookLM)":
1. Upload 1 tài liệu quan trọng vào NotebookLM (10 phút)
2. Mở Claude, kết nối với notebook đó (nếu có MCP) hoặc copy nội dung (10 phút)
3. Đặt 5 câu hỏi quan trọng về tài liệu (20 phút)
4. Yêu cầu Claude tổng hợp thành báo cáo 1 trang (10 phút)
5. Lưu workflow này thành template để dùng lại (10 phút)

- [ ] **Step 9.6: Review Chương 4**

```
[ ] 3 workflow có sơ đồ text-based rõ ràng
[ ] Mỗi workflow có ví dụ đầu vào và đầu ra cụ thể
[ ] Template 5 bước có thể áp dụng ngay
[ ] THỬ NGAY có timeline 1 giờ cụ thể
[ ] Không yêu cầu viết code
[ ] Không có [TODO] còn sót
[ ] Độ dài 2400–3000 chữ (12-15 trang)
```

- [ ] **Step 9.7: Cập nhật PROGRESS.md**

---

## Task 10: Viết Chương 5 — Case Studies Chuyên Sâu *(10–12 trang)*

**Files:**
- Create: `d:\Workspace\CES_GLOBAL\Notebooklm\ebook\chuong-5-case-studies.md`

- [ ] **Step 10.1: Tạo skeleton Chương 5**

```markdown
# Chương 5: Case Studies Chuyên Sâu

## Giới Thiệu: Ba Bài Toán, Một Giải Pháp

[TODO: 1 đoạn giới thiệu 3 case]

## Case A: Kỹ Sư PCCC & Xây Dựng

### Bài Toán
[TODO]
### Giải Pháp: Claude + NotebookLM + Tiêu Chuẩn
[TODO]
### Kết Quả
[TODO: số liệu cụ thể giờ tiết kiệm/tuần]
### Bài Học
[TODO: 3 điểm]

## Case B: Nghiên Cứu Khoa Học

### Bài Toán
[TODO]
### Giải Pháp: Claude + Dataset + PhD Research Suite
[TODO]
### Kết Quả
[TODO]
### Bài Học
[TODO: 3 điểm]

## Case C: Quản Lý Dự Án & Văn Phòng

### Bài Toán
[TODO]
### Giải Pháp: Claude + Workflow Email/Tài Liệu
[TODO]
### Kết Quả
[TODO]
### Bài Học
[TODO: 3 điểm]

## Điểm Chung Của 3 Case

[TODO: 3-4 pattern xuất hiện ở cả 3 case]

▶ THỬ NGAY

[TODO: áp dụng pattern vào ngành của độc giả]

## Tóm Tắt Chương 5

[TODO]
```

- [ ] **Step 10.2: Viết Case A — PCCC & Xây Dựng**

Dùng dữ liệu từ `ch5-casestudy-sources.md` phần Case A Goertek:
- Bài toán: review hồ sơ PCCC 200 trang, 3 kỹ sư, deadline 1 ngày
- Giải pháp: Claude Desktop + tải hồ sơ + bộ tiêu chuẩn QCVN trong NotebookLM
- Kết quả: thời gian review từ 3 ngày → 4 giờ, phát hiện 7 điểm không tuân thủ
- Bài học: cụ thể 3 điểm từ case này

- [ ] **Step 10.3: Viết Case B — Nghiên Cứu Khoa Học**

Dùng dữ liệu từ `ch5-casestudy-sources.md` + dataset thực tế:
- Bài toán: phân tích 200 phiếu khảo sát định lượng + 20 phỏng vấn
- Giải pháp: Claude đọc `survey_quantitative.csv` → tóm tắt pattern → gợi ý phân tích thống kê
- Kết quả: giảm 60% thời gian coding/analysis
- Bài học: 3 điểm

- [ ] **Step 10.4: Viết Case C — Quản Lý Dự Án**

Dùng dữ liệu từ notebook `624e3e2b`:
- Bài toán: PM quản lý 5 dự án đồng thời, báo cáo tuần tốn 2 giờ
- Giải pháp: Claude + template báo cáo + tổng hợp email/meeting notes
- Kết quả: báo cáo tuần từ 2 giờ → 20 phút
- Bài học: 3 điểm

- [ ] **Step 10.5: Viết phần Điểm Chung và THỬ NGAY**

Pattern chung từ 3 case:
1. Bắt đầu bằng bài toán cụ thể, không bắt đầu bằng công cụ
2. Luôn có template/checklist để tái sử dụng
3. Đo kết quả (giờ tiết kiệm) để thấy ROI rõ ràng
4. Kết hợp kiến thức chuyên môn với Claude — không thay thế chuyên môn

THỬ NGAY: "Viết mini case study của bạn":
1. Chọn 1 công việc lặp lại bạn đang làm
2. Thử dùng Claude giải quyết 1 lần
3. Đo thời gian trước/sau
4. Ghi lại 3 bài học

- [ ] **Step 10.6: Review Chương 5**

```
[ ] 3 case có đủ: bài toán, giải pháp, kết quả số, bài học
[ ] Kết quả có số liệu cụ thể (giờ, %, không mơ hồ)
[ ] Case B dùng dataset thực tế từ thư mục local
[ ] 4 điểm chung rút ra từ thực tế (không sáo rỗng)
[ ] Không có [TODO] còn sót
[ ] Độ dài 2000–2400 chữ (10-12 trang)
```

- [ ] **Step 10.7: Cập nhật PROGRESS.md**

---

## Task 11: Viết Phụ Lục — Prompt Templates & Checklist *(5–6 trang)*

**Files:**
- Create: `d:\Workspace\CES_GLOBAL\Notebooklm\ebook\phu-luc-prompt-templates.md`

- [ ] **Step 11.1: Tạo skeleton Phụ Lục**

```markdown
# Phụ Lục: Prompt Templates & Checklist

## Nhóm 1: Phân Tích Tài Liệu (5 prompts)
[TODO]

## Nhóm 2: Soạn Thảo Văn Bản (5 prompts)
[TODO]

## Nhóm 3: Nghiên Cứu & Tổng Hợp (5 prompts)
[TODO]

## Nhóm 4: Kiểm Tra & Review (5 prompts)
[TODO]

## Checklist Triển Khai Claude
[TODO]

## Tài Nguyên Tiếp Tục Học
[TODO]
```

- [ ] **Step 11.2: Viết 20 prompt templates**

Format mỗi prompt:
```markdown
### [Tên gợi nhớ]

**Dùng khi:** [mô tả tình huống]

**Prompt:**
```
[Nội dung prompt với placeholder [  ] rõ ràng]
```

**Ví dụ output mẫu:**
> [2-3 dòng ví dụ ngắn]
```

**Nhóm 1 — Phân tích tài liệu:**
1. Tóm tắt 5 điểm chính
2. Trích xuất thông số kỹ thuật
3. So sánh 2 tài liệu
4. Tìm điểm mâu thuẫn/thiếu sót
5. Tạo FAQ từ tài liệu

**Nhóm 2 — Soạn thảo:**
1. Viết email chuyên nghiệp
2. Soạn báo cáo từ ghi chú
3. Viết công văn hành chính
4. Tóm tắt cuộc họp
5. Tạo slide outline

**Nhóm 3 — Nghiên cứu:**
1. Review tài liệu theo tiêu chí
2. Tổng hợp nhiều nguồn
3. Phân tích dữ liệu CSV
4. Tạo bảng so sánh
5. Đặt câu hỏi nghiên cứu

**Nhóm 4 — Kiểm tra:**
1. Review văn bản theo checklist
2. Kiểm tra lỗi kỹ thuật
3. Đánh giá theo tiêu chuẩn
4. Phát hiện rủi ro
5. Xác nhận tính nhất quán

- [ ] **Step 11.3: Viết Checklist Triển Khai**

```markdown
## Checklist Triển Khai Claude — Bắt Đầu Trong 1 Tuần

### Ngày 1–2: Setup
- [ ] Tạo tài khoản Claude.ai
- [ ] Cài Claude Desktop (Windows/Mac)
- [ ] Thử 3 prompt đơn giản từ Nhóm 1

### Ngày 3–4: Thực Hành
- [ ] Upload 1 tài liệu công việc, đặt 5 câu hỏi
- [ ] Viết CLAUDE.md đầu tiên (dùng template Chương 3.3)
- [ ] Thử Workflow 1: Claude + NotebookLM

### Ngày 5–7: Mở Rộng
- [ ] Tạo 1 notebook NotebookLM cho chủ đề công việc
- [ ] Build 1 workflow phù hợp lĩnh vực của bạn
- [ ] Chia sẻ kết quả với đồng nghiệp
```

- [ ] **Step 11.4: Viết Tài Nguyên Tiếp Tục Học**

- Claude.ai — trang chủ
- NotebookLM — notebook.google.com
- Anthropic docs — docs.anthropic.com
- Cộng đồng Claude VN (nếu có)

- [ ] **Step 11.5: Review Phụ Lục**

```
[ ] Đúng 20 prompt (5×4 nhóm)
[ ] Mỗi prompt có placeholder rõ ràng [  ]
[ ] Mỗi prompt có ví dụ output mẫu
[ ] Checklist 3 giai đoạn đủ chi tiết
[ ] Không có [TODO] còn sót
[ ] Độ dài 1000–1200 chữ (5-6 trang)
```

- [ ] **Step 11.6: Cập nhật PROGRESS.md**

---

## Task 12: Review Tổng Thể và Assembly FULL-EBOOK.md

**Files:**
- Create: `d:\Workspace\CES_GLOBAL\Notebooklm\ebook\FULL-EBOOK.md`

- [ ] **Step 12.1: Kiểm tra tất cả TODO đã xóa hết**

```powershell
Select-String -Path "d:\Workspace\CES_GLOBAL\Notebooklm\ebook\*.md" -Pattern "\[TODO\]"
```

Expected: 0 matches. Nếu có, mở file và điền nội dung còn thiếu.

- [ ] **Step 12.2: Kiểm tra độ dài từng chương**

```powershell
Get-ChildItem "d:\Workspace\CES_GLOBAL\Notebooklm\ebook\chuong-*.md", "d:\Workspace\CES_GLOBAL\Notebooklm\ebook\phu-luc-*.md" | ForEach-Object {
    $words = (Get-Content $_.FullName | Measure-Object -Word).Words
    Write-Host "$($_.Name): $words words"
}
```

Expected ranges:
- chuong-0: 600–800 chữ
- chuong-1: 2000–2400 chữ
- chuong-2: 1600–2000 chữ
- chuong-3: 3000–3600 chữ
- chuong-4: 2400–3000 chữ
- chuong-5: 2000–2400 chữ
- phu-luc: 1000–1200 chữ
- **Tổng: 12600–15400 chữ (~63–77 trang A4)**

Nếu chương nào thiếu: bổ sung thêm ví dụ, mở rộng case study.

- [ ] **Step 12.3: Kiểm tra nhất quán xuyên suốt**

Tìm kiếm các thuật ngữ quan trọng xuất hiện nhất quán:
```powershell
Select-String -Path "d:\Workspace\CES_GLOBAL\Notebooklm\ebook\chuong-*.md" -Pattern "Think.Act.Observe" | Select-Object FileName, LineNumber
Select-String -Path "d:\Workspace\CES_GLOBAL\Notebooklm\ebook\chuong-*.md" -Pattern "CLAUDE\.md" | Select-Object FileName, LineNumber
```

Kiểm tra thủ công:
- Xưng hô "bạn/tôi" dùng nhất quán (không lẫn "người dùng", "học viên")
- Tên "Claude Desktop" viết hoa nhất quán
- Analogy "Nhân viên A/B" từ Ch.2 có được nhắc lại ở Ch.4, Ch.5 không?

- [ ] **Step 12.4: Assembly FULL-EBOOK.md**

```powershell
$files = @(
    "chuong-0-loi-mo-dau.md",
    "chuong-1-quick-win.md",
    "chuong-2-ai-agent-la-gi.md",
    "chuong-3-claude-cot-loi.md",
    "chuong-4-workflow-tu-dong.md",
    "chuong-5-case-studies.md",
    "phu-luc-prompt-templates.md"
)
$separator = "`n`n---`n`n"
$content = $files | ForEach-Object {
    Get-Content "d:\Workspace\CES_GLOBAL\Notebooklm\ebook\$_" -Raw
} | Join-String -Separator $separator
Set-Content "d:\Workspace\CES_GLOBAL\Notebooklm\ebook\FULL-EBOOK.md" -Value $content -Encoding UTF8
```

- [ ] **Step 12.5: Kiểm tra FULL-EBOOK.md**

```powershell
$totalWords = (Get-Content "d:\Workspace\CES_GLOBAL\Notebooklm\ebook\FULL-EBOOK.md" | Measure-Object -Word).Words
Write-Host "Tổng số chữ: $totalWords"
Write-Host "Ước tính số trang A4 (200 chữ/trang): $([math]::Round($totalWords/200))"
```

Expected: 12600–15400 chữ, 63–77 trang ước tính.

- [ ] **Step 12.6: Đánh dấu PROGRESS.md hoàn thành Giai Đoạn 2**

Cập nhật tất cả checkbox Giai Đoạn 2 thành `[x]`.

---

## Tóm Tắt Tiến Độ

| Task | Nội dung | Ước tính thời gian |
|---|---|---|
| Task 1 | Setup thư mục | 15 phút |
| Task 2 | Thu thập nguồn Ch.0+1 | 30 phút |
| Task 3 | Viết Chương 0 | 2 giờ |
| Task 4 | Viết Chương 1 | 4 giờ |
| Task 5 | Thu thập nguồn Ch.2+3 | 45 phút |
| Task 6 | Viết Chương 2 | 3 giờ |
| Task 7 | Viết Chương 3 | 5 giờ |
| Task 8 | Thu thập nguồn Ch.4+5 | 45 phút |
| Task 9 | Viết Chương 4 | 4 giờ |
| Task 10 | Viết Chương 5 | 3 giờ |
| Task 11 | Viết Phụ Lục | 2 giờ |
| Task 12 | Review + Assembly | 2 giờ |
| **Tổng** | | **~27 giờ** |
