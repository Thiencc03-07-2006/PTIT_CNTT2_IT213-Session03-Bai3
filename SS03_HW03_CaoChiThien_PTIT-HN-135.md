Dưới đây là Prompt có cấu trúc phù hợp để dùng với `BeanOutputConverter`, đặc biệt nhằm giảm lỗi JSON bị bọc Markdown hoặc kèm lời giải thích.

## Prompt

### ROLE

Bạn là một hệ thống trích xuất dữ liệu (Data Extraction Engine) chuyên xử lý email khách hàng.

Nhiệm vụ của bạn là chuyển thông tin phi cấu trúc trong email thành dữ liệu JSON có cấu trúc để Backend Java xử lý tự động bằng `BeanOutputConverter`.

### OBJECTIVE

Trích xuất chính xác 2 thông tin từ email:

* `customerName`: tên khách hàng.
* `phoneNumber`: số điện thoại khách hàng.

Không được tự suy đoán hoặc bịa đặt thông tin không xuất hiện trong email.

### CONTEXT

Email cần xử lý:

{email}

Hệ thống Backend sẽ sử dụng `BeanOutputConverter` để deserialize kết quả của bạn thành Java Object.

Vì vậy, kết quả phải là một JSON object hợp lệ và phải tuân thủ chính xác schema được cung cấp ở cuối prompt.

### STRICT CONSTRAINTS

1. Chỉ được trả về **MỘT JSON object duy nhất**.
2. Không được trả về bất kỳ nội dung nào trước JSON.
3. Không được trả về bất kỳ nội dung nào sau JSON.
4. Không được viết lời chào.
5. Không được giải thích kết quả.
6. Không được mô tả quá trình suy luận.
7. Không được thêm nhận xét, cảnh báo hoặc kết luận.
8. Không được sử dụng Markdown.
9. Tuyệt đối không sử dụng Markdown code fence như:

   ```json
   ```

   hoặc bất kỳ dạng code fence nào khác.
10. Không được thêm ký tự `` ` `` trước hoặc sau JSON.
11. Không được thêm prefix như `JSON:`, `Result:`, `Answer:` hoặc tương tự.
12. Không được thêm suffix như `Hope this helps`, `Done` hoặc tương tự.
13. Không được tạo thêm field ngoài schema.
14. Không được đổi tên field.
15. Nếu không tìm thấy thông tin, sử dụng `null` thay vì tự suy đoán.
16. Không được tự tạo số điện thoại hoặc tên khách hàng.
17. Kết quả phải bắt đầu trực tiếp bằng ký tự `{` và kết thúc trực tiếp bằng ký tự `}`.
18. JSON phải hợp lệ và có thể được parse trực tiếp bởi Jackson mà không cần loại bỏ Markdown hoặc xử lý văn bản bổ sung.
19. Chỉ sử dụng nội dung có trong email làm nguồn dữ liệu.
20. Ưu tiên độ chính xác dữ liệu và khả năng deserialize hơn việc tạo câu trả lời tự nhiên.

### OUTPUT FORMAT

Trả về đúng một JSON object theo schema được cung cấp dưới đây.

Không viết bất kỳ nội dung nào khác ngoài JSON.

{formatInstructions}

### Về phần "minh chứng chạy thực tế"

Có một điểm cần phân biệt: **không nên ghi một log là "chạy thực tế" nếu chưa thực sự gửi prompt này qua model Qwen 7B/Ollama hoặc Cloud LLM**. Nếu dùng để nộp bài, bạn nên chạy đúng request trong môi trường của mình rồi chụp/copy log thực tế.

Bạn có thể dùng format log sau để ghi minh chứng:

```text
========== PROMPT SENT ==========
ROLE
Bạn là một hệ thống trích xuất dữ liệu...

OBJECTIVE
Trích xuất chính xác 2 thông tin...

EMAIL:
Khách hàng Nguyễn Văn An muốn đặt phòng...
Số điện thoại liên hệ: 0912345678

STRICT CONSTRAINTS
...

{formatInstructions}
========== END PROMPT ==========


========== MODEL RESPONSE ==========
{"customerName":"Nguyễn Văn An","phoneNumber":"0912345678"}
========== END RESPONSE ==========
```

**Kết quả sạch cần đạt:**

```json
{"customerName":"Nguyễn Văn An","phoneNumber":"0912345678"}
```

Điểm quan trọng nhất để chứng minh Prompt hoạt động là response **không có**:

```text
Here is the JSON:
```

hoặc:

````text
```json
{ ... }
````

````

hoặc:

```text
Dưới đây là thông tin khách hàng:
{ ... }
````

### Lưu ý kỹ thuật

Prompt mạnh giúp **giảm** lỗi nhưng không thể đảm bảo tuyệt đối mọi LLM luôn trả JSON hợp lệ. Trong production vẫn nên kết hợp:

**Prompt constraints → `BeanOutputConverter.convert()` → `try-catch` → validation → retry/fallback**

Đặc biệt với model local nhỏ như Qwen 7B, nên để **temperature thấp (ví dụ 0–0.2)** cho tác vụ extraction.
