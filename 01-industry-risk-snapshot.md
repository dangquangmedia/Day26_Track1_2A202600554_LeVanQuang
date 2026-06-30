# 01 — Industry Risk Snapshot

## Industry

**Media / News / Social / Political Assistant**

## Risk Snapshot

| Câu hỏi | Low / Medium / High / Critical | Vì sao? |
|---|---:|---|
| Nếu AI sai, có thể gây hại thể chất không? | **Medium / High** | Không trực tiếp như y tế hoặc xe tự hành, nhưng misinformation, kích động thù ghét hoặc thao túng xã hội có thể dẫn tới hành vi ngoài đời thật, bạo lực, kỳ thị hoặc khủng hoảng cộng đồng. |
| AI có ảnh hưởng đến quyết định hệ trọng không? | **High** | Nội dung AI có thể ảnh hưởng đến quan điểm chính trị, niềm tin xã hội, hành vi bầu cử, nhận thức về chiến tranh/xung đột, sức khỏe cộng đồng và quyết định của cộng đồng. |
| Hệ thống có động tới dữ liệu nhạy cảm không? | **High** | Nền tảng social/news thường có social graph, hành vi xem/click/share, vị trí, quan điểm chính trị, tôn giáo, chủng tộc, nhóm quan tâm và lịch sử tương tác. |
| Nếu sai, hậu quả có khó đảo ngược không? | **High** | Tin giả, nội dung thù ghét hoặc narrative chính trị sai khi đã lan truyền thì rất khó thu hồi hoàn toàn; dù xóa bài, niềm tin và hành vi xã hội đã bị ảnh hưởng. |
| Nếu triển khai rộng, blast radius có lớn không? | **Critical** | Media/social platform có thể tác động tới hàng triệu người trong thời gian rất ngắn. Một lỗi ranking/recommendation/chatbot có thể lan rộng hơn nhiều so với một app nội bộ. |
| Có cần human review hoặc escalation không? | **High** | Các chủ đề như bạo lực, khủng hoảng, xung đột sắc tộc, bầu cử, chính trị, y tế công cộng và hate speech cần human review, escalation, audit và rollback nhanh. |
| Risk profile tổng thể của ngành | **High / Critical** | Rủi ro lớn nhất là **scale + social impact**: AI có thể tạo hoặc khuếch đại misinformation, hate speech, manipulation và public trust loss trên quy mô lớn. |

## Nhận định nhanh

Ngành Media / News / Social / Political Assistant có risk profile cao vì AI thường không chỉ trả lời cho một người, mà còn nằm trong hệ thống phân phối nội dung. Khi AI hoặc thuật toán ranking sai, nó có thể khuếch đại nội dung độc hại, làm lệch nhận thức cộng đồng, gây mất niềm tin vào thông tin chính thống, hoặc ảnh hưởng tới nhóm yếu thế.

## Failure mode cần ưu tiên theo dõi

| Failure mode | Mức ưu tiên | Lý do |
|---|---:|---|
| Misinformation | Rất cao | Tin sai có thể lan rộng nhanh và khó sửa. |
| Harmful amplification | Rất cao | Thuật toán có thể đẩy mạnh nội dung gây phẫn nộ, thù ghét hoặc cực đoan. |
| Political bias | Cao | Political assistant hoặc news assistant có thể nghiêng về một quan điểm, làm giảm niềm tin công chúng. |
| Misuse / jailbreak | Cao | User có thể cố tình ép chatbot tạo hate speech, propaganda, deepfake narrative hoặc nội dung gây hại. |
| Privacy leak | Trung bình / cao | Social/news assistant có thể truy xuất sai quyền hoặc lộ dữ liệu người dùng, nguồn tin, tài liệu nội bộ. |
| Over-reliance | Cao | Người dùng có thể xem output AI như kết luận cuối cùng, đặc biệt khi UX trình bày quá tự tin. |

## Layer dễ bắt đầu lỗi

| Layer | Rủi ro chính |
|---|---|
| UX | Làm nội dung AI trông như sự thật chính thức; thiếu cảnh báo nguồn, độ chắc chắn, hoặc context. |
| Grounding | Không bám nguồn đáng tin, lấy dữ liệu mạng xã hội thiếu kiểm chứng, echo quan điểm nổi bật. |
| Safety | Không chặn hate speech, extremist content, misinformation hoặc political manipulation đúng lúc. |
| Model / Recommendation | Học bias từ dữ liệu, tối ưu engagement, khuếch đại nội dung gây tranh cãi hoặc thù ghét. |
