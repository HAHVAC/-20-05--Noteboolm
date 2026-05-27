---
name: reference-notebooklm-setup
description: "Cấu hình kỹ thuật notebooklm-py trên Windows — CLI path, Python, notebook IDs"
metadata: 
  node_type: memory
  type: reference
  originSessionId: 94779b6e-fe81-4c14-a5c3-07ba622e3fcd
---

**CLI path:** `D:\Workspace\CES_GLOBAL\Notebooklm\Scripts\notebooklm.exe`
Không có trên PATH — luôn dùng full path.

**Python:** Dùng `py` launcher (không dùng `python` — Windows Store redirect). VD: `py -m pip install ...`

**Lọc warning:** Thêm `2>&1 | Select-String -NotMatch "platform independent"` vào mọi lệnh notebooklm để bỏ warning Python vô hại.

**Notebook IDs quan trọng (partial ID đủ dùng):**

| Partial ID | Notebook |
|---|---|
| `a13d33a5` | Ces-Claude |
| `ae8be087` | Tổng Quan Về NotebookLM |
| `97d7ed4b` | 01. CV PCCC FSP |
| `c2ce2d7e` | Biên bản nghiệm thu PCCC Goertek |
| `a9c623ea` | Agent Skills in VS Code |
| `874cffad` | [20-05] AI Agent nghiên cứu khoa học |
| `2a42eeff` | Claude Couse 2026 (100+ bài MD) |
| `35ac58c2` | Học Claude, buổi 1 |
| `fd40aaa1` | Danh Mục Kỹ Năng Claude Code 2026 |
| `7b0e17c7` | Agent Skills-Opencode |
| `a5dfd6a3` | Goertek (hồ sơ xây dựng) |
| `624e3e2b` | 02. Học tập AI Quản Lý Dự Án |

**Lưu ý:** Output lớn (>60KB) sẽ được system lưu vào temp file tại `C:\Users\PC\.claude\projects\...\tool-results\`. Đọc bằng `Get-Content ... -Encoding UTF8`.
