# Day 24 Track 1 — Media / News / Social / Political Assistant

## Chủ đề

**Industry:** Media / News / Social / Political Assistant  
**Mục tiêu:** phân tích rủi ro AI trong truyền thông, mạng xã hội, news assistant và political assistant bằng case study thật + Harm Map.

## Case được chọn

1. **Meta/Facebook và Rohingya ở Myanmar**  
   Trọng tâm: thuật toán social/recommendation có thể khuếch đại hate speech và bạo lực xã hội.

2. **Grok trên X: political bias và harmful output**  
   Trọng tâm: chatbot tích hợp trong nền tảng social có thể phản ánh quan điểm chủ sở hữu, echo nội dung cực đoan, tạo mất niềm tin công chúng.

3. **Microsoft Tay: social chatbot bị thao túng trên Twitter**  
   Trọng tâm: AI social chatbot thiếu guardrail, bị người dùng lạm dụng để tạo nội dung thù ghét.

## Cấu trúc repo

```text
Day24-Track1-MaHV-HoVaTen/
├── README.md
├── 01-industry-risk-snapshot.md
├── 02-case-01-meta-rohingya.md
├── 03-case-02-grok-x-political-bias.md
├── 04-case-03-microsoft-tay.md
├── 05-industry-risk-pattern.md
├── 06-group-comparison.md
└── sources.md
```

## Main risk pattern

AI trong media/social có rủi ro lớn vì lỗi không chỉ dừng ở một câu trả lời sai. Khi hệ thống được đặt trong nền tảng có hàng triệu người dùng, lỗi có thể lan rộng thành misinformation, hate speech, political bias, manipulation hoặc social harm. Pattern chung của các case là: hệ thống tối ưu tương tác nhanh, thiếu guardrail đủ mạnh, thiếu human review ở moment nhạy cảm, và UX làm nội dung AI trông có vẻ đáng tin. Vì vậy, ngành này cần bar “được ship” cao, đặc biệt với chủ đề chính trị, xung đột xã hội, bạo lực, nhóm yếu thế và thông tin công cộng.

## Cách dùng file này

- Thay `MaHV-HoVaTen` bằng mã học viên và họ tên thật trước khi nộp.
- Kiểm tra lại link nguồn trong `sources.md` trước khi submit.
- Không đưa API key, token, credential hoặc dữ liệu cá nhân nhạy cảm vào repo.
