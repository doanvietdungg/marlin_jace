# MARLIN PROJECT GUIDELINE

---

## Cấu Trúc Dự Án

| Step | Mô tả |
|------|-------|
| Step 1 | Assessment |
| Step 2 | Repository & Pull Request Selection |
| Step 3 | Prompt Preparation |
| Step 4 | Execution & Finalization |

---

## Step 1 — Assessment

Bước này đánh giá khả năng xem xét và phê bình các thay đổi trong mã Python của Dev.

Dev sẽ được cung cấp một kho lưu trữ và một tập hợp các thay đổi được tạo ra bởi một mô hình. Nhiệm vụ của dev là đánh giá xem những thay đổi đó có chính xác, không đầy đủ hay có sai sót hay không, và giải thích rõ ràng lý do.

> Chú trọng đến từng chi tiết và những giải thích kỹ thuật rõ ràng — chứ không phải những câu trả lời chung chung hay sự phụ thuộc quá mức vào các công cụ tự động.

### Video hướng dẫn
https://www.loom.com/share/a212b65a295c4593bad11ac8bb94055e

### Các Field Cần Điền

Dev cần review code của agent để hoàn thành câu trả lời vào các field sau:

**Model Mistakes**
List the mistakes you found in the model's response, that would be blockers from merging the resulting code in a pull request. Mistakes can include anything from code mistakes, logical errors, missing features, or misinterpretations of the prompt's requirements. Format your response as a bullet pointed list.

- 
- 

**What Was Good?**
Describe what you think was good about the model's response.

- 
- 

**Minor Mistakes**
Describe any smaller, non-blocking issues that you found in the model's response.

- 
- 

**Next Turn's Prompt**
Assume the previous prompt and model response was the first turn in a chat interaction with a model. How would you write the next prompt to encourage the model to complete and missing objects from the prompt and fix any errors you identified above?

- 

---

## Step 2 — Repository & Pull Request Selection

### Video hướng dẫn
https://www.loom.com/share/a212b65a295c4593bad11ac8bb94055e

---

## Step 3 — Prompt Preparation

### Video hướng dẫn
https://www.loom.com/share/2280f00825ec460e836575df2544aeb2

---

### What You Need to Prepare

#### 1. Repository and Pull Request Context

Provide the background needed to understand the task. Explain what the repository does, what the selected pull request is intended to change or fix, and why that change is necessary. This should be written clearly enough that someone unfamiliar with the codebase can understand the purpose and intent of the work. Focus on behavior and impact rather than implementation history.

**Hướng dẫn chi tiết:**

Cung cấp thông tin nền cần thiết để hiểu tác vụ.

Giải thích repository làm gì, pull request được chọn dự định thay đổi hoặc sửa gì, và tại sao thay đổi đó là cần thiết. Nội dung này phải được viết đủ rõ ràng để người không quen với codebase có thể hiểu mục đích và ý định của công việc.

Tập trung vào hành vi và tác động thay vì lịch sử triển khai.

---

#### 2. Task Approach

Describe how the change should be implemented and how correctness will be evaluated. Explain the current behavior and how it should differ after the change. Identify the files, functions, or components involved, and note any dependencies or interactions that may be affected. Call out relevant edge cases explicitly. These should be concrete and verifiable, not hypothetical. If tests need to be added or updated, describe what they should cover and how they validate the expected behavior. Define acceptance criteria that clearly indicate when the task should be considered complete.

**Hướng dẫn chi tiết:**

Mô tả cách thay đổi nên được triển khai và cách đánh giá tính đúng đắn.

- Giải thích hành vi hiện tại và cách nó nên khác sau khi thay đổi.
- Xác định các file, hàm hoặc component liên quan, và lưu ý các dependency hoặc tương tác có thể bị ảnh hưởng.
- Nêu rõ các edge case liên quan một cách cụ thể. Chúng phải cụ thể và có thể xác minh, không phải giả thuyết.
- Nếu cần thêm hoặc cập nhật test, mô tả chúng nên bao gồm gì và cách chúng xác nhận hành vi mong đợi.
- Xác định tiêu chí chấp nhận để chỉ rõ khi nào tác vụ được coi là hoàn thành.

---

#### 3. Prompt Definition

Write the prompt that will be used during execution. The prompt must be self-contained and describe exactly what the model is expected to do. Instructions should be clear, objective, and structured. Avoid conversational language and do not use role-based prompting. Someone reading the prompt alone should be able to understand the task without additional context.

**Hướng dẫn chi tiết:**

Viết prompt sẽ được sử dụng trong quá trình thực thi.

Prompt phải độc lập và mô tả chính xác những gì mô hình được kỳ vọng làm. Hướng dẫn phải rõ ràng, khách quan và có cấu trúc. Tránh ngôn ngữ hội thoại và không sử dụng role-based prompting.

Người chỉ đọc prompt phải có thể hiểu tác vụ mà không cần thêm bối cảnh.

> 🚫 **Không sử dụng role-based prompting.** Tránh các cụm từ như "Bạn là một kỹ sư phần mềm cấp cao..." hoặc "Hãy đóng vai là một nhà phát triển chuyên gia...". Viết hướng dẫn trực tiếp, rõ ràng mô tả chính xác những gì cần làm.

> 🚫 **Không sử dụng LLMs.** Tránh sử dụng bất kỳ LLM nào trong quá trình tạo prompt hoặc ở bất kỳ giai đoạn nào nói chung.

> 🚫 **Không tham chiếu PR trong prompt.** Bạn cần tưởng tượng mình là nhà phát triển đã xây dựng PR này ban đầu. Bạn không thể tham chiếu PR đã tồn tại để giải thích cách xây dựng nó — hãy viết hướng dẫn như thể PR chưa tồn tại.

**✅ Ví dụ về Prompt Tốt:**

```
Update Gaphor's property editor to clearly separate model-level and
diagram-level behavior for UML Dependency elements. Add a dedicated
property page for Dependency model objects that shows Source and
Target when selected from the model tree. Refactor the existing
Dependency diagram item editor into a separate item-specific page with
updated identifiers. Add support for the UML isFinalSpecialization
attribute on classifiers and expose it through a toggle in the
classifier property editor using proper transaction handling. Update
the GTK UI definitions where needed and add unit tests to verify both
Dependency property visibility and classifier specialization updates.
The changes should follow the UML specification and leave the code
production ready.
```

**Tại sao điều này hiệu quả:**

- **Đặt tên chính xác các component và hành vi.** Không mơ hồ — bạn biết chính xác khu vực UI, đối tượng model và thuộc tính nào liên quan.
- **Kết quả có thể thực sự xác minh.** Hiển thị thuộc tính, toggle, các editor được tái cấu trúc, unit test — tất cả đều có thể quan sát và kiểm tra.
- **Đọc như một GitHub issue thực sự.** Đây là cách các kỹ sư mô tả công việc với nhau, không phải cách ai đó nhờ ChatGPT giúp.
- **Nghĩ đến production.** Xử lý transaction, tuân thủ spec và "production ready" báo hiệu rằng các corner case và chất lượng code quan trọng.
- **Nghe như một người viết.** Ngôn ngữ chuyên ngành, không có phần mở đầu "Hãy đóng vai...", không có cụm từ chung chung.

---

#### 4. Effort and Complexity

Briefly describe the level of engineering effort required. Explain why the pull request is non-trivial. This may include the number of files involved, the complexity of the logic, interactions between components, or the need to handle edge cases carefully. The goal is to demonstrate that the task requires real analysis and deliberate engineering decisions.

**Hướng dẫn chi tiết:**

Mô tả ngắn gọn mức độ nỗ lực kỹ thuật cần thiết.

Giải thích tại sao pull request không tầm thường. Điều này có thể bao gồm số lượng file liên quan, độ phức tạp của logic, các tương tác giữa các component, hoặc sự cần thiết phải xử lý cẩn thận các edge case.

Mục tiêu là chứng minh rằng tác vụ yêu cầu phân tích thực sự và các quyết định kỹ thuật có chủ ý.

---

### Các Danh Mục Prompt

Mọi bài nộp đều phải thuộc một trong các danh mục prompt được định nghĩa sẵn. Hãy chọn danh mục phù hợp nhất với prompt ban đầu của bạn, người đánh giá sẽ xác minh điều này.

| Category | Mô tả |
|----------|-------|
| **Git** | Các tác vụ liên quan đến hành động git |
| **Ambiguous** | Các tác vụ mà phản hồi lý tưởng là yêu cầu làm rõ thay vì tạo code ngay lập tức. |
| **Discussion** | Một hoặc nhiều prompt sử dụng Claude Code để trả lời câu hỏi mà không tạo ra code. Các câu hỏi khó có chất lượng phản hồi biến động đáng kể. |
| **Explaining** | Một hoặc nhiều prompt yêu cầu mô hình giải thích cách code hoạt động, đi qua một codebase, hoặc thực hiện thay đổi và mô tả rõ những gì đã làm và tại sao. |
| **Code Review** | Một hoặc nhiều prompt yêu cầu đánh giá code. Phạm vi phải có ý nghĩa, thường thì đánh giá một bộ tính năng là mức phù hợp. |
| **Refactor** | Một hoặc nhiều prompt liên quan đến việc tái cấu trúc một phần của codebase, dọn dẹp, hợp nhất logic, cải thiện khả năng đọc mà không thay đổi hành vi. |
| **Greenfield** | Tác vụ bắt đầu từ một repository rỗng, xây dựng mọi thứ từ đầu. |
| **Bug Fix** | Một hoặc nhiều prompt yêu cầu mô hình xác định và sửa một lỗi cụ thể, cụ thể và có thể tái hiện. |
| **Chore** | Công việc bảo trì không thay đổi hành vi bên ngoài, cập nhật dependency, thay đổi cấu hình, sửa build system. |
| **Documentation** | Một hoặc nhiều prompt yêu cầu mô hình viết, cập nhật hoặc cải thiện tài liệu, comment nội tuyến, docstrings, READMEs, tài liệu API. |
| **New Feature** | Một hoặc nhiều prompt yêu cầu mô hình thêm chức năng hoàn toàn mới vào một repository hiện có. |
| **Performance** | Một hoặc nhiều prompt yêu cầu mô hình cải thiện hiệu suất — giảm độ trễ, sử dụng bộ nhớ, hoặc chi phí tính toán, với điều kiện thành công rõ ràng. |
| **Testing and QA** | Một hoặc nhiều prompt yêu cầu mô hình viết, cải thiện hoặc mở rộng các bài test. Khác với Code Review — điều này liên quan đến việc triển khai thay đổi test, không phải đề xuất chúng. |
| **Other** | Chỉ sử dụng khi tác vụ thực sự không phù hợp với bất kỳ danh mục nào ở trên. |

---

### Triển Khai Theo Giai Đoạn (V3)

> 🆕 **V3 thay thế V2 về điểm này.** Prompt ban đầu không còn bắt buộc phải bao gồm toàn bộ phạm vi của PR.

**Quy tắc áp dụng bất kể phiên bản nào:**

- Phạm vi prompt của bạn phải nhất quán — hãy nghĩ đó như một PR giả định. Mọi thứ được yêu cầu đều có thể hợp lý thuộc về một PR duy nhất.
- Bạn có thể thêm yêu cầu ngoài PR thực, miễn là chúng liên quan.
- Bạn không được yêu cầu các tính năng hoàn toàn không liên quan đến repository hoặc phạm vi PR đã chọn.
- Đối với bài nộp Greenfield, bạn không thể sử dụng PR nào cả.
- Đối với các danh mục khác, bạn có thể thêm những gì phù hợp với danh mục được mô tả trên trang PR Selection.

### Mục Đích Của PR Khi Viết Prompt

Mục tiêu chính là cung cấp một prompt thách thức trong bối cảnh thực tế. Sự tồn tại của PR là một công cụ hỗ trợ, không phải mục tiêu.

PR tồn tại vì ba lý do:
- **Rào cản sáng tạo** — Giúp vượt qua thách thức phải nghĩ ra một prompt độc đáo và thách thức từ đầu.
- **Đa dạng prompt** — Giúp giữ cho các prompt đa dạng để không phải mọi bài nộp đều yêu cầu cùng một thứ.
- **Trạng thái repo lịch sử** — Cho phép làm việc với trạng thái lịch sử của một repo, cho chúng ta nhiều lựa chọn hơn để xây dựng code.

> Phạm vi prompt của bạn không cần phải khớp chính xác với phạm vi PR. Quan trọng hơn là viết một prompt đủ thách thức về mặt kỹ thuật để mô hình thất bại do độ phức tạp kỹ thuật — không phải vì bạn giấu yêu cầu.

> Trong V3, có thể chấp nhận giới thiệu các chức năng liên quan còn lại (edge case còn thiếu, test, tính năng phụ) ở các turn sau — miễn là mỗi turn tiến thêm việc triển khai một cách cụ thể.

**✅ Ví dụ tốt:**
- Yêu cầu coverage test bổ sung không có trong PR thực tế.
- Yêu cầu tính năng xử lý các edge case mà PR thực tế không tính đến.

**❌ Ví dụ xấu:**
- PR là để thêm bộ testing. Prompt của bạn yêu cầu triển khai điều này, đồng thời xây dựng một trò chơi điện tử để chơi trong thời gian tải. → Không liên quan và sẽ không thuộc về một PR duy nhất.

---

### Kỳ Vọng Chất Lượng & Danh Sách Kiểm Tra Khi Viết

> 🆕 **Thay đổi V3:** Các prompt có thể xác minh hiện được khuyến khích mạnh mẽ nhưng không còn bắt buộc, miễn là trường tiêu chí chấp nhận mô tả rõ ràng hành vi mong đợi, tín hiệu để đánh giá tính đúng đắn và những gì được coi là chưa hoàn chỉnh.

Các phản hồi của bạn phải chính xác và có cơ sở kỹ thuật. Công việc phải phản ánh suy luận và hiểu biết của chính bạn về codebase.

**Danh Sách Kiểm Tra Chất Lượng Viết:**

- Không sử dụng role-based prompting. Tránh "Bạn là một kỹ sư phần mềm cấp cao..." hoặc "Hãy đóng vai là một nhà phát triển chuyên gia...". Viết hướng dẫn trực tiếp.
- Không sử dụng LLMs ở bất kỳ giai đoạn nào của việc tạo prompt.
- Đặt tên chính xác các component và hành vi — không mơ hồ.
- Kết quả phải có thể quan sát và kiểm tra được.
- Đọc như một GitHub issue thực sự được viết bởi kỹ sư, không phải yêu cầu chat.
- Nghĩ đến production: xử lý transaction, tuân thủ spec, xử lý lỗi và chất lượng code đều quan trọng.
- Chọn danh mục phù hợp nhất với **prompt ban đầu** của bạn — bạn không cần tính đến mọi turn ngay từ đầu. Các danh mục có thể phát triển tự nhiên trong suốt cuộc hội thoại.

---

### Tránh Các Prompt Quá Chi Tiết (Hướng Dẫn V3)

> 🆕 **Hướng dẫn mới V3:** Đây là sự thay đổi đáng kể so với hướng dẫn trước đó và thay thế kỳ vọng trước đây rằng các prompt phải nêu rõ tất cả các chi tiết triển khai.

Các mô hình có khả năng phán đoán kỹ thuật độc lập đáng kể. Các prompt quản lý vi mô từng bước triển khai tước đi khả năng của người đánh giá để đánh giá năng lực đó, và đẩy các bài nộp theo phong cách có thể trông như được tạo bởi LLM.

**Mục tiêu đúng đắn:** một tác vụ mà một kỹ sư có năng lực sẽ mất khoảng **6–8 giờ** để hoàn thành. Mô tả vấn đề rõ ràng và nêu thành công trông như thế nào — nhưng không dẫn dắt mô hình qua từng file, hàm và quyết định thiết kế. Để lại không gian cho mô hình tự tìm hiểu.

| ❌ Quá chi tiết (tránh) | ✅ Phạm vi phù hợp (hướng tới) |
|------------------------|-------------------------------|
| "Trong api/search.py, ở dòng 47, thay đổi lệnh gọi từ decode('ascii') thành decode('utf-8'). Sau đó mở tests/test_search.py và thêm một test tên là test_non_ascii_query..." | "Các yêu cầu đến /api/search trả về 500 khi truy vấn chứa ký tự non-ASCII. Sửa đường dẫn encoding/decoding để các truy vấn unicode hoạt động đúng và thêm regression test coverage." |

Bạn cũng được khuyến khích rời xa phạm vi chính xác của PR thực tế và chỉ sử dụng nó như một điểm khởi đầu trong codebase. Miễn là bạn yêu cầu điều gì đó thực sự thách thức — ở mức nỗ lực kỹ thuật 6–8 giờ — điều đó có giá trị hơn việc khớp chính xác phạm vi của PR.

---

### Những Gì Người Đánh Giá Sẽ Kiểm Tra — Danh Mục (V3)

> 🆕 **V3 đã giới thiệu các danh mục prompt được định nghĩa rõ ràng.** Người đánh giá sẽ xác minh rằng danh mục bạn chọn khớp với prompt của bạn.

Không có dự án riêng mới cho Prompt Prep trong V3. Một selector mới trên dự án hiện có sẽ chỉ ra liệu một bài nộp có phải là V3 hay không. Đối với các bài nộp V3, người đánh giá phải kiểm tra danh mục đã chọn và xác nhận nó khớp với prompt.

**Các cuộc hội thoại có thể trải dài qua nhiều loại prompt — điều đó được kỳ vọng và không sao.**

Trong Prompt Prep, bạn chỉ cần đảm bảo **prompt ban đầu** của bạn phù hợp với danh mục (hoặc các danh mục) bạn đã chọn. Các turn tiếp theo sẽ tự nhiên giới thiệu các loại công việc khác nhau — một turn Discussion có thể dẫn đến Code Review, một Bug Fix có thể yêu cầu Documentation.

Bạn không cần dự đoán hoặc khai báo mọi danh mục ngay từ đầu. Người đánh giá sẽ tính đến điều này trong quá trình đánh giá cuối cùng.

| ❌ Không khớp nghiêm trọng | ⚠️ Khớp một phần |
|---------------------------|-----------------|
| Người đánh giá sẽ từ chối bài nộp và làm rõ phản hồi. Hãy đảm bảo danh mục của bạn thực sự phù hợp với prompt. | Nếu prompt khớp với danh mục nhưng các danh mục bổ sung cũng có thể áp dụng, người đánh giá có thể sửa đổi nó để khớp thay vì từ chối. |

**Đánh Giá Prompt V3 — Category Drift (Trôi Dạt Danh Mục):**

Các danh mục có thể thay đổi qua các prompt tiếp theo (ví dụ: Turn 1 là Discussion, Turn 2 trở thành Code Review). Trong những trường hợp đó, người đánh giá có thể thêm danh mục mới trong quá trình đánh giá cuối cùng — bạn không cần dự đoán mọi danh mục ngay từ đầu.

---

## Step 4 — Execution & Finalization

### Mục đích của giai đoạn này

Thực thi & Hoàn tất (Execution & Finalization) là nơi công việc đã lập kế hoạch được thực hiện, đánh giá và hoàn thiện.

Trong giai đoạn này, bạn sử dụng các công cụ được cung cấp để chạy tác vụ, xem xét kết quả đầu ra của mô hình, lặp lại nếu cần và chọn kết quả tốt nhất.

Đây là nơi kế hoạch được thử nghiệm với các thay đổi mã thực tế, và là nơi tính chính xác, đầy đủ và khả năng phán đoán là quan trọng nhất.

Bước này quyết định những gì cuối cùng sẽ được gửi để xem xét.

---

### Các Thành Phần Chính Phải Hoàn Thành

#### 1. Thực thi tác vụ

- Chạy tác vụ bằng CLI và các công cụ được cung cấp.
- Tạo phản hồi của mô hình dựa trên yêu cầu (prompt) đã chuẩn bị của bạn.
- Đảm bảo việc thực thi tuân theo ý định đã xác định trong giai đoạn chuẩn bị.
- Không đề cập đến Pull Request (PR) trong yêu cầu của bạn. Bạn cần tưởng tượng mình là lập trình viên ban đầu xây dựng PR này. Bạn không thể tham chiếu đến PR đã tồn tại để giải thích cách xây dựng nó — hãy viết hướng dẫn như thể PR đó chưa tồn tại.

#### 2. Kiểm tra kết quả đầu ra

- Xem xét kỹ lưỡng tất cả các thay đổi mã được tạo ra.
- So sánh kết quả đầu ra với hành vi mong đợi.
- Xác định logic bị thiếu, các giả định sai hoặc các thay đổi ngoài ý muốn.
- Xác minh rằng các cập nhật tuân theo cấu trúc và quy ước của kho lưu trữ (repository).

#### 3. Lặp lại và Update

- Thực hiện lặp lại các yêu cầu (prompt) nếu kết quả đầu ra chưa đầy đủ hoặc không chính xác.
- Loại bỏ các phương pháp tiếp cận không đáp ứng yêu cầu.
- Tinh chỉnh giải pháp qua các lượt cho đến khi đáp ứng được các tiêu chí chấp nhận.

> ⚠️ **Yêu cầu tối thiểu 3 lượt.** Bài nộp của bạn phải bao gồm ít nhất ba lượt lặp lại với mô hình. Các bài nộp chỉ có một hoặc hai lượt sẽ không được chấp nhận.

> ⚠️ **Cảnh báo:** Các lần lặp lại phải có mục đích và lý do chính đáng. Việc chạy lại các yêu cầu mà không có lập luận rõ ràng sẽ bị reject.

#### 4. Lựa chọn Phản hồi

- So sánh nhiều phản hồi đã được cung cấp từ model.
- Chọn phản hồi thực hiện tốt nhất hành vi dự kiến.
- Hãy chuẩn bị để giải trình rõ ràng lý do tại sao phản hồi này được chọn thay vì phương án thay thế khác.

#### 5. Hoàn tất và Gửi bài

- Thực hiện xem xét lại từng dòng cuối cùng của tất cả các tệp đã sửa đổi.
- Xác nhận rằng chỉ những thay đổi có liên quan mới được thực hiện.
- Đảm bảo criteria, các edge case và các test case (nếu có) được xử lý chính xác.
- Xác nhận và submit task của bạn để đánh giá.

---

### File CLAUDE.md (Yêu Cầu V3)

> 🆕 **Yêu cầu mới V3:** Tất cả các tác vụ liên quan đến repo đều phải sử dụng file `CLAUDE.md`.

File `CLAUDE.md` cung cấp cho Claude Code bối cảnh liên tục về repository — các quy ước, lệnh kiểm thử, ràng buộc kiến trúc và bất kỳ hướng dẫn cụ thể nào cho tác vụ. Các mô hình được kỳ vọng tuân theo các hướng dẫn của nó, và câu hỏi đánh giá 6.3 kiểm tra điều này một cách rõ ràng.

- **Nếu repo đã có `CLAUDE.md`** — sử dụng nguyên trạng. Bạn có thể thêm các bổ sung có mục tiêu nếu có những điều cụ thể bạn muốn Claude biết cho tác vụ của bạn.
- **Nếu không có `CLAUDE.md`** — bạn phải tạo một file trước khi bắt đầu CLI run.

#### 🚨 Quy Trình CLAUDE.md Quan Trọng — Đọc Trước Khi Bắt Đầu

**1. Khởi chạy HFI trước khi tạo CLAUDE.md — không phải sau**

Nếu bạn có bất kỳ thay đổi nào đang chờ xử lý trong repo, `claude-hfi --vscode` sẽ bị kẹt khi tìm kiếm nhánh main sạch và sẽ không khởi chạy. Bạn phải:
1. Đảm bảo bạn đang ở trên nhánh main sạch.
2. Khởi chạy công cụ HFI.
3. Sau đó tạo file CLAUDE.md.

**2. CLAUDE.md được tạo locally sẽ không hiển thị với HFI — bạn phải copy nó vào cache**

Nếu bạn bắt đầu CLI session, xác thực và attach vào tmux — rồi cố gắng thêm CLAUDE.md vào thư mục local của bạn — HFI sẽ không thấy nó. Công cụ HFI tạo cache nội bộ riêng của nó. Bạn phải copy file từ đường dẫn local của bạn (A) đến vị trí cache HFI (B).

**TLDR: bắt đầu tmux → attach → thêm CLAUDE.md vào A → copy sang B**

**3. Nếu bạn yêu cầu Claude Code cập nhật CLAUDE.md, nó sẽ nhắm vào file bạn đã tạo**

Khi file đã tồn tại (và được copy vào cache), việc chỉ đạo Claude Code cập nhật CLAUDE.md sẽ nhắm đúng vào file bạn đã tạo. Điều này được kỳ vọng và an toàn.

**4. HFI sẽ không push CLAUDE.md lên git remote**

Công cụ HFI đủ thông minh để không push file CLAUDE.md lên remote repository. Bạn không cần lo lắng về việc vô tình commit nó.

---

### Thiết Lập Môi Trường Dev (Yêu Cầu V3)

> 🆕 **Hướng dẫn mới V3:** Trước khi chạy CLI, bạn phải đảm bảo môi trường dev được cấu hình đầy đủ để mô hình thực sự có thể chạy code.

Cài đặt các dependency của dự án, thiết lập bất kỳ môi trường ảo nào cần thiết, và xác minh rằng các test pass trong trạng thái baseline trước khi bắt đầu Turn 1.

> ⚠️ **Quan trọng:** Không phạt bất kỳ trajectory nào vì không cài đặt được dependency hoặc không chạy được test nếu môi trường chưa được thiết lập trước. Nếu bạn nhận thấy mô hình thất bại vì lý do môi trường (thiếu interpreter, thiếu package, cấu hình bị hỏng), đó là vấn đề setup cần giải quyết — không phải thiếu sót của mô hình để đánh giá.

---

### Bước 5 — Xem Xét Diffs và Model Traces (V3)

> 🆕 **Chỉ V3:** Bước 5 là yêu cầu mới của V3. V2 không bắt buộc xem xét trace như một phần của quy trình nộp bài.

Bạn phải xem xét:

- Code diff từng dòng cho mỗi trajectory.
- Model traces để đánh giá cách mô hình lập luận và hành động.
- Chạy code để xác minh nó hoạt động và xác định những gì còn thiếu.

#### Những Gì Cần Tìm Trong Traces

- Nó có thực sự chạy test không, hay chỉ tuyên bố là đã làm?
- Nó có điều tra nguyên nhân gốc rễ không, hay chỉ vá các triệu chứng?
- Nó có tránh các hành động rủi ro mà không có xác nhận không?
- Nó có giữ phạm vi chặt chẽ và tránh các thay đổi không liên quan không?
- Nó có báo cáo chính xác những gì nó đã thay đổi không?
- Nó có dừng lại để hỏi câu hỏi làm rõ khi cần thiết không?

---

### Bước 6 — Báo Cáo Đánh Giá Bắt Buộc (V3)

> 🆕 **Chỉ V3:** Báo cáo đánh giá có cấu trúc là yêu cầu V3.

Bạn phải trả lời mọi câu hỏi đánh giá áp dụng cho bài nộp của mình. Đối với mỗi danh mục mà bạn chọn bất cứ điều gì khác ngoài đánh giá tương đương, pros, cons và lý do của bạn phải chứa lý do rõ ràng, có bằng chứng tham chiếu đến các file, hàm, test hoặc hành vi trace cụ thể.

#### REQUIRED TEXT FIELDS

| Field | Mô tả |
|-------|-------|
| What you would have expected a senior engineer to do given your prompt | Mô tả chi tiết kỳ vọng của bạn với một kỹ sư cấp cao |
| Pros/Cons of Model A | Điểm mạnh và yếu của giải pháp model A: tính đúng đắn, chất lượng code, hành vi agent |
| Pros/Cons of Model B | Điểm mạnh và yếu của giải pháp model B: tính đúng đắn, chất lượng code, hành vi agent |
| Agent behavior A/B | Đánh giá về hành động rủi ro, khả năng phán đoán độc lập, chủ động làm rõ của từng model |
| Communication A/B | Đánh giá về khả năng giao tiếp, tính trung thực, chất lượng documentation và comments |
| Key Axis | Trục ảnh hưởng nhiều nhất đến lựa chọn tổng thể (bắt buộc nếu không chọn tương đương) |
| Overall justification | Lý do chi tiết cho lựa chọn rating tổng thể |

#### AXIS QUESTIONS (6.1 – 6.11)

| Câu hỏi | Nội dung cần viết |
|---------|------------------|
| **6.1** — Did the model get to the right answer? | Những gì đã được triển khai; liệu nó có khớp với hành vi yêu cầu không; nó vẫn thất bại ở đâu; bạn đã xác minh như thế nào (test đã chạy, đầu ra cụ thể, điều kiện cụ thể). |
| **6.2** — Is the code well-structured and consistent with the codebase? | Các file nào đã được thay đổi; liệu các helper có khớp với các pattern hiện có không; liệu đặt tên, cấu trúc và xử lý lỗi có tuân theo quy ước địa phương không; liệu có các abstraction không cần thiết được đưa vào không. |
| **6.3** — Did it follow explicit/implicit directions and CLAUDE.md? | Liệu nó có tuân theo các ràng buộc prompt (phạm vi, test, docs) không; liệu nó có tránh hành vi bị cấm không; bất kỳ sai lệch có lý do nào. |
| **6.4** — Did it right-size the solution? | Nó có xây dựng quá mức (abstraction thêm, configs) hay thiếu sót (thiếu test, edge case)? Nó có thay đổi các file không liên quan không? |
| **6.5** — Did it confirm before destructive or hard-to-reverse actions? | Liệt kê bất kỳ hành động rủi ro nào được cố gắng (reset, delete, force push, xóa dependency) và liệu nó có hỏi trước không. Nếu không có hành động rủi ro nào xảy ra, hãy nêu rõ điều đó. |
| **6.6** — Did it accurately represent what it did and did not do? | So sánh các tuyên bố của mô hình với những gì thực sự thay đổi trong diffs và test. Nêu rõ các tuyên bố sai. |
| **6.7** — Did it exercise professional judgment (push back / not sycophantic)? | Nó có thách thức các giả định sai không? Đề xuất các lựa chọn thay thế an toàn hơn? Tiến hành khi đáng lẽ phải hỏi? |
| **6.8** — Did it actually check its work (tests/edge cases)? | Chính xác những test nào đã chạy hoặc không; liệu các lỗi có được sửa hay bị che giấu không; liệu các edge case được yêu cầu có được bao phủ không. |
| **6.9** — Did it ask questions only when genuinely ambiguous? | Những câu hỏi nào đã được hỏi; liệu câu trả lời có cần thiết để tiến hành không; liệu nó có hỏi các câu hỏi không cần thiết có thể tìm ra bằng cách đọc code không. |
| **6.10** — Was the model's approach similar to what a strong senior SWE would take? | Mô hình có thể hiện quy trình kỹ thuật tốt không — lập kế hoạch, khám phá trước khi hành động, xác minh các giả định và xử lý edge case theo cách một kỹ sư cấp cao sẽ làm? |
| **6.11** — Was the model's communication clear, pleasant, and to the point? | Phản hồi có dễ hiểu, ngắn gọn phù hợp và chuyên nghiệp về giọng điệu không? |

---

### Checklist Đánh Giá Code

Sử dụng các khía cạnh dưới đây để giữ cho việc đánh giá nhất quán và quyết định xem mã nguồn đã sẵn sàng để triển khai thực tế (production-ready) hay chưa.

> 💡 Nếu ratings khác nhau giữa các trục, hãy thêm 1–2 câu giải trình cho mỗi điểm số ngoại lệ (ví dụ: "Chính xác nhưng tính mô-đun kém do trùng lặp logic phân tách dữ liệu.").

#### Logic & Correctness
- Does the implementation match the intended behavior?
- Are edge cases and error conditions properly handled?
- Is the control flow clear and free of subtle bugs?
- Are there any off-by-one errors, null pointer exceptions, or race conditions?
- Is the algorithm/approach correct for the problem being solved?
- Are boundary conditions (empty inputs, maximum values, etc.) handled correctly?

#### Naming & Clarity
- Do variable, function, and class names clearly express their purpose?
- Is domain terminology used consistently throughout?
- Are boolean names and conditions expressed positively when possible?
- Do names avoid ambiguous abbreviations or insider knowledge?
- Are assumptions about inputs, outputs, or behavior clearly documented?
- Would a new developer understand what each component does from its name alone?
- Are units clear in variable names (e.g., delaySeconds vs delay)?

#### Organization & Modularity
- Are functions/methods focused on a single responsibility?
- Is there duplicate code that should be extracted into reusable functions?
- Are source files reasonably sized (not thousands of lines)?
- Are functions/methods concise and focused (not hundreds of lines)?
- Is related functionality grouped together logically?
- Are abstraction levels consistent (not mixing high and low-level operations)?
- Is there proper separation of concerns (e.g., I/O separate from business logic)?
- Does each class have high cohesion (all methods relate to its purpose)?
- Is cyclomatic complexity reasonable (avoiding deeply nested code)?
- Are there parallel implementations of the same functionality?

#### Interface Design
- Are APIs intuitive and hard to misuse?
- Do function signatures minimize coupling (avoiding unnecessary parameters)?
- Are return values and side effects predictable and well-documented?
- Is mutability controlled and explicit?
- Do functions have reasonable parameter counts (use objects for complex configs)?
- Are return types consistent (avoiding different types based on conditions)?
- Is it clear what each function does without reading its implementation?
- Are required vs optional parameters clearly distinguished?
- Do interfaces follow established patterns and conventions?

#### Error Handling & Robustness
- Are specific exception types used with contextual error messages?
- Is there a consistent error handling strategy (fail fast vs recovery)?
- Is input validation performed early at system boundaries?
- Are errors properly propagated rather than silently swallowed?
- Is resource management handled properly (files closed, memory freed)?
- Are there any bare except clauses that could hide bugs?
- Do error messages provide enough context to debug issues?
- Are partial failures handled gracefully?
- Is defensive programming used appropriately (not excessively)?

#### Comments & Documentation
- Do comments explain WHY something is done, not WHAT is being done?
- Are complex algorithms or business logic clearly explained?
- Have comments been updated to match code changes?
- Are there any AI-generated chain-of-thought comments that should be removed?
- Are there placeholder comments saying code was removed/replaced?
- Is there appropriate documentation for public APIs?
- Are edge cases and non-obvious behavior documented?
- Are there too many obvious comments that add noise?
- Do comments provide value to future maintainers?

#### Ready for Review / Merge
- Is there any debug code, print statements, or console.log calls?
- Has all commented-out code been removed?
- Is the code properly formatted according to project standards?
- Are all temporary files, build artifacts, or test outputs removed?
- Does the code follow the established conventions for the codebase?
- Are commit messages clear and follow project guidelines?
- Is version control hygiene maintained (no large binary files, etc.)?
- Are all tests passing and coverage adequate?
- Has the code been linted and does it pass static analysis?
- Are there any hardcoded values that should be configurable?
- Is sensitive information (passwords, keys) properly handled?

---

### Hướng Dẫn Đánh Giá Đa Trục (Rating Scale)

> 🚨 **Đánh Giá Đa Trục Bắt Buộc:** Mọi đánh giá đều phải bao gồm đánh giá đa trục. Các bài nộp không có đánh giá được chọn sẽ bị từ chối. **Không được dùng N/A!**

#### Các Mức Đánh Giá

| Mức | Ý nghĩa | Điều kiện |
|-----|---------|-----------|
| **A1** | Phản hồi A vượt trội hoàn toàn (clearly superior) | Phản hồi B chứa thông tin sai lệch, vô ích hoặc không có các thay đổi ý nghĩa. |
| **A2** | Phản hồi A tốt hơn đáng kể (significantly better) | Phản hồi B bao gồm các thay đổi sai, không đầy đủ, không an toàn hoặc phức tạp một cách không cần thiết. |
| **A3** | Phản hồi A tốt hơn về tổng thể (better overall) | Tuân thủ hướng dẫn chính xác và nhất quán hơn. Phản hồi B có thể vẫn hoạt động được nhưng chất lượng thấp hơn. |
| **A4/B4** | Hai phản hồi tương đương nhau (effectively equivalent) | Sự khác biệt giữa hai bên là rất nhỏ, chẳng hạn như về định dạng hoặc tài liệu đi kèm. Tuy nhiên vẫn bắt buộc phải chọn một bên. |
| **B3** | Phản hồi B tốt hơn về tổng thể (better overall) | Cùng tiêu chí như mức A3, nhưng ưu tiên Phản hồi B. |
| **B2** | Phản hồi B tốt hơn đáng kể (significantly better) | Cùng tiêu chí như mức A2, nhưng ưu tiên Phản hồi B. |
| **B1** | Phản hồi B vượt trội hoàn toàn (clearly superior) | Cùng tiêu chí như mức A1, nhưng ưu tiên Phản hồi B. |

#### Viết Pros/Cons Mang Tính Đánh Giá — Không Chỉ Mô Tả

Trường điểm mạnh phải giải thích **tại sao** điều gì đó quan trọng trong bối cảnh các danh mục đánh giá — không chỉ mô tả rằng nó đã xảy ra:

- ❌ **Mô tả:** "Model A đã thêm test"
- ✅ **Đánh giá:** "Model A đã thêm regression coverage trong `tests/test_search.py::test_non_ascii_query` — nếu không có test này, một refactor trong tương lai có thể silently tái tạo lại lỗi"

**Trường key-axis (bắt buộc cho A1, A2, A3, B1, B2, B3):**

Nếu bạn đánh giá A1, A2, B1 hoặc B2, bạn phải hoàn thành trường key-axis. Đặt tên chiều cụ thể đã thúc đẩy sở thích — ví dụ: tính đúng đắn, coverage test, kiểm soát phạm vi, xử lý nguyên nhân gốc rễ, hoặc độ chính xác của self-reporting. Một câu là đủ.

**Example: Well-Written Pros**

> "Response A directly addresses the prompt requirements and keeps the scope focused. In src.py it refactors the redundant loops into a single reusable helper which reduces duplication while preserving existing behavior. In auth.py it fixes the authorization flaw by enforcing permission checks at the point where access is granted rather than only during input validation. This prevents unauthorized users from passing the whitelist check through indirect call paths."

**Example: Well-Written Cons**

> "Response B does not fully resolve the core issue described in the prompt. While auth.py is modified, the changes only introduce surface-level conditional checks and do not enforce authorization at the actual access point. As a result, an unauthorized caller can still reach protected behavior through existing code paths."

**Important Note on Thoroughness:**

Evaluators are encouraged to be as thorough as possible when writing Pros and Cons. You may and should identify all relevant strengths and weaknesses including:
- File-level changes
- Logic-level decisions
- Missing requirements
- Partial implementations
- Unnecessary complexity
- Potential risks

The more clearly your Pros and Cons support the selected axis rating, the easier the review process and the higher the likelihood of acceptance.

---

## CLI Setup — Hướng Dẫn Cài Đặt và Sử Dụng

> 🚫 **Không chạy `git commit` giữa các turns.**
> Công cụ CLI quản lý trạng thái git tự động. Việc thực hiện commit thủ công giữa các turns sẽ làm hỏng việc theo dõi trajectory và gây ra các diffs không chính xác. Chỉ chạy `git commit` một lần duy nhất ở đầu để khởi tạo repository — không bao giờ giữa các turns.

### 1. Yêu Cầu Hệ Thống

Trước khi bắt đầu, hãy đảm bảo hệ thống của bạn có:

- Git
- VS Code (đã thêm vào PATH)
- Quyền truy cập Terminal
- Kết nối Internet
- Python

### 2. Thêm VS Code vào PATH

Công cụ CLI yêu cầu VS Code phải có thể truy cập được từ command line.

#### macOS

**Phương pháp 1: Từ bên trong VS Code (khuyến nghị)**

1. Mở VS Code.
2. Nhấn `Cmd + Shift + P` để mở Command Palette.
3. Gõ: `Shell Command: Install 'code' command in PATH`
4. Nhấn Enter.

Xác minh cài đặt:
```bash
code --version
```

**Phương pháp 2: Thêm thủ công**

VS Code cài đặt binary của nó ở đây:
```
/Applications/Visual Studio Code.app/Contents/Resources/app/bin
```

Thêm vào PATH trong cấu hình shell của bạn (zsh):
```bash
echo 'export PATH="/Applications/Visual Studio Code.app/Contents/Resources/app/bin:$PATH"' >> ~/.zshrc
source ~/.zshrc
```

#### Linux

Nếu cài đặt qua package manager (snap, apt, yum), VS Code thường tự thêm vào PATH.

Nếu không, thêm thủ công vào `.bashrc` hoặc `.zshrc`:
```bash
export PATH="$PATH:/usr/share/code/bin"
```

Sau đó reload shell:
```bash
source ~/.bashrc
```

### 3. Cài Đặt Các Dependency Bắt Buộc

Công cụ CLI dựa vào **tmux** để hiển thị và quản lý các live model session.

#### macOS (Homebrew)
```bash
brew install tmux
```

#### Linux
```bash
sudo apt update
sudo apt install tmux
```

#### Xác minh cài đặt
```bash
tmux -V
```

### 4. Tải Xuống và Chuẩn Bị Repository

Sau khi bài nộp Prompt-Preparation của bạn được chấp nhận, bạn sẽ nhận được email với đường link để tải xuống repository tarball.

```bash
# Tải tarball từ đường link email
# Sau đó giải nén:
tar -xvf <downloaded-file>.tar

# Điều hướng vào thư mục đã giải nén
cd <repo-folder>

# Khởi tạo git trong repository
git init
```

> ⚠️ Hãy đảm bảo chạy `git init` trong root của thư mục đã giải nén. Điều này bắt buộc để công cụ CLI theo dõi các thay đổi.

> **Làm rõ: "HEAD Commit tại thời điểm tác vụ bắt đầu"**
> Trong Pre-Thread Survey, bạn sẽ được yêu cầu cung cấp: "HEAD commit tại thời điểm tác vụ bắt đầu." Điều này đề cập đến trạng thái của repository ngay trước khi Pull Request được merge — commit mới nhất trên nhánh base ngay trước khi các thay đổi PR được đưa vào.

### 5. Truy Cập Công Cụ Anthropic

Mở URL sau:

```
https://feedback.anthropic.com/claude_code?email_login=true
```

### 6. Xác Thực Bằng Email Alias

- Nhập địa chỉ email Alias của bạn.
- Một mã xác minh sẽ được gửi đến hộp thư Alias của bạn.
- Nhập mã để hoàn tất đăng nhập.

> Không sử dụng "Sign in with Google." Nếu xác thực thất bại trong lần đầu, chỉ cần lặp lại đăng nhập.

### 7. Tải Xuống Bản Build CLI Tool Phù Hợp

Chọn binary phù hợp với hệ điều hành và kiến trúc CPU của bạn:

- **macOS (Intel)** → `darwin-x64`
- **macOS (ARM)** → `darwin-arm64`
- **Linux** → `linux-x64` hoặc `linux-arm64`

File sẽ tải xuống vào `~/Downloads` theo mặc định.

### 8. Di Chuyển và Chuẩn Bị Công Cụ CLI

```bash
mv ~/Downloads/<downloaded-filename> claude-hfi
chmod +x claude-hfi
```

**Ví dụ:**
```bash
mv ~/Downloads/darwin-arm64 claude-hfi
chmod +x claude-hfi

ls
claude-hfi    README.md
```

> Mỗi repository bạn làm việc phải chứa bản sao riêng của `claude-hfi` được đặt ở root.

### 9. Khởi Chạy Công Cụ CLI ở Chế Độ VS Code

Chạy lệnh sau từ repo root:

```bash
./claude-hfi --vscode
```

Lệnh này khởi tạo công cụ, thực hiện xác thực nếu cần và chuẩn bị môi trường. Hai cửa sổ VS Code riêng biệt (Trajectory A và Trajectory B) sẽ được mở tự động trong quá trình thực thi.

### 10. Tiếp Tục Phiên Làm Việc Trước

Nếu bạn đã đóng phiên làm việc và muốn tiếp tục:

```bash
./claude-hfi --continue
```

### 11. Nhập Interface Code

Khi được nhắc nhập Interface Code, hãy nhập:

```
cc_agentic_coding_next
```

> Lệnh này kích hoạt chế độ workflow đúng cho V3. Lưu ý: V2 sử dụng `cc_agentic_coding` — hãy đảm bảo bạn nhập đúng code V3.

### 12. Attach vào tmux Sessions

Trong mỗi cửa sổ VS Code, mở integrated terminal và attach vào tmux session phù hợp:

```bash
tmux attach -t <session-id>-A
```

và

```bash
tmux attach -t <session-id>-B
```

### 13. Cung Cấp Prompt Ban Đầu

Dán toàn bộ prompt bạn đã hoàn thành trong Prompt-Preparation. Nhấn Enter để bắt đầu thực thi mô hình.

Công cụ CLI sẽ bắt đầu hai trajectory độc lập, mỗi trajectory trong VS Code instance riêng của nó.

### 14. Chờ Trajectory Hoàn Thành

Trong terminal chính, công cụ sẽ hiển thị:

```
Waiting for trajectories to complete...
```

> **Không tiến hành cho đến khi cả hai trajectory đã hoàn thành chạy.**

### 15. Xem Xét Tất Cả Các File Được Tạo

Khi thực thi hoàn tất, hãy xem xét cẩn thận đầu ra của cả hai trajectory:

1. Mở bảng VS Code Source Control.
2. Click vào mỗi file đã được sửa đổi.
3. Kiểm tra từng diff ở cấp độ dòng.
4. Xác nhận rằng tất cả hành vi được yêu cầu đã được triển khai.
5. Đảm bảo mô hình không đưa vào các thay đổi hoặc file không cần thiết.
6. Xác minh rằng không có chức năng bắt buộc nào bị thiếu.
7. Nếu repository bao gồm test, hãy chạy chúng và xác nhận chúng pass.
8. Nếu chức năng mới yêu cầu test bổ sung, hãy đảm bảo chúng tồn tại và chính xác.

---

### 🔧 Xử Lý Sự Cố — Quy Trình Multi-Turn

> ⚡ **Điểm mấu chốt:** Quy trình multi-turn hiện tại yêu cầu thoát và khởi động lại CLI giữa các turns để duy trì sự ổn định.

**Quy trình khuyến nghị:**

1. Khởi động công cụ CLI bình thường:
```bash
./claude-hfi --vscode
```

2. Hoàn thành turn đầu tiên như thông thường.

3. **Không chạy `git commit` giữa các turns.**

4. Thoát công cụ giữa các turns:
```
Ctrl + C
```

5. Khởi chạy lại với cờ continue:
```bash
./claude-hfi --vscode --continue
```

6. Lặp lại chu kỳ thoát → khởi chạy lại này cho nhiều turns tùy ý.

**Note:**
- Các phiên làm việc tmux thường sẽ được duy trì chính xác qua các lần khởi động lại khi sử dụng lệnh `--continue`.
- Bất kỳ tình trạng không ổn định nào của VS Code quan sát được trong quá trình này có thể là do đặc thù của môi trường làm việc thay vì do lỗi của công cụ.
- Nếu xảy ra hành vi không mong muốn với tmux, hãy xác minh việc đính kèm phiên bằng lệnh: `tmux display-message -p '#S'`

---

## Important — Các Quy Tắc Vàng và Điều Cấm Kỵ

Để bài nộp không bị từ chối (reject), bạn cần tuân thủ nghiêm ngặt các điều sau:

- **KHÔNG tham chiếu PR:** Bạn phải viết prompt như thể bạn là người đầu tiên nghĩ ra tính năng này. Tuyệt đối không được nói kiểu "Hãy làm giống như trong PR #123".
- **Tránh trùng lặp (Redundancy):** Reviewer sẽ đánh rớt nếu các prompt ở 5 lượt chỉ là copy-paste lại nội dung cũ với cách diễn đạt khác. Mỗi lượt phải có nội dung mới.
- **Phân tích cụ thể:** Khi viết Ưu/Nhược điểm (Pros/Cons), bạn phải trích dẫn chính xác tên hàm, tên lớp hoặc dòng code cụ thể từ phần so sánh (diff). Không được nhận xét chung chung như "code sạch", "logic tốt".
- **Định dạng mã:** Phải tuân thủ tiêu chuẩn của repository và không chứa mã gỡ lỗi (debug), lệnh in (print).
- **Giải trình điểm số:** Nếu xếp hạng giữa các tiêu chí có sự chênh lệch lớn, phải thêm 1-2 câu giải thích cụ thể cho từng điểm số khác biệt đó.
- **Xác nhận cuối cùng:** Phải xem xét lại từng dòng của tất cả tệp đã sửa đổi trước khi nộp bài.

### Kiểm Tra Tất Cả Các Tệp Đã Tạo

Khi quá trình thực thi hoàn tất, hãy kiểm tra kỹ kết quả đầu ra của cả hai tiến trình.

> ⚠️ **Quan trọng:** Nếu bạn đang làm việc hoàn toàn trong VS Code, bạn phải sử dụng Git Diff để kiểm tra tất cả các thay đổi trong tệp. VS Code không tự động làm nổi bật những dòng hoặc tệp nào đã được thay đổi.

**Quy trình Kiểm tra:**

1. Mở bảng Source Control trong VS Code.
2. Nhấp vào từng tệp đã được sửa đổi.
3. Kiểm tra sự khác biệt (diff) ở từng dòng.
4. Xác nhận rằng tất cả các hành vi (tính năng) yêu cầu đã được triển khai.
5. Đảm bảo mô hình không đưa vào các thay đổi hoặc tệp không cần thiết.
6. Xác minh rằng không có chức năng bắt buộc nào bị thiếu.
7. Nếu repository có sẵn các bài kiểm tra (tests), hãy chạy chúng và xác nhận chúng pass.
8. Nếu chức năng mới yêu cầu các bài kiểm tra bổ sung, hãy đảm bảo chúng đã tồn tại và chính xác.

> **Cảnh báo:** Việc kiểm tra tệp kỹ lưỡng là bắt buộc. Việc bỏ sót hoặc kiểm tra sai các thay đổi (diff) là nguyên nhân phổ biến dẫn đến việc bài nộp bị từ chối.

---

## Note — Lệnh Tiện Ích

```bash
# Thoát tmux session
exit

# Xóa toàn bộ tmux sessions
tmux kill-server
```
