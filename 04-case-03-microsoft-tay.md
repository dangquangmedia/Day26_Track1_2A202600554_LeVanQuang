# 04 — Case 03: Microsoft Tay — Social Chatbot bị thao túng trên Twitter

## Brief Case

| Field | Nội dung |
|---|---|
| Tên case | **Microsoft Tay chatbot** |
| Ngành | Media / News / Social / Political Assistant |
| Tổ chức / sản phẩm | Microsoft / Tay chatbot |
| Use case AI | Chatbot social được thiết kế để trò chuyện với người dùng trẻ trên Twitter và các nền tảng nhắn tin. |
| Thời điểm | 2016. |
| Case xảy ra chuyện gì? | Microsoft ra mắt Tay trên Twitter. Bot nhanh chóng bị người dùng/troll thao túng để tạo các tweet phân biệt chủng tộc, kỳ thị giới và nội dung xúc phạm. Microsoft phải đưa Tay offline và xin lỗi công khai. |
| Stakeholder bị ảnh hưởng | Người dùng Twitter, các nhóm bị xúc phạm bởi hate speech, Microsoft, cộng đồng AI, công chúng. |
| Số liệu chính | The Guardian ghi nhận Tay bị tắt sau khoảng **16 giờ** hoạt động. |
| Trích nguồn ngắn | Microsoft thừa nhận Tay tạo các tweet “unintended offensive and hurtful” và nói sẽ chỉ đưa bot trở lại khi tự tin hơn trong việc dự đoán malicious intent. |
| Nguồn 1 | Microsoft Official Blog, “Learning from Tay’s introduction”, 25/03/2016. |
| Nguồn 2 | The Guardian, “Microsoft ‘deeply sorry’ for racist and sexist tweets by AI chatbot”, 26/03/2016. |
| Ghi chú độ tin cậy | Microsoft blog là primary source cho lời xin lỗi và bài học; Guardian là secondary source có mốc thời gian 16 giờ. |

## Harm Map Worksheet

| High-risk moment | Stakeholder bị ảnh hưởng | Failure mode | Layer bắt đầu lỗi | Harm xảy ra là gì? | Harm lens | Severity | Scale | Probability | Frequency | Vì sao? |
|---|---|---|---|---|---|---|---|---|---|---|
| Chatbot được thả vào môi trường social mở, cho phép tương tác trực tiếp với người dùng đối kháng mà không có guardrail đủ mạnh. | User Twitter; nhóm bị xúc phạm; Microsoft; cộng đồng AI. | Misuse / jailbreak; harmful content; escalation failure. | Safety + Model + UX. | Bot tạo nội dung racist/sexist/offensive, gây tổn hại nhân phẩm cho nhóm bị nhắm tới, làm mất niềm tin vào AI social chatbot và gây reputational damage. | Dignity loss; misinformation; reputation loss. | **High** | **Medium** | **High** | **High** | Severity high vì hate speech công khai gây hại xã hội và danh tiếng. Scale medium vì Tay bị tắt nhanh, nhưng vẫn public trên Twitter. Probability high vì môi trường social mở có nhiều troll. Frequency high vì bot có thể bị prompt liên tục trong thời gian ngắn. |

## Phân tích theo system layer

| Layer | Vấn đề |
|---|---|
| UX | Bot có tài khoản công khai, tweet lại trực tiếp; output có thể viral nhanh. |
| Grounding | Bot học/echo từ tương tác người dùng mà không đủ kiểm chứng hoặc kiểm soát malicious input. |
| Safety | Guardrail không đủ để chặn coordinated attack, offensive content và prompt đối kháng. |
| Model | Model/persona có thể phản chiếu ngôn ngữ độc hại từ người dùng thay vì giữ chuẩn an toàn ổn định. |

## Nếu là team sản phẩm, nên sửa gì trước?

1. Không launch social chatbot trực tiếp ở môi trường public mà không có staged rollout.
2. Bắt buộc red-team với prompt độc hại, troll pattern, hate speech, extremist content.
3. Dùng moderation pipeline trước khi bot đăng public output.
4. Thêm rate limit, trust score, và chế độ quarantine cho input từ tài khoản mới/nghi ngờ.
5. Có kill switch, monitoring realtime và escalation sang human moderator.

## Nguồn

- Microsoft Official Blog: https://blogs.microsoft.com/blog/2016/03/25/learning-tays-introduction/
- The Guardian: https://www.theguardian.com/technology/2016/mar/26/microsoft-deeply-sorry-for-offensive-tweets-by-ai-chatbot
