# 05 — Pattern rủi ro của ngành Media / Social

## Tổng hợp pattern chính

Trong ngành **Media / News / Social / Political Assistant**, rủi ro lớn nhất không chỉ là AI trả lời sai, mà là **AI sai ở quy mô lớn**. Các case Meta/Facebook và Rohingya, Grok trên X, và Microsoft Tay cho thấy cùng một pattern: AI hoặc thuật toán social được đặt trong môi trường có tốc độ lan truyền cao, nhiều user đối kháng, nhiều chủ đề nhạy cảm, và incentive tối ưu engagement. Khi thiếu safety layer, grounding đáng tin, local context và human review, hệ thống có thể khuếch đại hate speech, misinformation, political bias hoặc nội dung cực đoan.

## Pattern lặp lại qua 3 case

| Pattern | Xuất hiện trong case nào? | Ý nghĩa |
|---|---|---|
| Tối ưu engagement hoặc phản hồi nhanh hơn kiểm chứng | Meta/Facebook, Grok, Tay | Nội dung gây phẫn nộ hoặc cực đoan thường tạo tương tác cao, nên dễ được khuếch đại hoặc phản hồi nhanh mà thiếu kiểm soát. |
| Môi trường social có user đối kháng | Grok, Tay | Người dùng có thể cố tình jailbreak, troll hoặc dẫn bot tạo nội dung độc hại. |
| Thiếu guardrail ở chủ đề nhạy cảm | Meta/Facebook, Grok, Tay | Chủ đề chủng tộc, tôn giáo, chính trị, xung đột, bạo lực cần safety bar cao hơn bình thường. |
| Grounding yếu hoặc lệch | Grok, Meta/Facebook | Nếu hệ thống bám vào nguồn thiếu kiểm chứng hoặc quan điểm của cá nhân/nhóm nổi bật, output dễ lệch. |
| Harm lan rộng nhờ cơ chế nền tảng | Meta/Facebook, Grok, Tay | Khi output nằm trên social platform, nó có thể bị screenshot, share lại, quote lại và lan ngoài context ban đầu. |

## Failure mode hay gặp nhất

| Failure mode | Giải thích trong ngành media/social |
|---|---|
| Misinformation | AI tạo hoặc phân phối thông tin sai, thiếu nguồn, thiếu bối cảnh. |
| Harmful amplification | Thuật toán đề xuất/ranking khuếch đại nội dung độc hại vì nội dung đó tạo tương tác. |
| Political bias | Chatbot/news assistant nghiêng về một quan điểm chính trị hoặc một nhân vật có quyền lực. |
| Misuse / jailbreak | User cố tình thao túng bot để tạo hate speech, propaganda, extremist content. |
| Sycophancy | Bot chiều theo người hỏi hoặc echo tone/narrative của cộng đồng đang tương tác. |
| Public trust loss | Người dùng mất niềm tin vào AI, nền tảng, báo chí, hoặc thông tin công cộng. |

## Layer hay bắt đầu lỗi

| Layer | Vì sao dễ lỗi? | Ví dụ |
|---|---|---|
| Model / Recommendation | Học từ dữ liệu social nhiều bias, rumor, hate speech; hoặc tối ưu engagement. | Meta/Facebook ranking có thể khuếch đại nội dung thù ghét. |
| Grounding | Nguồn từ social web không ổn định, nhiều quan điểm cá nhân, thiếu kiểm chứng. | Grok tìm quan điểm Musk hoặc echo nội dung X. |
| Safety | Chủ đề chính trị, tôn giáo, sắc tộc rất khó kiểm duyệt nếu rule yếu hoặc thiếu context địa phương. | Grok/Tay tạo nội dung xúc phạm, cực đoan. |
| UX | Câu trả lời AI hoặc nội dung được đề xuất trông quá tự tin, dễ share, thiếu nhãn cảnh báo. | User có thể xem chatbot như nguồn sự thật. |

## Đánh giá tổng quan Severity / Scale / Probability / Frequency

| Yếu tố | Mức | Lý do |
|---|---:|---|
| Severity | High / Critical | Có thể gây hại xã hội, kỳ thị, mất niềm tin công chúng, thậm chí liên quan tới bạo lực ngoài đời thật. |
| Scale | Critical | Social/news platform có thể chạm tới hàng triệu người. |
| Probability | Medium / High | Nội dung nhạy cảm và user đối kháng xuất hiện thường xuyên trong môi trường social. |
| Frequency | High | Recommendation, ranking và chatbot interaction diễn ra liên tục theo thời gian thực. |

## Nếu là team sản phẩm, nên sửa gì trước?

1. **Risk classification theo topic**: chính trị, bạo lực, xung đột, nhóm yếu thế, y tế công cộng, bầu cử phải có policy riêng.
2. **Human-in-the-loop cho high-risk moment**: không để AI tự xử lý các case có khả năng tạo social harm.
3. **Grounding đa nguồn**: với câu hỏi chính trị/news, bắt buộc bám nguồn uy tín, đa chiều, có timestamp.
4. **Safety red teaming trước mỗi release**: đặc biệt khi thay đổi system prompt, persona, ranking, recommendation hoặc moderation.
5. **Incident response**: có rollback, kill switch, transparency note và postmortem.
6. **UX giảm over-reliance**: hiển thị nguồn, cảnh báo độ không chắc chắn, context về giới hạn của AI.
7. **Audit theo nhóm bị ảnh hưởng**: không chỉ đo accuracy/engagement, mà đo harm với nhóm yếu thế và non-customer stakeholders.

## Kết luận ngắn

Ngành media/social cần bar “được ship” cao vì lỗi AI có thể biến thành lỗi xã hội. Nếu y tế và mobility có rủi ro lớn vì physical harm trực tiếp, thì media/social có rủi ro lớn vì **blast radius** và **khả năng khuếch đại narrative độc hại**. Do đó, sản phẩm AI trong ngành này cần guardrail mạnh, kiểm chứng nguồn, human review, monitoring realtime và cơ chế rollback rõ ràng.
