# Nhật ký hỗ trợ AI

Ghi rõ việc AI làm, bạn làm và bạn đã kiểm lại thế nào. Không dùng AI thì thay bảng bằng dòng `Không dùng AI trong bài này.` Xem [hướng dẫn](../docs/07-submission.md#ai-log).

Công cụ: Claude Code (model Claude Opus 5.5, Anthropic), chạy trong VS Code, có quyền tìm kiếm web, mở trang web và đọc file PDF. Tôi giao cho AI làm bản nháp toàn bộ bài; dưới đây là phân việc cụ thể.

| Việc | AI làm gì? | Bạn làm gì? | Đã kiểm lại và sửa thế nào? |
|---|---|---|---|
| Chọn ngành và tìm case | Đề xuất ngành Mobility / autonomous driving vì có nguồn chính thức (NTSB, NHTSA, DMV California); đề xuất 3 case: Uber ATG Tempe 2018, Tesla Autopilot EA22-002, Cruise San Francisco 2023 | Đồng ý chọn ngành và 3 case | Ba case là ba sự kiện khác nhau, cùng ngành; script kiểm xác nhận không dùng chung đường dẫn nguồn |
| Mở nguồn gốc, lấy số liệu | Tải và đọc báo cáo NTSB HAR-19/03 (78 trang PDF, trích văn bản bằng thư viện pypdf), trang hồ sơ NTSB HWY18MH010, tài liệu NHTSA "Additional Information Regarding EA22002" và báo cáo thu hồi 23V-838, thông cáo DMV California, hai bài CBS News về Cruise. Mỗi con số trong mục 5 được đối chiếu với câu gốc trong nguồn | Cần tự mở lại từng đường dẫn ở mục 6 của mỗi case và đối chiếu ít nhất một con số trước khi nộp | Các số AI nhớ sẵn nhưng **không** tìm thấy trong nguồn đã mở đều bị bỏ: ví dụ số xe Cruise bị thu hồi (trang NHTSA trả lỗi 403), kết cục pháp lý của người vận hành xe Uber. Hai chỗ sửa sau khi đọc nguồn: tốc độ xe Uber là 45 mph lúc tới gần và 39 mph lúc va chạm (không phải 43 mph như AI nhớ ban đầu); mô tả 2 vụ xe ATG là bên đâm được viết lại đúng theo mục 1.5.8 của báo cáo NTSB |
| Nguồn không mở được | Trang NHTSA về consent order với Cruise trả lỗi 403; trang thông cáo của Bộ Tư pháp Mỹ trả về nội dung rỗng | — | Thay bằng hai bài CBS News có tên bài và ngày đăng rõ ràng, ghi trong mục 7 case 3 rằng đã không mở được nguồn gốc NHTSA |
| Viết Brief Case, Harm Map, Snapshot, bảng tổng hợp | Viết bản nháp toàn bộ nội dung tiếng Việt, gồm phần "Nhận định của tôi", việc chọn failure mode, layer và mức Severity–Frequency | Cần tự đọc lại toàn bộ, sửa phần nhận định theo suy nghĩ của mình | AI tự soát theo 8 câu tự soi ở RUBRIC; trường nào không có số liệu thì ghi "Chưa đủ dữ liệu để đánh giá"; layer nào nguồn không công bố thì ghi rõ là giả thuyết. Chạy `scripts/kiem_nop_bai.py` để kiểm hình thức |
| Bảng tổng hợp của bàn | Làm phần A và B từ 3 case của tôi, ghi rõ là làm một mình | Nếu có tham gia Bài tập 2 trên lớp, thay bằng bảng chung của bàn | Ghi chú "làm một mình" đặt ngay đầu file 6 |
