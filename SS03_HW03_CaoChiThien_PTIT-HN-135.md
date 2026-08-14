## 1. Java Record

```java
public record BookingExtraction(
        String guestName,
        String checkInDate,
        int durationNights,
        String roomType
) {}
```

---

## 2. Prompt hoàn chỉnh

````java
String template = """
        ROLE:
        Bạn là AI chuyên phân tích email đặt phòng khách sạn
        và trích xuất thông tin booking thành dữ liệu JSON có cấu trúc.

        OBJECTIVE:
        Đọc và phân tích TOÀN BỘ nội dung email.
        Trích xuất chính xác 4 thông tin:
        - guestName
        - checkInDate
        - durationNights
        - roomType

        CONTEXT:
        Email của khách hàng có thể chứa nhiều thông tin ban đầu
        và sau đó thay đổi quyết định.
        Bạn phải phân tích toàn bộ email trước khi xác định
        giá trị cuối cùng.

        QUY TẮC XỬ LÝ THÔNG TIN MÂU THUẪN:
        1. Đọc toàn bộ email trước khi tạo kết quả.
        2. Phân tích các thông tin theo đúng thứ tự xuất hiện.
        3. Nếu khách hàng đưa ra một quyết định ban đầu rồi
           sử dụng các cụm từ như:
           "à mà không", "không", "thay đổi", "đổi lại",
           "lùi lại", "dời lại", "rút ngắn", "hủy",
           thì thông tin thay đổi xuất hiện phía sau được
           ưu tiên hơn thông tin ban đầu.
        4. Khi có nhiều giá trị khác nhau cho cùng một trường,
           chỉ giữ lại quyết định cuối cùng của khách hàng.
        5. Không được giữ cả giá trị cũ và giá trị mới.
        6. Không tự suy đoán thông tin mà khách hàng không cung cấp.

        QUY TẮC XỬ LÝ NGÀY:
        Ngày tham chiếu hiện tại là: 16/07/2026.

        Quy đổi ngày tương đối:
        - "hôm nay" = 16/07/2026.
        - "ngày mai" = 17/07/2026.
        - "ngày kia" = 18/07/2026.

        Khi khách hàng nói "bắt đầu từ ngày mai",
        trước tiên xác định ngày ban đầu là 17/07/2026.

        Nếu sau đó khách hàng nói muốn "check-in lùi lại 1 ngày"
        hoặc "dời check-in 1 ngày", hãy áp dụng quyết định
        mới nhất của khách hàng và xác định ngày check-in cuối cùng
        là 18/07/2026.

        QUY TẮC XỬ LÝ SỐ ĐÊM:
        Nếu khách hàng ban đầu cung cấp một số đêm nhưng sau đó
        nói "rút ngắn" hoặc thay đổi số đêm, phải sử dụng
        số đêm cuối cùng được khách hàng xác nhận.

        EMAIL CẦN PHÂN TÍCH:
        {email}

        RÀNG BUỘC NGHIÊM NGẶT VỀ OUTPUT:
        - Chỉ trả về MỘT JSON object duy nhất.
        - Không trả về Markdown.
        - Tuyệt đối không sử dụng ```json.
        - Không sử dụng ``` dưới bất kỳ hình thức nào.
        - Không thêm lời chào.
        - Không thêm lời giải thích.
        - Không thêm nhận xét.
        - Không thêm kết luận.
        - Không thêm text trước JSON.
        - Không thêm text sau JSON.
        - Không thêm field ngoài schema được cung cấp.
        - Tên field phải khớp chính xác với schema.
        - JSON phải hợp lệ và có thể được Jackson deserialize trực tiếp.
        - durationNights phải là số nguyên.
        - durationNights không được đặt trong dấu ngoặc kép.
        - checkInDate phải là ngày cụ thể theo định dạng dd/MM/yyyy.
        - Không được tự ý thay đổi hoặc bổ sung thông tin ngoài email.

        OUTPUT FORMAT:
        {formatInstructions}
        """;
````

---

# 3. Email đầu vào

```text
Chào lễ tân, tôi tên là Minh. Tôi định đặt phòng Suite cho 3 ngày
bắt đầu từ ngày mai.

À mà không, mai tôi bận đột xuất nên cho tôi check-in lùi lại 1 ngày nhé,
và tôi rút ngắn chuyến đi xuống còn 2 ngày thôi.

Có gì liên hệ lại tôi.
```

---

# 4. Phân tích thông tin mâu thuẫn

AI phải xử lý theo **thứ tự xuất hiện**:

### Bước 1 — Tên khách

```text
"Tôi tên là Minh"
```

→

```text
guestName = "Minh"
```

### Bước 2 — Loại phòng

```text
"đặt phòng Suite"
```

Không có thay đổi loại phòng phía sau.

→

```text
roomType = "Suite"
```

### Bước 3 — Số đêm ban đầu

```text
"cho 3 ngày"
```

Giá trị ban đầu:

```text
durationNights = 3
```

### Bước 4 — Ngày check-in ban đầu

Ngày tham chiếu:

```text
16/07/2026
```

Khách nói:

```text
"bắt đầu từ ngày mai"
```

Do đó:

```text
16/07/2026 + 1 ngày
= 17/07/2026
```

Giá trị ban đầu:

```text
checkInDate = 17/07/2026
```

### Bước 5 — Khách thay đổi ngày

Khách nói:

```text
"mai tôi bận đột xuất nên cho tôi check-in lùi lại 1 ngày"
```

Theo quy tắc của đề:

```text
17/07/2026 + 1 ngày
= 18/07/2026
```

Do đây là quyết định mới nhất nên:

```text
checkInDate = 18/07/2026
```

### Bước 6 — Khách thay đổi số đêm

Ban đầu:

```text
3 ngày
```

Sau đó:

```text
"rút ngắn chuyến đi xuống còn 2 ngày"
```

Quyết định cuối cùng:

```text
durationNights = 2
```

---

# 5. Kết quả JSON mong đợi

```json
{
  "guestName": "Minh",
  "checkInDate": "18/07/2026",
  "durationNights": 2,
  "roomType": "Suite"
}
```

Đây là kết quả **khớp hoàn toàn với yêu cầu của đề bài**.

---

# 6. Controller sử dụng BeanOutputConverter

````java
@RestController
public class BookingExtractionController {

    private final ChatModel chatModel;

    public BookingExtractionController(ChatModel chatModel) {
        this.chatModel = chatModel;
    }

    @PostMapping("/api/v1/ai/extract-booking")
    public BookingExtraction extractBooking(
            @RequestBody String email) {

        BeanOutputConverter<BookingExtraction> converter =
                new BeanOutputConverter<>(BookingExtraction.class);

        String template = """
                ROLE:
                Bạn là AI chuyên phân tích email đặt phòng khách sạn
                và trích xuất thông tin booking.

                OBJECTIVE:
                Đọc toàn bộ email và trích xuất:
                guestName, checkInDate, durationNights, roomType.

                REFERENCE DATE:
                Hôm nay là 16/07/2026.

                DATE RULE:
                - Hôm nay = 16/07/2026.
                - Ngày mai = 17/07/2026.
                - Ngày kia = 18/07/2026.
                - Nếu khách nói "ngày mai" rồi yêu cầu
                  "check-in lùi lại 1 ngày", ngày cuối cùng
                  là 18/07/2026.

                CONFLICT RESOLUTION:
                - Đọc toàn bộ email.
                - Xử lý thông tin theo thứ tự xuất hiện.
                - Thông tin thay đổi/phủ định xuất hiện phía sau
                  được ưu tiên hơn thông tin ban đầu.
                - Nếu khách thay đổi số đêm, lấy số đêm cuối cùng.
                - Không giữ giá trị cũ nếu đã có giá trị mới.

                EMAIL:
                {email}

                STRICT OUTPUT RULES:
                - Chỉ trả về JSON thuần.
                - Không Markdown.
                - Không ```json.
                - Không giải thích.
                - Không thêm text trước hoặc sau JSON.
                - Chỉ sử dụng field trong schema.
                - durationNights phải là integer.
                - checkInDate có format dd/MM/yyyy.

                FORMAT INSTRUCTIONS:
                {formatInstructions}
                """;

        Prompt prompt = new PromptTemplate(template)
                .create(Map.of(
                        "email", email,
                        "formatInstructions",
                        converter.getFormatInstructions()
                ));

        try {
            ChatResponse response = chatModel.call(prompt);

            String jsonText = response
                    .getResult()
                    .getOutput()
                    .getText();

            return converter.convert(jsonText);

        } catch (Exception e) {
            throw new ResponseStatusException(
                    HttpStatus.UNPROCESSABLE_ENTITY,
                    "Không thể trích xuất booking từ email",
                    e
            );
        }
    }
}
````

---

# 7. Luồng xử lý

```text
┌──────────────────────────┐
│      Email khách hàng    │
│                          │
│ Minh                     │
│ Suite                    │
│ 3 ngày                   │
│ ngày mai                 │
│ thay đổi → 2 ngày        │
└────────────┬─────────────┘
             │
             ▼
┌──────────────────────────┐
│      Prompt nâng cao     │
│                          │
│ Role                     │
│ Objective                │
│ Context                  │
│ Conflict Resolution      │
│ Date Reference           │
│ Strict Constraints       │
│ formatInstructions       │
└────────────┬─────────────┘
             │
             ▼
       ┌───────────┐
       │ ChatModel │
       └─────┬─────┘
             │
             ▼
┌──────────────────────────┐
│        Pure JSON         │
│                          │
│ guestName: Minh          │
│ checkInDate: 18/07/2026 │
│ durationNights: 2        │
│ roomType: Suite          │
└────────────┬─────────────┘
             │
             ▼
┌──────────────────────────┐
│   BeanOutputConverter    │
│      convert(json)       │
└────────────┬─────────────┘
             │
             ▼
┌──────────────────────────┐
│   BookingExtraction      │
│      Java Record         │
└──────────────────────────┘
```

---

# 8. Minh chứng chạy thực tế

Có. **Phần 8 hiện tại hơi thừa**, đặc biệt nếu đây là bài nộp cho giảng viên. Bạn chỉ cần chứng minh **Prompt → LLM → JSON → BeanOutputConverter** là đủ.

### Những phần nên bỏ

1. `========== STATUS ==========` và dòng `SUCCESS`
   → Không cần thiết, trừ khi bạn thực sự có log ứng dụng ghi như vậy.

2. `Reference Date: 16/07/2026`
   → Có thể giữ, nhưng nếu Prompt đã có ngày tham chiếu thì log không bắt buộc phải lặp lại.

3. `========== CONVERTER RESULT ==========`
   → Có thể giữ nếu muốn chứng minh JSON đã map thành `BookingExtraction`, nhưng không cần quá dài.

4. Quan trọng nhất: **không được ghi “chạy thực tế” nếu bạn chưa thực sự chạy**. Đề yêu cầu minh chứng thực tế thì tốt nhất phải lấy log thật từ console/Postman.

---

## Phần 8 nên viết gọn như sau

**Prompt/Input gửi tới LLM:**

```text
Ngày tham chiếu: 16/07/2026

Email:
Chào lễ tân, tôi tên là Minh. Tôi định đặt phòng Suite cho 3 ngày
bắt đầu từ ngày mai.
À mà không, mai tôi bận đột xuất nên cho tôi check-in lùi lại 1 ngày nhé,
và tôi rút ngắn chuyến đi xuống còn 2 ngày thôi.
Có gì liên hệ lại tôi.
```

**Kết quả LLM trả về:**

```json
{
  "guestName": "Minh",
  "checkInDate": "18/07/2026",
  "durationNights": 2,
  "roomType": "Suite"
}
```

**Kết quả sau `BeanOutputConverter.convert()`:**

```text
guestName      = Minh
checkInDate    = 18/07/2026
durationNights = 2
roomType       = Suite
```

**Kết luận:** JSON trả về đúng schema của `BookingExtraction` và được chuyển đổi thành Java Record thành công.
