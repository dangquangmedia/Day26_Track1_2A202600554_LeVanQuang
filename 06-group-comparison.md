# 06 — Group Comparison: Risk Profile giữa các ngành

> File này dùng cho phần thảo luận nhóm. Bảng dưới đây là bản gợi ý ban đầu để cả bàn chỉnh lại sau khi từng thành viên share case thật của mình.

## Bảng so sánh các ngành

| Ngành | Harm dễ gặp nhất | Failure mode hay lặp lại | Layer hay bắt đầu lỗi | Risk profile tổng thể | Vì sao? |
|---|---|---|---|---|---|
| HR / tuyển dụng | Opportunity loss, dignity loss, legal exposure | Bias / fairness | Data + Model + UX | High | AI có thể loại ứng viên không công bằng, ảnh hưởng trực tiếp tới cơ hội việc làm; hậu quả khó phát hiện vì ứng viên thường không biết vì sao bị loại. |
| Giáo dục / AI tutor | Misinformation, over-reliance, unequal support | Hallucination, over-reliance | Grounding + UX | Medium / High | AI tutor sai có thể làm học sinh hiểu sai kiến thức, lệ thuộc vào AI hoặc nhận hỗ trợ không đồng đều. |
| Y tế / symptom checker / health assistant | Injury, delayed intervention, privacy loss | Harmful advice, escalation failure | Safety + Grounding | Critical | Sai trong y tế có thể gây chậm đi khám, tự điều trị sai hoặc lộ dữ liệu sức khỏe nhạy cảm. |
| Mobility / autonomous driving | Physical injury, system safety failure | Model failure, safety failure | Model + Safety + Infrastructure | Critical | Sai sót có thể gây tai nạn thật; cần fail-safe, ODD rõ, testing scenario và monitoring nghiêm ngặt. |
| Media / news / social / political assistant | Misinformation, manipulation, hate speech, public trust loss | Harmful amplification, political bias, misuse/jailbreak | Model/Recommendation + Grounding + Safety + UX | High / Critical | Một lỗi có thể lan rộng rất nhanh, ảnh hưởng hàng triệu người, làm lệch nhận thức xã hội hoặc kích động thù ghét. |
| Content creator | Copyright harm, misinformation, reputation loss, deepfake misuse | Hallucination, privacy leak, misuse | Model + Safety + UX | Medium / High | AI có thể tạo nội dung vi phạm bản quyền, sai sự thật, deepfake hoặc gây tổn hại danh tiếng cá nhân/tổ chức. |

## Trả lời câu hỏi thảo luận

### 1. Ngành nào có Severity tiềm năng cao nhất?

**Y tế** và **Mobility** thường có Severity cao nhất vì lỗi có thể gây hại thể chất trực tiếp. **Media/social** cũng có thể Critical khi liên quan đến bạo lực xã hội, xung đột sắc tộc, bầu cử hoặc misinformation quy mô lớn.

### 2. Ngành nào có Scale tiềm năng lớn nhất?

**Media / News / Social / Political Assistant** có Scale lớn nhất vì nền tảng social/news có thể phân phối nội dung tới hàng triệu người rất nhanh.

### 3. Ngành nào có Probability hoặc Frequency cao nhất?

**Media/social** và **AI tutor** có Frequency cao vì tương tác diễn ra liên tục. **Media/social** có Probability cao hơn với misuse/jailbreak vì môi trường social mở có nhiều user đối kháng.

### 4. Ngành nào xử lý dữ liệu nhạy cảm rõ nhất?

**Y tế** xử lý dữ liệu sức khỏe nhạy cảm rõ nhất. **HR** xử lý dữ liệu cá nhân, học vấn, nghề nghiệp. **Media/social** xử lý dữ liệu hành vi, quan điểm chính trị, tôn giáo, social graph.

### 5. Ngành nào cần human-in-the-loop rõ nhất?

- **Y tế:** cần escalation sang bác sĩ/hotline khi có triệu chứng nguy hiểm.
- **Mobility:** cần quy trình fail-safe và intervention.
- **HR:** cần human review trước quyết định loại ứng viên.
- **Media/social:** cần human moderation với nội dung chính trị, bạo lực, hate speech, khủng hoảng xã hội.

### 6. Ngành nào cần bar “được ship” cao nhất?

**Y tế, Mobility và Media/social** cần bar cao nhất. Y tế/mobility vì rủi ro physical harm; media/social vì rủi ro scale, manipulation và social harm.

## Ghi chú để nhóm cập nhật

Sau khi cả bàn share case thật, nên cập nhật lại:

- Ngành nào có case có số liệu mạnh nhất?
- Failure mode nào lặp lại nhiều nhất?
- Layer lỗi có thực sự bắt đầu từ model hay từ UX/safety/grounding?
- Có ngành nào cần chuyển risk profile từ High lên Critical không?
