# Prompt chia việc Lab Day 25 cho 3 người (tuần tự)

## Context
Lab có 4 bài nối tiếp nhau (Bài 1 → 2 → 3 → 4), bài sau dùng kết quả bài trước. Nhóm 3 người làm tuần tự: người trước commit/push xong mới tới người sau. Mỗi người dán prompt của mình vào AI tool (Claude/ChatGPT/Cursor) mở trong repo fork.

Chia theo phụ thuộc và cân điểm:
- **Người 1 (Trưởng nhóm):** setup + thông tin dự án + Bài 1 (20đ)
- **Người 2:** Bài 2 Pitch + RACI (25đ) + Bài 3 AI team (25đ) — RACI và sơ đồ team dùng chung danh sách vai trò
- **Người 3:** Bài 4 Team Health (20đ) + hoàn thiện TEAM.md + rà soát cuối theo RUBRIC

Phần cá nhân (pitch 3 câu, điểm 1–5) cả 3 người tự viết vào `report/working/` trước khi Người 2/3 tổng hợp.


### Prompt Người 1 — Setup + Bài 1 Stakeholder
```
Bạn là trợ lý làm lab Day 25 Team & Stakeholder Management. Đọc README.md, RULES.md, RUBRIC.md (mục CP1), docs/huong-dan-thuc-hanh.md và docs/vi-du-xuyen-suot.md (chỉ để tham khảo cách điền, KHÔNG chép).

Dự án nhóm: [tên dự án, AI làm gì, ai dùng, ai quyết định, giai đoạn, vấn đề cần xử lý].
Stakeholder 3 thành viên đã liệt kê (mỗi người ≥6): [dán danh sách].

Việc cần làm:
1. Điền bảng "Chuẩn bị dự án của nhóm" trong README.md.
2. Điền TEAM.md phần thông tin nhóm + bảng thành viên với phân công: Người 1 = Bài 1, Người 2 = Bài 2 + 3, Người 3 = Bài 4 + rà soát.
3. Hoàn thành report/team/01-stakeholder.md: ma trận 4 ô (ảnh hưởng × quan tâm), thái độ và được/mất từng người, Top 2 Champion, Top 2 thận trọng/Blocker, bảng chiến lược có mối lo – hành động – thời điểm cho mỗi người ưu tiên. Gói trong 1 trang.
Quy tắc: không bịa số liệu; điều chưa biết ghi "Giả định: … / Cách xác minh: …". Cuối cùng liệt kê những chỗ tôi cần tự kiểm tra.
```

### Prompt Người 2 — Bài 2 Pitch + RACI và Bài 3 AI team
```
Bạn là trợ lý làm lab Day 25. Đọc README.md (bảng dự án), report/team/01-stakeholder.md (đã xong, do Người 1 làm), RULES.md (mục RACI), RUBRIC.md (CP2, CP3), docs/huong-dan-thuc-hanh.md. Pitch cá nhân các thành viên ở report/working/02-pitch-ca-nhan.md.

Thành viên và vai trò hiện có trong team: [dán].

Việc 1 — report/team/02-pitch-raci.md:
- Chọn 1 stakeholder chính từ Bài 1, ghi mối lo của họ.
- Pitch chính ≤ nửa trang theo thứ tự: kết luận → lý do → bằng chứng → việc cần quyết định.
- 1 câu phản biện có thể gặp + câu trả lời.
- RACI 5–6 dòng, BẮT BUỘC có dòng "tạm dừng hệ thống" và "xin quyết định dùng chính thức". Mỗi dòng đúng 1 A, ≥1 R, AI không bao giờ là A; việc dự án thì R/A thuộc team; stakeholder chỉ là A ở quyết định thuộc quyền họ.
Việc 2 — report/team/03-ai-team.md (1 trang):
- Chọn cấu trúc tập trung / nhúng / kết hợp, loại team theo Team Topologies, mục tiêu team sở hữu.
- Sơ đồ team (mermaid hoặc ảnh), vai trò đã có, thiếu hiện tại, thiếu trong 6 tháng.
- 3 vị trí ưu tiên: thứ tự, lý do xếp, cách có (tự tuyển / thuê ngoài / hợp tác).
Quy tắc: không bịa số liệu, ghi rõ giả định. Tự soát RACI theo quy tắc trên và báo dòng nào sai.
```

### Prompt Người 3 — Bài 4 Team Health + rà soát nộp bài
```
Bạn là trợ lý làm lab Day 25. Đọc report/team/01..03 (đã xong), report/working/04-diem-ca-nhan.md (điểm 1–5 của 3 thành viên), RUBRIC.md (CP4 và toàn bộ), SUBMISSION.md, TEAM.md.

Điểm Team Health 3 người (chất lượng AI / tiến độ / tinh thần / tốc độ ra sản phẩm): [dán].

Việc 1 — report/team/04-team-health-growth.md (1 trang):
- Bảng điểm 4 khía cạnh + trung bình, chỉ ra chỗ lệch lớn nhất và lý do.
- 2–3 điều cần cải thiện; 1 năng lực cần nâng cho 1 vai trò; 1 vị trí cần tuyển hoặc hỗ trợ (khớp với thứ tự tuyển ở Bài 3).
- Kế hoạch 30 ngày: việc – người phụ trách – hạn – cách đo.
Việc 2 — TEAM.md: điền bảng "Sử dụng AI" và mục đóng góp cá nhân cho cả 3 người (tên file đã làm, link commit, điều đã học) — chừa [điền] nếu thiếu thông tin, không bịa.
Việc 3 — rà soát cuối: đi qua checklist "Trước khi gửi" trong README.md và SUBMISSION.md, đối chiếu RUBRIC.md, liệt kê mục còn thiếu/sai. Kiểm tra không có .env, API key, dữ liệu nhạy cảm.
```

---

## Bàn giao
- Mỗi người xong thì `git pull` → làm → commit → push, rồi báo người kế tiếp.
- Người 3 chạy checklist README + SUBMISSION; cả 3 tự nộp link fork trên LMS.
