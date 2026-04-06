# Bài tập 2.1 đến 2.3

## Bài tập 2.1 — Độ Nhạy Của Temperature

### Câu hỏi
Gọi `call_openai` với các giá trị temperature `0.0`, `0.5`, `1.0` và `1.5` sử dụng prompt: **"Hãy kể cho tôi một sự thật thú vị về Việt Nam."**

Bạn nhận thấy quy luật gì qua bốn phản hồi? (2–3 câu)

Bạn sẽ đặt temperature bao nhiêu cho chatbot hỗ trợ khách hàng, và tại sao?

### Câu trả lời
Qua bốn phản hồi, có thể thấy khi `temperature` tăng thì cách diễn đạt trở nên linh hoạt, đa dạng và tự nhiên hơn, nhưng nội dung không còn ổn định tuyệt đối như ở mức thấp. Ở `temperature = 0.0`, câu trả lời có xu hướng an toàn, chi tiết và khá nhất quán, còn từ `0.5` đến `1.5` thì mô hình bắt đầu thay đổi chủ đề, cách nhấn mạnh và mức độ sáng tạo nhiều hơn. Nói ngắn gọn, `temperature` càng cao thì phản hồi càng phong phú hơn, nhưng cũng dễ dao động và kém nhất quán hơn.

Tôi sẽ đặt `temperature` khoảng **0.2 đến 0.3** cho chatbot hỗ trợ khách hàng. Vì loại chatbot này cần trả lời **ổn định, rõ ràng, nhất quán và ít ngẫu nhiên**, nên temperature thấp sẽ phù hợp hơn. Nếu để quá cao, câu trả lời có thể nghe tự nhiên hơn nhưng cũng dễ lan man, thay đổi cách diễn đạt quá nhiều hoặc trả lời không đủ chuẩn trong những tình huống cần độ chính xác.

---

## Bài tập 2.2 — Đánh Đổi Chi Phí

### Câu hỏi
Xem xét kịch bản: **10.000 người dùng hoạt động mỗi ngày**, mỗi người thực hiện **3 lần gọi API**, mỗi lần trung bình khoảng **350 token**.

Ước tính xem **GPT-4o đắt hơn GPT-4o-mini bao nhiêu lần** cho workload này.

Mô tả một trường hợp mà chi phí cao hơn của GPT-4o là xứng đáng, và một trường hợp GPT-4o-mini là lựa chọn tốt hơn.

### Câu trả lời
Với **10.000 người dùng hoạt động mỗi ngày**, mỗi người gọi API **3 lần**, mỗi lần trung bình **350 token**, tổng số token mỗi ngày là:

`10.000 × 3 × 350 = 10.500.000 token/ngày`

Dựa trên mức giá output token đã cho:
- **GPT-4o:** `$0.010 / 1K token`
- **GPT-4o-mini:** `$0.0006 / 1K token`

Chi phí mỗi ngày:
- **GPT-4o:** `10.500 × 0.010 = 105 USD/ngày`
- **GPT-4o-mini:** `10.500 × 0.0006 = 6.3 USD/ngày`

Như vậy, **GPT-4o đắt hơn GPT-4o-mini khoảng 16.7 lần**.

Chi phí cao hơn của **GPT-4o** là xứng đáng trong những trường hợp cần chất lượng phản hồi tốt hơn, lập luận mạnh hơn hoặc độ chính xác cao hơn, chẳng hạn như trợ lý chuyên môn, phân tích nội dung phức tạp, hỗ trợ ra quyết định hoặc chatbot xử lý các yêu cầu quan trọng từ khách hàng doanh nghiệp.

Ngược lại, **GPT-4o-mini** là lựa chọn tốt hơn cho các tác vụ khối lượng lớn, nhạy cảm về chi phí và không yêu cầu suy luận quá sâu, ví dụ như chatbot FAQ, trả lời câu hỏi phổ biến, phân loại nội dung hoặc hỗ trợ khách hàng cơ bản ở quy mô lớn.

---

## Bài tập 2.3 — Trải Nghiệm Người Dùng với Streaming

### Câu hỏi
Streaming quan trọng nhất trong trường hợp nào, và khi nào thì non-streaming lại phù hợp hơn? (1 đoạn văn)

### Câu trả lời
Streaming quan trọng nhất trong những tình huống người dùng phải chờ phản hồi tương đối lâu hoặc cần cảm giác hệ thống đang “trả lời ngay”, chẳng hạn như chatbot hội thoại, trợ lý hỗ trợ khách hàng hoặc các tác vụ sinh nội dung dài. Khi token xuất hiện dần dần, người dùng sẽ thấy trải nghiệm mượt hơn, ít cảm giác bị chờ đợi và tương tác tự nhiên hơn. Ngược lại, non-streaming phù hợp hơn khi phản hồi ngắn, cần hiển thị đầy đủ một lần hoặc khi hệ thống cần xử lý xong toàn bộ kết quả trước khi trả về, ví dụ như trả lời FAQ ngắn, xuất kết quả đã định dạng hoàn chỉnh hoặc các tác vụ mà tính nhất quán của toàn bộ output quan trọng hơn tốc độ cảm nhận.
