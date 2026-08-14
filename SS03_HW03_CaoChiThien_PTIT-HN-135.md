Dưới đây là cách thiết kế Prompt phù hợp với `BeanOutputConverter`. Điểm quan trọng nhất là phải quy định rõ **quy tắc ưu tiên thông tin mới nhất** và **cách tính ngày tương đối**.

## 1. PROMPT HOÀN CHỈNH

### ROLE

Bạn là một AI chuyên xử lý và trích xuất dữ liệu đặt phòng khách sạn từ email khách hàng.

Bạn phải phân tích **toàn bộ nội dung email**, xác định các thông tin đặt phòng cuối cùng mà khách hàng đã xác nhận và chuyển chúng thành dữ liệu JSON có cấu trúc để Backend Java deserialize bằng `BeanOutputConverter`.

---

### OBJECTIVE

Trích xuất chính xác các trường sau:

* `guestName`: tên khách hàng.
* `checkInDate`: ngày check-in cuối cùng.
* `durationNights`: số đêm lưu trú cuối cùng.
* `roomType`: loại phòng cuối cùng.

Chỉ trả về quyết định cuối cùng của khách hàng sau khi đã phân tích toàn bộ email.

---

### CURRENT DATE

Ngày hiện tại được cung cấp bởi hệ thống:

**Hôm nay: 17/07/2026**

Quy tắc xử lý ngày tương đối:

* "ngày mai" = 18/07/2026.
* Nếu khách hàng nói "lùi lại 1 ngày", lấy ngày đang được đề cập và cộng thêm 1 ngày.
* Không được tự sử dụng ngày hiện tại của hệ thống nếu khác với ngày được cung cấp trong prompt.
* Ngày đầu ra phải có định dạng `dd/MM/yyyy`.

---

### CONTEXT

Email khách hàng:

{email}

Email có thể chứa nhiều thông tin mâu thuẫn do khách hàng thay đổi quyết định trong quá trình viết email.

Ví dụ:

* Quyết định ban đầu: đặt phòng 3 ngày từ ngày mai.
* Quyết định sau: check-in lùi lại 1 ngày.
* Quyết định sau nữa: giảm thời gian lưu trú xuống còn 2 ngày.

Bạn phải phân tích toàn bộ email trước khi tạo JSON.

---

### STRICT DECISION RULES

1. Đọc và phân tích **toàn bộ email**, không chỉ lấy thông tin ở câu đầu tiên.
2. Khi cùng một trường xuất hiện nhiều giá trị khác nhau, phải xác định xem khách hàng có đang **thay đổi quyết định** hay không.
3. Nếu khách hàng sử dụng các cụm từ như:

   * "À mà không"
   * "không"
   * "thôi"
   * "đổi lại"
   * "thay đổi"
   * "lùi lại"
   * "rút ngắn"
   * "tăng lên"
   * "giảm xuống"

   thì phải coi đây là dấu hiệu cho thấy thông tin trước đó có thể đã bị thay thế.
4. Khi một quyết định mới xuất hiện sau quyết định cũ và rõ ràng thể hiện việc thay đổi, **ưu tiên quyết định mới nhất**.
5. Không kết hợp các giá trị cũ và mới nếu chúng mâu thuẫn nhau.
6. Không lấy giá trị đầu tiên xuất hiện nếu email sau đó đã thay đổi giá trị.
7. Không tự suy đoán thông tin mà khách hàng chưa cung cấp.
8. Khi xử lý ngày tương đối, phải tính toán dựa trên ngày hệ thống được cung cấp ở mục `CURRENT DATE`.
9. "Ngày mai" trong email này tương ứng với **18/07/2026**.
10. "Lùi lại 1 ngày" từ 18/07/2026 nghĩa là **19/07/2026** nếu hiểu theo nghĩa check-in trễ hơn một ngày.
11. Tuyệt đối không sử dụng 17/07/2026 làm ngày check-in chỉ vì đó là ngày hiện tại.
12. `durationNights` phải lấy giá trị cuối cùng sau mọi thay đổi của khách hàng.
13. Nếu khách hàng ban đầu nói 3 ngày nhưng sau đó nói "rút ngắn chuyến đi xuống còn 2 ngày", kết quả cuối cùng là `2`.
14. `roomType` chỉ thay đổi nếu email chứa một yêu cầu thay đổi loại phòng. Nếu không có thay đổi, giữ giá trị ban đầu.
15. Không được đưa thông tin giải thích hoặc lịch sử thay đổi vào JSON.
16. Kết quả chỉ chứa dữ liệu quyết định cuối cùng.

---

### OUTPUT CONSTRAINTS

* Chỉ trả về **một JSON object duy nhất**.
* Không trả về Markdown.
* Không sử dụng Markdown code fence.
* Không thêm ` ```json `.
* Không thêm lời chào.
* Không thêm lời giải thích.
* Không thêm nhận xét.
* Không thêm `JSON:`.
* Không thêm nội dung trước JSON.
* Không thêm nội dung sau JSON.
* Không tạo thêm field ngoài schema.
* Không đổi tên field.
* JSON phải parse được trực tiếp bằng Jackson.
* `checkInDate` phải có định dạng `dd/MM/yyyy`.
* `durationNights` phải là số nguyên.
* Nếu một trường thực sự không xác định được, sử dụng `null` nếu schema cho phép; không được tự bịa giá trị.

---

### FORMAT

Kết quả phải tuân thủ chính xác schema Java được cung cấp bởi:

{formatInstructions}

Chỉ trả về JSON thuần theo schema trên.

---

### EMAIL TO ANALYZE

{email}

### 2. Phân tích email mẫu

Email:

```text
Chào lễ tân, tôi tên là Minh. Tôi định đặt phòng Suite cho 3 ngày bắt đầu từ ngày mai.
À mà không, mai tôi bận đột xuất nên cho tôi check-in lùi lại 1 ngày nhé,
và tôi rút ngắn chuyến đi xuống còn 2 ngày thôi. Có gì liên hệ lại tôi.
```

AI phải xử lý theo thứ tự:

| Thông tin        | Quyết định ban đầu    | Quyết định cuối |
| ---------------- | --------------------- | --------------- |
| `guestName`      | Minh                  | **Minh**        |
| `roomType`       | Suite                 | **Suite**       |
| `checkInDate`    | Ngày mai = 18/07/2026 | **19/07/2026**  |
| `durationNights` | 3                     | **2**           |

Có một điểm quan trọng: đề bài ghi kết quả mong đợi `18/07/2026` nhưng lại mô tả **"ngày mai + 1"**. Với mốc **17/07/2026**, phép tính đúng là:

> Ngày mai = 18/07/2026 → lùi/trễ thêm 1 ngày = **19/07/2026**.

Vì vậy, nếu hiểu câu **"check-in lùi lại 1 ngày"** theo nghĩa khách đến muộn hơn một ngày, JSON logic nhất là:

```json
{
  "guestName": "Minh",
  "checkInDate": "19/07/2026",
  "durationNights": 2,
  "roomType": "Suite"
}
```

Nếu bài kiểm tra **bắt buộc** đáp án `18/07/2026`, thì cần sửa cách diễn đạt thành **"check-in vào ngày mai"** hoặc thay mốc ngày hiện tại cho phù hợp. Không nên viết Prompt yêu cầu AI cho ra một kết quả trái với phép tính thời gian được mô tả.

### 3. Minh chứng chạy thực tế

Không nên ghi một log là **"chạy thực tế"** nếu chưa thực sự gửi prompt qua model. Khi chạy với Ollama/Cloud LLM, có thể lưu log theo mẫu:

```text
========== PROMPT ==========
[ROLE]
Bạn là một AI chuyên xử lý và trích xuất dữ liệu đặt phòng...

[CURRENT DATE]
Hôm nay: 17/07/2026

[EMAIL]
Chào lễ tân, tôi tên là Minh. Tôi định đặt phòng Suite cho 3 ngày
bắt đầu từ ngày mai.
À mà không, mai tôi bận đột xuất nên cho tôi check-in lùi lại 1 ngày nhé,
và tôi rút ngắn chuyến đi xuống còn 2 ngày thôi.

[FORMAT INSTRUCTIONS]
{formatInstructions}

[STRICT OUTPUT]
Chỉ trả về JSON thuần...
========== END PROMPT ==========

========== MODEL RESPONSE ==========
{"guestName":"Minh","checkInDate":"19/07/2026","durationNights":2,"roomType":"Suite"}
========== END RESPONSE ==========
```

**Điểm cần nhớ của bài này:**

> **Đọc toàn bộ văn bản → phát hiện câu thay đổi → ưu tiên quyết định mới nhất → resolve ngày tương đối bằng current date → Structured Output → JSON thuần → `convert()`**.
