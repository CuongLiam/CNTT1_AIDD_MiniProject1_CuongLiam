# Nhật ký Mini project 1

Đề đã chọn (`library`, `expenses` hoặc `room-booking`): library
Bản Antigravity: Antigravity IDE
Mô hình agent đã dùng: Gemini Hydrogen
Preset quyền (Settings > General > Global Permissions > Permission preset): Request Review
Hết hạn mức (nếu có, ghi từ lượt nào, phần nào tự làm): Không

## 1. Nhật ký làm việc với agent (AI-2)

| Lượt | Bước | Mình gửi gì (tóm tắt) | Agent đáp: hỏi gì, đề xuất gì, làm gì | Quyết định chốt |
|---|---|---|---|---|
| 1 | Brainstorm | Gửi lời giao mở hỏi đáp nguyên văn | Đọc `AGENTS.md`, `docs/contract.md`, `data/`; hỏi: chị Ngọc cần tìm sách theo tên, tác giả hay chủ đề? | Tìm theo tên sách hoặc tác giả |
| 2 | Brainstorm | Trả lời theo tin nhắn chị Ngọc về gõ không dấu, chữ thường | Hỏi: khi tìm có bỏ dấu tiếng Việt, không phân biệt hoa thường và bỏ khoảng trắng thừa không? | Tìm không dấu, không phân biệt hoa thường |
| 3 | Brainstorm | Trả lời theo tin nhắn chị Ngọc về hiện số bản còn và không phân trang | Hỏi: kết quả tìm in dạng gì và nếu không có sách khớp thì in gì? | In giống `books`; không khớp in `Không tìm thấy sách nào` |
| 4 | Brainstorm | Xác nhận thiết kế, yêu cầu ghi spec | Ghi `docs/specs/library.md` với 14 tiêu chí và dừng lại. | Chốt lệnh `search <từ khóa>` và spec |
| 5 | Plan | Gửi lời giao lập plan nguyên văn | Đọc spec, hợp đồng, `AGENTS.md`; ghi `docs/plans/library.md` gồm 4 task. | Chốt plan 4 task theo đúng thứ tự phụ thuộc |
| 6 | Task 1 | Giao làm Task 1 trong `docs/plans/library.md` | Tạo `src/library.js` (`availableCopies`, `listBooks`) và nối `books` vào `src/app.js`; chạy `try.js books` đạt 8/8. | Giữ Task 1 |
| 7 | Task 2 | Giao làm Task 2 trong `docs/plans/library.md` | Thêm `borrowBook` vào `src/library.js` và nối `borrow` vào `src/app.js`; chạy 5 lệnh `try.js borrow` đạt 5/5. | Giữ Task 2 |
| 8 | Task 3 | Giao làm Task 3 trong `docs/plans/library.md` | Thêm `returnLoan`, `listOverdue` vào `src/library.js` và nối vào `src/app.js`; `npm test` đạt 18/18. | Giữ Task 3 |
| 9 | Task 4 | Giao làm Task 4 trong `docs/plans/library.md` | Thêm `foldText`, `searchBooks` vào `src/library.js`, nối `search` vào `src/app.js`, cập nhật `AGENTS.md`; `npm test` 18/18. | Giữ Task 4 |

## 2. Duyệt spec và plan (AI-0)

| STT | Tài liệu | Chỗ | Quyết định | Lý do |
|---|---|---|---|---|
| 1 | Spec | Tiêu chí 1–10 (4 lệnh hợp đồng) | Giữ | Khớp từng chữ với `docs/contract.md` và dữ liệu `data/`. |
| 2 | Spec | Tiêu chí 11–14 (lệnh `search`) | Giữ | Bao phủ đủ tìm theo tên, tác giả, không thấy, và thiếu từ khóa (mã 1). |
| 3 | Plan | Thứ tự phụ thuộc Task 1 → Task 4 | Giữ | Task 1 tạo `availableCopies` trước khi Task 2 và Task 4 dùng. |
| 4 | Plan | Các bước kiểm `Run:` và không có `git commit` | Giữ | Đúng `AGENTS.md` (agent không tự commit) và mỗi task đều kiểm được. |

## 3. Kiểm từng task (AI-0)

| Task | Commit | Ai làm | Lệnh kiểm đã chạy | Kết quả | Quyết định | Ghi chú |
|---|---|---|---|---|---|---|
| Task 1 | `eb0df6f` | Agent | `node scripts/try.js books` | 8 dòng S01–S08, mã thoát 0 | Giữ | Đúng thứ tự `books.json` và số bản còn |
| Task 2 | `37bd13a` | Agent | `node scripts/try.js borrow S03 BD05` | Tạo `PM010`, 4 ca lỗi đúng thứ tự | Giữ | Dữ liệu thật `data/` không đổi |
| Task 3 | `79932ef` | Agent | `npm test` | 18/18 ca hợp đồng qua | Giữ | Tính đúng số ngày trễ và sắp xếp |
| Task 4 | `0919004` | Agent | `node scripts/try.js search mang && npm test` | Tìm không dấu đúng, 18/18 qua | Giữ | Cập nhật `AGENTS.md` lệnh `search` |

## 4. Yêu cầu đã gửi

### Lượt 1
Mình muốn hỏi đáp trước khi làm, chưa viết code. Repo đã có hợp đồng 4 lệnh trong docs/contract.md (giữ nguyên, không đổi) và file quy ước AGENTS.md. Yêu cầu của chị Ngọc: "Thư viện câu lạc bộ đang ghi mượn trả bằng sổ tay, cuối tuần chị dò sổ mới biết ai giữ sách quá hạn. Em làm giúp chị chương trình mượn, trả sách theo quy định của câu lạc bộ. À, các bạn hay nhắn hỏi thư viện có sách về chủ đề này chủ đề kia không, chị toàn phải mở sổ dò từng dòng."
Hãy đọc dự án rồi hỏi mình từng câu một về phần chưa rõ, mỗi câu kèm vài phương án và phương án bạn khuyên. Dừng lại chờ mình trả lời; mình trả lời ngắn.
Khi đã đủ, nêu các cách làm kèm đề xuất để mình chọn, rồi trình bày lại thiết kế; cuối phần trình bày hỏi "Điều gì sai hoặc còn thiếu?".
Chỉ khi mình xác nhận mới ghi spec vào docs/specs/library.md. Dưới tiêu đề ghi một dòng "Người duyệt: (chờ) · Trạng thái: chờ duyệt". Ba mục: User story ("Là ..., mình muốn ..., để ..."); Tiêu chí chấp nhận (đánh số; mỗi tiêu chí ghi lệnh node scripts/try.js trong dấu backtick → kết quả in ra đúng từng chữ trong dấu backtick → mã thoát; có cả trường hợp lỗi); Ngoài phạm vi.
Không sửa tệp nào khác, không commit. Ghi spec xong thì dừng, chưa lập plan.

### Lượt 2
Chị Ngọc: Các bạn hỏi kiểu "có sách nào về mạng không", "có sách của thầy Hùng không". Chị cần gõ một chữ là ra.

### Lượt 3
Chị Ngọc: Nhiều bạn gõ không dấu, gõ chữ thường. Ra sách nào thì cho chị biết luôn còn bản không, không cần phân trang hay sắp xếp.

### Lượt 4
Đúng rồi, không thiếu gì. Ghi spec vào docs/specs/library.md.

### Lượt 5
Lập plan cho spec đã duyệt docs/specs/library.md (mình đã sửa trực tiếp trong tệp và đã commit). Đọc lại spec, docs/contract.md và AGENTS.md rồi lưu plan vào docs/plans/library.md.
Đầu plan ghi một dòng **Spec:** `docs/specs/library.md`. Chia thành các task nhỏ, mỗi task có tiêu đề "### Task N: tên", mục **Files:** (Create hoặc Modify từng tệp), mục **Interfaces:** (Consumes chỉ nhắc task đứng trước; Produces), rồi các bước. Task nào cũng có dòng Run: với lệnh trong dấu backtick và dòng Expected: với kết quả cụ thể; không viết "chạy ổn", "đảm bảo...". Mỗi tiêu chí của spec phải có lệnh kiểm ở một task nào đó. Bước cuối của mỗi task là dừng để mình đọc diff, không có bước commit.
Không viết mã, không sửa tệp nào khác, không commit. Viết plan xong thì dừng, chưa làm theo plan.

### Lượt 6
Làm Task 1 trong plan docs/plans/library.md. Chỉ làm đúng task này, chạy các lệnh kiểm (Run) của task và báo kết quả. Không sửa data/, không commit.

### Lượt 7
Làm Task 2 trong plan docs/plans/library.md. Chỉ làm đúng task này, chạy các lệnh kiểm (Run) của task và báo kết quả. Không sửa data/, không commit.

### Lượt 8
Làm Task 3 trong plan docs/plans/library.md. Chỉ làm đúng task này, chạy các lệnh kiểm (Run) của task và báo kết quả. Không sửa data/, không commit.

### Lượt 9
Làm Task 4 trong plan docs/plans/library.md. Chỉ làm đúng task này, chạy các lệnh kiểm (Run) của task và báo kết quả. Không sửa data/, không commit.
