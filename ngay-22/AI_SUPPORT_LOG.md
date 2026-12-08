# Nhật ký hỗ trợ AI

Ghi rõ việc AI làm, bạn làm và bạn đã kiểm lại thế nào. Không dùng AI thì thay bảng bằng dòng `Không dùng AI trong bài này.` Xem [hướng dẫn](../docs/07-submission.md#ai-log).

Công cụ: một trợ lý AI chạy trong VS Code, có quyền tìm kiếm web, mở trang web và đọc file PDF. Tôi giao cho AI làm bản nháp toàn bộ bài; dưới đây là phân việc cụ thể.

| Việc | AI làm gì? | Bạn làm gì? | Đã kiểm lại và sửa thế nào? |
|---|---|---|---|
| Chọn ngành | Lúc đầu đề xuất ngành Mobility và làm bản nháp 3 case xe tự lái | Quyết định đổi sang ngành Y tế | Bỏ toàn bộ bản Mobility, làm lại Snapshot, 3 case và dòng của mình ở bảng của bàn theo ngành Y tế |
| Tìm case y tế | Đề xuất 3 case: Epic Sepsis Model (JAMA Internal Medicine 2021), thuật toán quản lý sức khỏe dân số thiên lệch chủng tộc (Science 2019), chatbot Tessa của NEDA (2023) | Đồng ý chọn 3 case | Ba case là ba sự kiện khác nhau, cùng ngành Y tế; script kiểm xác nhận không dùng chung đường dẫn nguồn |
| Mở nguồn gốc, lấy số liệu | Đọc bài JAMA trên trang jamanetwork.com; đọc tóm tắt bài Science qua bản ghi PubMed/Europe PMC; đọc bài NBC News, CBS News và trang sự cố của OECD.AI. Mỗi con số trong mục 5 được đối chiếu với câu gốc trong nguồn | Cần tự mở lại từng đường dẫn ở mục 6 của mỗi case và đối chiếu ít nhất một con số trước khi nộp | Các số AI nhớ sẵn nhưng **không** tìm thấy trong nguồn đã mở đều bị bỏ, ví dụ: số bệnh nhân trong nghiên cứu Science, tên công ty làm thuật toán, số người đã dùng Tessa. Một chỗ sửa sau khi đọc nguồn: con số 183 ca trong bài JAMA là số ca mô hình phát hiện trong nhóm bệnh nhân **chưa** được cho kháng sinh kịp thời, không phải số ca phát hiện trước bác sĩ như AI hiểu ban đầu |
| Nguồn không mở được | Trang Science (lỗi 403) và trang NPR về Tessa (bị chặn truy cập) không mở được | — | Bài Science: chỉ dùng phần tóm tắt và ghi rõ trong mục 7 case 2 là chưa đọc toàn văn. Tessa: thay NPR bằng NBC News và CBS News có tên bài và ngày đăng rõ ràng |
| Viết Brief Case, Harm Map, Snapshot | Viết bản nháp toàn bộ nội dung tiếng Việt, gồm phần "Nhận định của tôi", việc chọn failure mode, layer và mức Severity–Frequency | Cần tự đọc lại toàn bộ, sửa phần nhận định theo suy nghĩ của mình | AI tự soát theo 8 câu tự soi ở RUBRIC; trường nào không có số liệu thì ghi "Chưa đủ dữ liệu để đánh giá"; layer nào nguồn không công bố thì ghi rõ là giả thuyết. Chạy `scripts/kiem_nop_bai.py` để kiểm hình thức |
| Bảng tổng hợp của bàn | Đọc file Snapshot và case 1 trong repo của Đỗ Thị Thanh Bình (Mobility) và Nguyễn Minh Quân (HR), chép đúng ý của từng người vào phần A; soạn 4 kết luận phần B từ phần A | Cung cấp số bàn, danh sách thành viên và link repo của các bạn trong bàn; gửi bản phần B cho bàn duyệt | Đối chiếu từng ô phần A với file của người mang ngành |
