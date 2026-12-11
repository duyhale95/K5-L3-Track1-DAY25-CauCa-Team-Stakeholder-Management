# Bài 3 · Thiết kế AI team

- **Giai đoạn** · Chuẩn bị pilot chatbot học vụ tại một khoa.
- **Cấu trúc tập trung** · Một nhóm ba người phối hợp với học vụ để dùng chung nguồn quy chế, bộ kiểm thử và điều kiện dừng. Quyết định sửa bot và xử lý lỗi có một đầu mối. Để tránh diễn giải sai quy chế, nhóm cần một chuyên viên xác nhận đáp án và ngưỡng chuyển tiếp.
- **Loại team theo Team Topologies** · *Stream-aligned*, vì nhóm phụ trách toàn bộ luồng hỗ trợ học vụ. **Mục tiêu sở hữu** là đưa vào pilot chatbot trả lời có trích dẫn và chuyển câu cần người xử lý. Team phụ trách từ cập nhật nguồn, kiểm thử đến vận hành và tạm dừng.

## Sơ đồ và vai trò

**Đã có** ba thành viên theo [TEAM.md](../../TEAM.md). Sơ đồ ghi phân vai kỹ thuật giả định. Nhóm sẽ xác nhận với từng thành viên trước pilot và kiểm tra bằng một lượt chạy bộ test, chuyển câu và diễn tập dừng bot.

```mermaid
flowchart LR
    subgraph Cauca["Team Cauca · phân vai pilot"]
        Hai["Hải · điều phối và chịu trách nhiệm dừng"]
        Duy["Duy · kỹ thuật chatbot"]
        TV3["Thành viên 3 · kiểm thử và theo dõi"]
        Hai --> Duy
        Duy <-->|"Lỗi và bản sửa"| TV3
    end
    HocVu["Thiếu ngay · đầu mối học vụ"] <-->|"Đáp án và ngưỡng chuyển tiếp"| TV3
    BaoMat["Cần trong 6 tháng · hạ tầng và bảo mật"] -->|"Rà truy cập dữ liệu"| Duy
    VanHanh["Cần trong 6 tháng · vận hành"] -->|"Giám sát và ứng trực"| Hai
```

## Thứ tự bổ sung 3 vị trí

| Thứ tự | Vị trí | Tự tuyển / thuê ngoài / hợp tác | Vì sao cần lúc này |
| ---: | --- | --- | --- |
| 1 | Chuyên viên đầu mối học vụ · thiếu hiện tại | Hợp tác với Phòng Đào tạo | Cần ngay để xác nhận đáp án và sức tải chuyển tiếp trước khi mở cho sinh viên. |
| 2 | Kỹ sư hạ tầng và bảo mật · cần trong 6 tháng | Hợp tác với Phòng CNTT | Sau khi chốt luồng nghiệp vụ, rà quyền đọc, nhật ký truy cập và phương án kết nối trước khi xin mở rộng dữ liệu. |
| 3 | Kỹ sư vận hành chatbot · cần trong 6 tháng | Tự tuyển | Sau khi rõ phạm vi dữ liệu, dùng nhật ký pilot để xác định tải và nhu cầu ứng trực trước khi tuyển. |

Nhu cầu sáu tháng là giả định. Nhóm sẽ xác minh bằng kết quả rà quyền với CNTT và nhật ký sự cố, khối lượng hỗ trợ cuối pilot.
