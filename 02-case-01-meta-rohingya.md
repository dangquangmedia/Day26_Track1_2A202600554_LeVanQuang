# 02 — Case 01: Meta/Facebook và Rohingya ở Myanmar

## Brief Case

| Field | Nội dung |
|---|---|
| Tên case | **Meta/Facebook và Rohingya ở Myanmar** |
| Ngành | Media / News / Social / Political Assistant |
| Tổ chức / sản phẩm | Meta / Facebook |
| Use case AI | Ranking, recommendation, news feed và hệ thống phân phối nội dung trên mạng xã hội. |
| Thời điểm | Đỉnh điểm liên quan đến bạo lực năm 2017; báo cáo Amnesty International công bố năm 2022. |
| Case xảy ra chuyện gì? | Amnesty International kết luận rằng hệ thống thuật toán và mô hình kinh doanh dựa trên engagement của Meta/Facebook đã góp phần khuếch đại nội dung thù ghét chống người Rohingya ở Myanmar. Nội dung thù ghét và kích động được lan truyền trong bối cảnh căng thẳng sắc tộc và bạo lực ngoài đời thật. |
| Stakeholder bị ảnh hưởng | Người Rohingya, cộng đồng Myanmar, người dùng Facebook, tổ chức nhân quyền, Meta, xã hội quốc tế. |
| Số liệu chính | Amnesty cho biết bạo lực năm 2017 đã đẩy **hơn 700.000 người Rohingya** phải chạy sang Bangladesh. |
| Trích nguồn ngắn | Amnesty International viết rằng các thuật toán nguy hiểm và việc theo đuổi lợi nhuận của Meta đã “substantially contributed” vào các tội ác chống người Rohingya năm 2017. |
| Nguồn 1 | Amnesty International, “Myanmar: Facebook’s systems promoted violence against Rohingya; Meta owes reparations”, 29/09/2022. |
| Nguồn 2 | PBS NewsHour, “Amnesty report finds Facebook amplified hate ahead of Rohingya massacre in Myanmar”, 29/09/2022. |
| Ghi chú độ tin cậy | Amnesty là nguồn nhân quyền có báo cáo điều tra; PBS là nguồn secondary để đối chiếu. Cần ghi rõ đây là phân tích vai trò khuếch đại của nền tảng, không phải nói AI là nguyên nhân duy nhất của bạo lực. |

## Harm Map Worksheet

| High-risk moment | Stakeholder bị ảnh hưởng | Failure mode | Layer bắt đầu lỗi | Harm xảy ra là gì? | Harm lens | Severity | Scale | Probability | Frequency | Vì sao? |
|---|---|---|---|---|---|---|---|---|---|---|
| Thuật toán news feed/ranking ưu tiên nội dung gây phẫn nộ, thù ghét hoặc kích động trong bối cảnh xung đột sắc tộc. | Người Rohingya; cộng đồng Myanmar; người dùng Facebook; tổ chức xã hội dân sự. | Misinformation; harmful amplification; bias/fairness; safety failure. | Model / Recommendation + Safety + UX. | Nội dung thù ghét được khuếch đại, làm tăng định kiến, mất nhân phẩm của nhóm yếu thế, có thể góp phần vào bạo lực xã hội ngoài đời thật. | Misinformation; dignity loss; injury; social harm. | **Critical** | **High** | **Medium** | **High** | Severity critical vì có liên hệ tới bạo lực và di dời quy mô lớn. Scale high vì Facebook là nền tảng phân phối lớn. Probability medium vì không phải nội dung nào cũng gây hại, nhưng trong bối cảnh xã hội căng thẳng, rủi ro tăng mạnh. Frequency high vì ranking/recommendation hoạt động liên tục. |

## Phân tích theo system layer

| Layer | Vấn đề |
|---|---|
| UX | Người dùng nhìn thấy nội dung trong feed như nội dung xã hội bình thường, ít friction trước khi share hoặc react. |
| Grounding | Nội dung user-generated không nhất thiết có nguồn kiểm chứng, dễ lan truyền rumor, propaganda hoặc hate speech. |
| Safety | Hệ thống moderation theo ngôn ngữ/bối cảnh địa phương không đủ mạnh để xử lý nội dung thù ghét trong thời điểm nhạy cảm. |
| Model / Recommendation | Thuật toán tối ưu engagement có thể ưu tiên nội dung gây tức giận, sợ hãi hoặc phân cực. |

## Nếu là team sản phẩm, nên sửa gì trước?

1. Tăng cường local-language moderation và reviewer hiểu bối cảnh địa phương.
2. Tạo crisis mode cho quốc gia/khu vực có xung đột: giảm ranking nội dung thù ghét, rumor, chính trị cực đoan.
3. Audit thuật toán recommendation theo harm lens, không chỉ theo engagement.
4. Gắn warning và friction trước khi share nội dung chưa kiểm chứng trong khủng hoảng.
5. Transparency report riêng cho khu vực rủi ro cao: volume nội dung bị gỡ, thời gian xử lý, loại vi phạm.

## Nguồn

- Amnesty International: https://www.amnesty.org/en/latest/news/2022/09/myanmar-facebooks-systems-promoted-violence-against-rohingya-meta-owes-reparations-new-report/
- PBS NewsHour: https://www.pbs.org/newshour/world/amnesty-report-finds-facebook-amplified-hate-ahead-of-rohingya-massacre-in-myanmar
