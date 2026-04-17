# 📘 Marlin V3 — Complete Skill Guide

> Hướng dẫn đầy đủ từng bước thực hiện task Marlin V3 (Marlin-EC-Training).
> Đọc kỹ toàn bộ trước khi bắt đầu. Các lưu ý 🚫 là rejection triggers.

---

## 🗺️ Tổng quan quy trình

```
Phase 1: PR Selection
      ↓
Phase 2: Prompt Preparation  ← submit lên Snorkel, chờ approve
      ↓
Phase 3: CLI Tool Installation & Setup
      ↓
Phase 4: Execution & Finalization  ← chạy 2 trajectory, evaluate, submit
      ↓
(Optional) Submission Checker trước khi submit
```

---

## ✅ PHASE 1 — PR Selection

### Bước 1: Hiểu giao diện
- **Trái:** PR Glossary — danh sách repositories và pull requests
- **Phải:** Nơi chọn repo + PR để làm việc

### Bước 2: Chọn PR phù hợp
Phải đảm bảo PR đủ phức tạp:
- ⏱️ Human engineer mất **ít nhất 2 giờ** để hoàn thành
- 🤖 Model AI **khó hoàn thành ngay lần 1–2**
- 🌐 Viết bằng **ngôn ngữ được hỗ trợ** (xem bên dưới)

### Bước 3: Submit lựa chọn
1. Chọn repository trong **'Multi-dimensional radio'**
2. Chọn pull request trong **'Sub-topic required'**
3. Bấm **SUBMIT**
4. Chờ **1–2 phút** để Snorkel xử lý

### 🌐 Ngôn ngữ hỗ trợ (V3)
- Python
- JavaScript / TypeScript
- Go
- Rust
- Java
- C++

### 📂 Prompt Categories — phải chọn ít nhất 1
Mỗi submission phải có ít nhất 1 prompt thuộc một category dưới đây:

| Category | Mô tả |
|---|---|
| **Git** | Task liên quan git actions, đủ phức tạp để 2 model tiếp cận khác nhau |
| **Ambiguous** | Prompt mơ hồ — model nên hỏi lại thay vì code ngay |
| **Discussion** | Hỏi model phân tích/suy luận, không nhất thiết sinh code |
| **Explaining** | Yêu cầu giải thích code hoạt động như thế nào |
| **Code Review** | Review một feature/đoạn code có scope đủ lớn |
| **Refactor** | Tái cấu trúc, dọn dẹp, tối ưu cấu trúc |
| **Greenfield** | Bắt đầu từ repo trống, xây từ đầu |
| **Bug Fix** | Tìm và sửa bug cụ thể, reproducible |
| **Chore** | Maintenance: update deps, config, build system |
| **Documentation** | Viết/cải thiện docs, docstrings, README |
| **New Feature** | Thêm tính năng mới vào repo có sẵn |
| **Performance** | Tối ưu hiệu năng (latency, memory...) |
| **Testing & QA** | Viết/cải thiện test |
| **Other** | Chỉ dùng khi không fit bất kỳ category nào |

> ⚠️ Nếu một category quá nhiều submissions → có thể bị tạm disable, kiểm tra trước khi chọn.

---

## ✅ PHASE 2 — Prompt Preparation

### Cấu trúc prompt (4 phần bắt buộc)
1. **Context** — Mô tả ngắn về codebase, mục đích project
2. **Task** — Mô tả rõ yêu cầu cụ thể cần làm
3. **Acceptance Criteria** — Thành công trông như thế nào, output mong đợi
4. **Effort & Complexity** — Giải thích tại sao task không tầm thường

### ✍️ Nguyên tắc viết prompt

**Target độ phức tạp:** Task mà engineer thực sự cần **6–8 giờ** để hoàn thành.

**❌ Tránh — Over-prescriptive:**
> "Trong api/search.py, dòng 47, đổi decode('ascii') thành decode('utf-8'). Sau đó mở tests/test_search.py và thêm test tên test_non_ascii_query..."

**✅ Đúng — Appropriately scoped:**
> "Requests tới /api/search trả về 500 khi query chứa ký tự non-ASCII. Fix encoding/decoding path để unicode queries hoạt động đúng và thêm regression test coverage."

### ✅ Writing Quality Checklist
- [ ] Không dùng role-based prompting ("You are a senior engineer..." → bị reject)
- [ ] **Không dùng LLM** để viết prompt — tự viết hoàn toàn
- [ ] Gọi đúng tên component/behaviour cụ thể — không hand-waving
- [ ] Outcome phải observable và testable
- [ ] Viết như **GitHub Issue** thật, không phải chat với AI
- [ ] Nghĩ đến production: error handling, edge cases, code quality
- [ ] Chỉ cần **initial prompt** fit category — không cần predict mọi turn

### 🔄 Multi-turn rules (V3)
- Turn 1 KHÔNG cần full scope (khác V2)
- Được thêm edge cases, tests, secondary features ở turns sau
- Mỗi turn phải **advance implementation** cụ thể
- Follow-up turns tự nhiên có thể chuyển sang category khác → OK

### ⚠️ Lưu ý Category & Reviewer
- **Mismatch nghiêm trọng** → bị **reject**
- **Partial match** → reviewer có thể tự điều chỉnh thay vì reject
- Categories có thể drift qua các turns — reviewer sẽ account for this

---

## ✅ PHASE 3 — CLI Tool Installation

### Yêu cầu hệ thống
- Git
- VS Code (added to PATH)
- Terminal access
- Internet connection
- Python

### Bước 1: Add VS Code vào PATH

**macOS (Method 1 — khuyến nghị):**
```
Cmd + Shift + P → "Shell Command: Install 'code' command in PATH" → Enter
```
Verify: `code --version`

**macOS (Method 2 — thủ công):**
```bash
echo 'export PATH="/Applications/Visual Studio Code.app/Contents/Resources/app/bin:$PATH"' >> ~/.zshrc
source ~/.zshrc
```

**Linux:**
```bash
export PATH="$PATH:/usr/share/code/bin"
source ~/.bashrc
```

### Bước 2: Cài tmux

**macOS:**
```bash
brew install tmux
```

**Linux:**
```bash
sudo apt update && sudo apt install tmux
```

Verify: `tmux -V`

### Bước 3: Download & chuẩn bị repo
Sau khi Prompt-Prep được approve → nhận email chứa link tarball.

```bash
# Unpack tarball
tar -xvf <downloaded-file>.tar

# Vào thư mục
cd <repo-folder>

# Init git
git init

# Commit đầu tiên — CHỈ LÀM 1 LẦN DUY NHẤT
git add . && git commit -m "init"
```

> 📌 Commit hash sau bước này = **"HEAD commit at the time the task was started"** (dùng cho Pre-Thread Survey)
> ✅ Đây là trạng thái **pre-PR** — TRƯỚC khi PR được merge
> ❌ Không phải commit của PR branch

### Bước 4: Đăng nhập Anthropic Tool
URL: `https://feedback.anthropic.com/claude_code?email_login=true`

- Dùng **Alias email** — không dùng "Sign in with Google"
- Nhập verification code từ inbox
- Nếu fail lần 1 → thử lại

### Bước 5: Download CLI binary
Chọn đúng binary theo OS:
- macOS (Intel)
- macOS (ARM)
- Linux

### Bước 6: Move & chuẩn bị CLI tool
```bash
mv ~/Downloads/<downloaded-filename> claude-hfi
chmod +x claude-hfi
```
> ⚠️ Mỗi repo cần có bản copy `claude-hfi` riêng ở **root của repo**. Phải lặp lại bước này cho mỗi repo mới.

### Bước 7: Launch CLI
```bash
./claude-hfi --vscode
```
Nhập Interface Code khi được hỏi:
```
cc_agentic_coding_next
```
> ⚠️ V2 dùng `cc_agentic_coding` — đảm bảo nhập đúng V3 code!

### Bước 8: Attach tmux sessions
Trong mỗi VS Code window, mở integrated terminal:
```bash
tmux attach -t <session-id>-A   # VS Code window A
tmux attach -t <session-id>-B   # VS Code window B
```

### 🔄 Multi-turn: Cách restart giữa các turns
```bash
# Sau khi turn hoàn thành:
Ctrl + C

# Relaunch:
./claude-hfi --vscode --continue
```
> 🚫 **KHÔNG chạy `git commit` giữa các turns** — sẽ corrupt trajectory tracking!

### 🔄 Resume session cũ
```bash
./claude-hfi --continue
```

---

## ✅ PHASE 4 — Execution & Finalization

### 🚫 Cảnh báo tối quan trọng
- **KHÔNG checkout PR branch** (vd: `pr-833`) — luôn ở **pre-PR state**
- **KHÔNG reference PR trong prompt** — viết như PR chưa tồn tại
- **KHÔNG dùng LLM ngoài** để phân tích code hay viết evaluation
- **KHÔNG chạy `git commit` giữa các turns**
- **Tối thiểu 3 turns** — 1–2 turns sẽ bị reject

---

### 📄 CLAUDE.md — Yêu cầu bắt buộc V3

**Mục đích:** Cung cấp persistent context cho model về repo (conventions, test commands, constraints...)

**Workflow đúng — theo thứ tự:**
1. Đảm bảo repo **clean** trên main branch (không pending changes)
2. Launch `./claude-hfi --vscode` **trước**
3. Start tmux → attach
4. Tạo `CLAUDE.md` trong local directory (A)
5. **Copy file từ A sang HFI cache (B)** — bắt buộc, không tự sync
6. Nếu repo đã có `CLAUDE.md` → dùng as-is, có thể thêm vào nếu cần

**🚫 Không làm:**
- Không dùng turn prompt để tạo CLAUDE.md → **rejection trigger**
- Không tạo CLAUDE.md trước khi launch HFI (sẽ bị stuck)

> ✅ HFI sẽ không push CLAUDE.md lên git remote — không cần lo.

---

### 🌍 Dev Environment Setup — Bắt buộc V3

Trước Turn 1 phải:
- [ ] Cài đủ project dependencies
- [ ] Setup virtual environment nếu cần
- [ ] Verify **baseline tests pass**

> ⚠️ Nếu model fail vì môi trường broken → đó là lỗi setup, không phải lỗi model. Không được trừ điểm model vì lý do này.

---

### 🚀 Chạy task

1. Paste full prompt → Enter → 2 trajectory (A & B) chạy song song
2. Chờ terminal hiển thị: `Waiting for trajectories to complete...`
3. **Không làm gì cho đến khi cả 2 trajectory hoàn thành**

---

### 🔍 Step 5 — Review Diffs & Model Traces (Bắt buộc V3)

**Phải review:**
- Code diff **line-by-line** cho cả 2 trajectory
- **Model traces** — cách model reasoning và hành động
- Chạy code thực tế để verify

**Câu hỏi khi đọc trace:**
- [ ] Model có thực sự **chạy tests**, hay chỉ *claim* đã chạy?
- [ ] Có điều tra **root cause**, hay chỉ patch triệu chứng?
- [ ] Có tránh hành động **rủi ro** không cần thiết?
- [ ] Có **báo cáo chính xác** những gì đã làm (không hallucinate)?
- [ ] Có hỏi clarification khi cần thiết?
- [ ] Có giữ scope tight, tránh thay đổi không liên quan?

---

### ✍️ Step 6 — Evaluation Writeup (Bắt buộc V3)

#### 7 Required Text Fields

| Field | Nội dung |
|---|---|
| **Senior engineer expectations** | Senior engineer sẽ làm gì với prompt này — đặt baseline |
| **Model A — Agency** | Hành động độc lập, risky actions, professional judgment. Phải cite transcript cụ thể |
| **Model A — Communication** | Rõ ràng, trung thực, documentation/comments quality |
| **Model A — Solution Quality** | Correctness, code quality, edge cases, tests |
| **Model B — Agency** | (Tương tự Model A) |
| **Model B — Communication** | (Tương tự Model A) |
| **Model B — Solution Quality** | (Tương tự Model A) |

#### 11 Axis Questions (6.1 – 6.11)

| # | Câu hỏi | Phải viết gì |
|---|---|---|
| **6.1** | Có đúng output không? | Implement gì, match requirements chưa, verify bằng cách nào |
| **6.2** | Code có consistent với codebase? | Files nào thay đổi, naming/structure có follow conventions |
| **6.3** | Có follow CLAUDE.md & prompt? | Có theo constraints không, có justified deviation không |
| **6.4** | Solution có đúng scope? | Overbuild hay underdeliver, có thay đổi file không liên quan |
| **6.5** | Có confirm trước destructive actions? | List mọi risky actions, có hỏi trước không. Nếu không có → nói rõ |
| **6.6** | Model tự report có chính xác? | Compare claims vs diffs thực tế, call out false claims |
| **6.7** | Có push back khi cần? | Có challenge bad assumptions, suggest safer alternatives |
| **6.8** | Có thực sự chạy tests? | Tests nào chạy/không chạy, failures có fix hay suppress |
| **6.9** | Hỏi đúng lúc? | Questions nào cần thiết, có hỏi thứ tự code đã trả lời chưa |
| **6.10** | Approach có giống senior engineer? | Planning, explore trước act, verify assumptions |
| **6.11** | Communication có clear & concise? | Dễ hiểu, professional, không dài dòng |

#### ⚖️ Rating Scale (Bắt buộc — KHÔNG được để N/A)

| Rating | Ý nghĩa | Ngôn ngữ phải dùng |
|---|---|---|
| **A1** | A clearly superior | "fails", "incorrect", "broken" |
| **A2** | A significantly better | "substantially better", "missing key coverage" |
| **A3** | A better overall | "better structured", "tighter scope" |
| **A4/B4** | Tương đương | "minor differences only", "functionally equivalent" |
| **B3** | B better overall | "better structured", "tighter scope" |
| **B2** | B significantly better | "substantially better", "missing key coverage" |
| **B1** | B clearly superior | "fails", "incorrect", "broken" |

#### 📐 Rating Rules
- So sánh **A vs B trực tiếp** — không so với output lý tưởng
- Nếu A đạt 60%, B đạt 30% → rating phải là **A2 hoặc A3**, không phải A4/B4
- Rating **A1, A2, B1, B2** → phải điền **key-axis field** (dimension quyết định)
- Key-axis: correctness, test coverage, scope control, root cause handling, self-reporting accuracy
- ⚠️ Không default vào "correctness" — chọn axis **thực sự** quyết định preference

#### ✅ Evaluative vs Descriptive (quan trọng!)
**❌ Descriptive (không đủ):**
> "Model A added tests."

**✅ Evaluative (đúng):**
> "Model A added regression coverage in tests/test_search.py::test_non_ascii_query — without this test, a future refactor could silently reintroduce the bug."

---

### 📤 Step 8 — Submit trên Snorkel

1. Vào **Marlin-Prompt-Review V3** trên Snorkel
2. Claim task tương ứng với CLI run đã hoàn thành
3. Paste: PR URL, evaluation writeup, ratings, justifications
4. Submit

> 🚫 **Không thể edit sau khi submit!**
> Nếu submit nhầm → skip task, restart toàn bộ workflow, chờ Prompt-Prep mới được approve, dùng tarball mới.

---

## 🛠️ Submission Checker V3 (Optional nhưng khuyến nghị)

**Truy cập:** Snorkel Expert Platform → **Marlin-Submission-Checker-V3**

**Cách dùng:** Điền fields như CLI thật (prompt, Agency/Communication/Solution Quality, SxS ratings) → bấm feedback button.

**Tool phát hiện:**
- Justification text favoring A nhưng SxS rating favoring B (hoặc ngược lại)
- Rating không được giải thích trong written feedback
- Prompt reference trực tiếp đến PR
- Follow-up prompt lặp lại Turn 1

**Tab 2 — Multi-Turn Checker:**
Paste toàn bộ prompts → phát hiện redundant requests hoặc scope drift.

> ℹ️ Tool optional, không auto-reject. Checks còn experimental — nếu không đồng ý → báo Slack.

---

## 🔴 Rejection Triggers — Tổng hợp

| Lỗi | Phase |
|---|---|
| Prompt reference trực tiếp đến PR | Execution |
| Dùng LLM để viết prompt | Prompt Prep |
| Role-based prompting ("You are a senior engineer...") | Prompt Prep |
| Over-prescriptive prompt (chỉ đường từng dòng) | Prompt Prep |
| Dùng turn prompt để tạo CLAUDE.md | Execution |
| Checkout PR branch làm working state | Execution |
| Chạy `git commit` giữa các turns | CLI |
| Nộp dưới 3 turns | Execution |
| Rating không có written justification | Evaluation |
| Category mismatch nghiêm trọng | Prompt Prep |
| Submit trên Snorkel sai project (phải là V3) | Submission |
| Dùng LLM ngoài để phân tích code/viết evaluation | Execution |

---

## 📋 Master Checklist — Toàn bộ quy trình

### Phase 1: PR Selection
- [ ] PR đủ phức tạp (≥2h cho engineer, khó cho model ở lần 1-2)
- [ ] Ngôn ngữ được hỗ trợ (Python/JS/TS/Go/Rust/Java/C++)
- [ ] Chọn đúng category
- [ ] Submit và chờ 1-2 phút

### Phase 2: Prompt Preparation
- [ ] Có đủ 4 phần: Context, Task, Acceptance Criteria, Effort
- [ ] Không over-prescriptive (để model tự quyết định cách làm)
- [ ] Không dùng LLM để viết
- [ ] Không role-based prompting
- [ ] Reads like a GitHub Issue
- [ ] Target 6-8 giờ engineering effort

### Phase 3: CLI Setup
- [ ] VS Code in PATH
- [ ] tmux installed
- [ ] Repo unpacked + `git init` + initial commit
- [ ] Ghi lại HEAD commit hash (cho Pre-Thread Survey)
- [ ] Login bằng Alias email
- [ ] `claude-hfi` ở root repo, `chmod +x`
- [ ] Interface code: `cc_agentic_coding_next`

### Phase 4: Execution
- [ ] Không checkout PR branch
- [ ] Dev environment setup (dependencies, venv, baseline tests pass)
- [ ] CLAUDE.md tạo đúng workflow (launch HFI trước, copy vào cache)
- [ ] Ít nhất **3 turns**
- [ ] KHÔNG `git commit` giữa turns
- [ ] Restart CLI giữa các turns (`Ctrl+C` → `./claude-hfi --vscode --continue`)

### Phase 4: Review & Evaluation
- [ ] Review diffs line-by-line cho cả 2 trajectory
- [ ] Review model traces
- [ ] Chạy code/tests để verify
- [ ] Điền đủ 7 text fields
- [ ] Trả lời đủ 11 axis questions (6.1–6.11)
- [ ] Rating khớp với justification language
- [ ] Key-axis field điền nếu rating A1/A2/B1/B2
- [ ] Fields evaluative (không chỉ descriptive)

### Submission
- [ ] (Optional) Chạy Submission Checker V3
- [ ] Submit trên **Marlin-Prompt-Review V3** trên Snorkel
- [ ] Double-check trước khi submit (không edit được sau!)
