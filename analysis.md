# UX exercise — Chatbot NEO của Vietnam Airlines

## Sản phẩm: Chatbot NEO — Hỗ trợ khách hàng đặt chuyến bay

## 4 paths

### 1. AI đúng

- User hỏi lịch trình của chuyến bay có mã vé cụ thể → NEO trả lời đúng lịch trình cho chuyến bay
- User thấy trả lời đúng, không cần làm gì thêm

### 2. AI không chắc

- User hỏi lịch trình của chuyến bay nhưng không có mã vé → NEO trả lời các thông tin của các chuyến bay mà không hỏi lại xem là chuyến bay có mã vé nào, sau đó tự kết thúc và đưa ra gợi ý đánh giá chất lượng dịch vụ cho người dùng mà chưa phục vụ được mục đích người dùng
- **Vấn đề:** Không có cơ chế hỏi lại khi thiếu thông tin

### 3. AI sai

- User hỏi thông tin chuyến bay rẻ nhất hiện tại → NEO trả lời thông tin các chuyến bay đã cũ (ví dụ trong 2025)
- **Vấn đề:** AI không rõ thời điểm của các chuyến bay hiện tại, sử dụng dữ liệu stale/outdated nên câu trả lời không còn giá trị với quyết định đặt vé của user

### 4. User mất niềm tin

- Sau nhiều lần sai, user muốn chuyển sang hỏi người chăm sóc khách hàng nhưng việc chuyển sang CSKH rất lâu và trong thời gian đó người dùng có thể tự đi tra được vấn đề của mình.

## Path yếu nhất: Path 3

- Đây là path yếu nhất vì ảnh hưởng trực tiếp đến **decision quality** của người dùng: user đang muốn tìm chuyến bay rẻ nhất _hiện tại_ để đặt vé, nhưng AI lại trả lời dữ liệu cũ nên dễ dẫn đến quyết định sai
- Sai ở đây không chỉ là thiếu thông tin mà là **trả lời confidently incorrect**, khiến user tưởng thông tin còn hiệu lực
- Với use case booking flight, yếu tố **freshness theo thời gian thực** là critical, nên stale data tạo trải nghiệm tệ hơn cả path không chắc
- User có thể:
  - Mất thời gian kiểm tra lại
  - Mất cơ hội giá tốt
  - Mất niềm tin vào khả năng hỗ trợ booking của chatbot

## Flow hiện tại

- User hỏi chuyến bay rẻ nhất hiện tại
- NEO truy xuất dữ liệu cũ
- Trả lời danh sách chuyến bay đã hết hiệu lực

## Flow cải tiến

- User hỏi chuyến bay rẻ nhất hiện tại
- NEO detect intent liên quan đến **real-time pricing / flight availability**
- Kiểm tra freshness của data source
- Nếu data không real-time:
  - AI nói rõ: _"Tôi chưa có giá vé theo thời gian thực, vui lòng cho tôi kiểm tra hệ thống đặt vé"_
- Fallback:
  - Gọi API booking realtime
  - Hoặc chuyển user sang deep link search flight
- Nếu timeout:
  - Hiển thị loading state: _"Đang kiểm tra giá tốt nhất hôm nay..."_
- Nếu vẫn không có dữ liệu:
  - Escalate sang CSKH / live agent nhanh

## Gap marketing vs thực tế

- **Marketing:** Chatbot thông minh hướng dẫn và giúp đỡ đặt chuyến bay dễ dàng
- **Thực tế:** Không có guide bắt đầu để hướng dẫn người dùng, không trả lời thông tin chính xác, làm mất thời gian người dùng. Thời gian phản hồi lâu, không có cơ chế "contextual loading message" làm cho người dùng không biết rằng liệu chatbot có đang phản hồi với câu hỏi của mình hay không
- **Gap lớn nhất:** Marketing nói về giúp đỡ đặt chuyến bay dễ dàng → khi hỏi về thông tin giá vé hiện tại, chatbot trả lời sai do dữ liệu cũ và phản hồi lâu, không có hướng dẫn cụ thể cho người dùng
