# Bài 4 · Team Health & Growth Plan

> Kế hoạch 1 trang cho giai đoạn 30 ngày chuẩn bị và chạy pilot (14/12/2026 – 12/01/2027). Điểm cá nhân chi tiết nằm trong [phiếu nháp](../working/04-diem-ca-nhan.md).
>
> **Ghi chú giả định:** Dự án chatbot học vụ là đề giả định nên bảng điểm bên dưới là mức nền giả định bám sát hiện trạng Bài 1–3. Nhóm sẽ xác minh lại bằng một vòng chấm độc lập sau tuần đầu pilot (25/12/2026) cùng số liệu nhật ký thực tế.

## Hiện trạng

| Khía cạnh | Điểm từng người (Hải / Duy / Bảo) | Trung bình | Thấp – cao | Ghi chú / bằng chứng quan sát |
| --- | --- | ---: | --- | --- |
| Chất lượng AI | 4 / 4 / 2 | 3,3 | 2 – 4 | Bot trích dẫn được văn bản quy chế công khai khi thử nội bộ, nhưng chưa có chuyên viên học vụ chấm chéo bộ 50 câu test nên còn rủi ro diễn giải sai điều kiện đăng ký. |
| Tiến độ | 2 / 3 / 2 | 2,3 | 2 – 3 | Chậm nhất trong 4 khía cạnh: chưa có quyết định phê duyệt phạm vi pilot, chưa có đầu mối học vụ và còn chờ Phòng CNTT phản hồi về quyền đọc dữ liệu. |
| Tinh thần team | 4 / 4 / 3 | 3,7 | 3 – 4 | Nhóm phối hợp rõ vai (điều phối – kỹ thuật – kiểm thử), trao đổi thẳng thắn; tuy nhiên chưa thống nhất tiêu chí "đủ an toàn để mở pilot". |
| Tốc độ ra sản phẩm | 3 / 3 / 2 | 2,7 | 2 – 3 | Sửa cấu hình nội bộ nhanh nhưng vòng đưa bản sửa ra thử nghiệm bị nghẽn do thiếu bộ kiểm thử chuẩn và ngưỡng chuyển tiếp đã thống nhất. |

**Chỗ điểm lệch nhiều nhất và điều nhóm rút ra:** **Chất lượng AI** lệch nhiều nhất (**2 điểm**, từ 2 đến 4). Hải và Duy chấm 4 vì đánh giá theo khả năng kỹ thuật trích dẫn đúng văn bản nguồn, trong khi Bảo (phụ trách kiểm thử) chấm 2 vì đánh giá theo rủi ro nghiệp vụ khi sinh viên làm theo câu diễn giải sai điều kiện đăng ký. **Điều rút ra:** nhóm đang dùng hai thước đo khác nhau ("trích được nguồn" và "đủ chuẩn nghiệp vụ để sinh viên làm theo an toàn"), cần chốt ngay một bộ kiểm thử chung do chuyên viên học vụ xác nhận trước khi mở pilot.

## Kế hoạch 30 ngày (14/12/2026 – 12/01/2027)

| 3 điều cần cải thiện | Việc thực hiện trong 30 ngày | Người phụ trách | Hạn & dấu hiệu hoàn thành (cách đo) |
| --- | --- | --- | --- |
| Khơi thông phê duyệt pilot & luồng dữ liệu | Trình Trưởng phòng Đào tạo duyệt phạm vi pilot, điều kiện dừng và chỉ định 1 đầu mối học vụ; gửi sơ đồ luồng dữ liệu chỉ đọc quy chế công khai cho Phòng CNTT. | Đoàn Công Hải *(Hà Lê Duy hỗ trợ sơ đồ)* | **Hạn: 18/12/2026.** Có xác nhận phạm vi pilot, tên 1 chuyên viên đầu mối học vụ và phản hồi của Phòng CNTT về cấu hình chỉ đọc văn bản công khai. |
| Thống nhất thước đo chất lượng câu trả lời | Phối hợp chuyên viên đầu mối soạn và chấm bộ 50 câu kiểm thử quy chế, chốt ngưỡng chuyển tiếp câu khó hoặc liên quan hồ sơ cá nhân. | Nguyễn Thiên Bảo *(phối hợp Hà Lê Duy & học vụ)* | **Hạn: 25/12/2026.** 50/50 câu có đáp án chuẩn được chuyên viên xác nhận; 0 lỗi diễn giải sai điều kiện đăng ký ở vòng chạy kiểm thử trước khi mở rộng pilot. |
| Chuẩn hóa vòng sửa lỗi & diễn tập tạm dừng | Thiết lập nhật ký đếm số câu chuyển tiếp/ngày, tổ chức 1 buổi diễn tập quy trình tạm dừng – đính chính, và họp rà trở ngại 15 phút mỗi tuần. | Hà Lê Duy & Nguyễn Thiên Bảo *(Hải giữ quyền A dừng)* | **Hạn: 12/01/2027.** Có biên bản 1 lượt diễn tập dừng bot thành công, 4 bản tổng hợp tuần ghi số câu chuyển tiếp/ngày và 100% lỗi phát hiện đều có mốc sửa. |

## Năng lực cần nâng và vị trí bổ sung

- **Một năng lực cần nâng cho một vai trò:** Vai trò **Kiểm thử và theo dõi (Nguyễn Thiên Bảo)** trên trục **Governance**, từ mức **L1 (AI Literate)** hướng tới **L2 (AI Practitioner)**. *Hoạt động phát triển cụ thể:* trực tiếp thiết kế tiêu chí chấm bộ 50 câu quy chế cùng chuyên viên học vụ, xây biểu mẫu nhật ký sự cố và chủ trì 1 lượt diễn tập kích hoạt điều kiện tạm dừng – đính chính theo bảng RACI ở Bài 2.
- **Một vị trí cần tuyển hoặc hỗ trợ:** **Chuyên viên đầu mối học vụ — hợp tác với Phòng Đào tạo** *(khớp vị trí ưu tiên số 1 ở Bài 3)*. *Lý do:* đây là nút thắt trực tiếp gây lệch đánh giá Chất lượng AI và làm chậm Tiến độ (2,3/5); có đầu mối ngay giúp thẩm định đáp án quy chế, giữ ngưỡng chuyển tiếp trong sức tải và mở khóa pilot an toàn trước khi tính đến mở rộng hạ tầng hay vận hành.
