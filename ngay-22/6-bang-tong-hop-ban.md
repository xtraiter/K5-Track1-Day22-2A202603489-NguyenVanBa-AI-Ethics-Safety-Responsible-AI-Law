# 6 · Bảng tổng hợp ngắn của cả bàn

> Điền theo [Bài tập 2](../docs/06-table-pattern.md). Cả bàn chốt chung hai phần: **A** tổng hợp theo ngành, **B** kết luận bốn câu hỏi rút ra từ phần A. **Mỗi người** chép cả hai phần vào file này trong repo của mình.

> **Ghi chú: bảng này tôi làm một mình**, không có dữ liệu của bàn. Theo [RUBRIC](../RUBRIC.md), khi vắng Bài tập 2 thì tự làm phần A (dòng ngành của mình) và phần B từ case của mình, và ghi rõ là làm một mình. Vì chỉ có một ngành, phần B so sánh giữa **ba case trong ngành Mobility** thay vì giữa các ngành. Nếu có bảng chung của bàn, thay toàn bộ file này bằng bảng đó.

- Bàn số: Làm một mình (không có bàn)
- Thành viên và ngành: Nguyễn Văn Ba — Mobility / autonomous driving

## A · Tổng hợp theo ngành

Mỗi ngành trong bàn một dòng; hai người cùng ngành thì gộp chung một dòng. Thêm hoặc xóa dòng cho vừa số ngành.

| Ngành | Mức độ high stakes | Harm hay lặp lại | Layer hay bắt đầu lỗi | Human in the loop hoặc guardrail |
|---|---|---|---|---|
| Mobility / autonomous driving (Nguyễn Văn Ba) | Cao: AI trực tiếp điều khiển xe, quyền lợi bị ảnh hưởng là tính mạng, người đi bộ không biết và không thể phản đối; giao thông vận tải nằm trong danh mục rủi ro cao của QĐ 33/2026 | Injury (cả 3 case); financial loss (cả 3 case); misinformation (case Tesla và Cruise) | Case 1 Uber: safety system và model/nhận diện (có căn cứ trong báo cáo NTSB). Case 2 Tesla: giao diện/giám sát tài xế và safety system (có căn cứ trong tài liệu NHTSA); model là giả thuyết. Case 3 Cruise: safety system và model (giả thuyết) | Cao, ở ba thời điểm: duyệt kịch bản trước khi chạy (kỹ sư an toàn, bên độc lập, cơ quan cấp phép có quyền đình chỉ); giám sát khi chạy (tài xế có quyền gạt, nhưng hệ thống phải giám sát lại tài xế và báo khi tự kìm phanh); rà soát và báo cáo đầy đủ sau sự cố |

## B · Bốn câu hỏi

| Câu hỏi | Kết luận của bàn | Case dẫn chứng |
|---|---|---|
| Ngành nào high stakes hơn? | Chỉ có một ngành nên không so được giữa các ngành. Trong ngành Mobility, cả 3 case đều Cao vì hậu quả là thương tích hoặc tử vong, không đảo ngược được, và người chịu hại không dùng sản phẩm. Hệ thống tự lái hoàn toàn (Uber, Cruise) và hỗ trợ lái cấp 2 (Tesla) đều high stakes; hỗ trợ lái không thấp hơn chỉ vì "con người vẫn chịu trách nhiệm" | Uber ATG Tempe 2018: 1 người chết (Nguyễn Văn Ba — Mobility); Tesla Autopilot EA22-002: 14 người chết, 49 người bị thương (Nguyễn Văn Ba — Mobility) |
| Harm hay lặp lại? | **Injury** lặp lại ở cả 3 case, và nạn nhân thường là người **không dùng** sản phẩm (người đi bộ, người trong xe khác, xe cứu hộ). **Financial loss** cho doanh nghiệp cũng lặp lại ở cả 3 (ngừng thử nghiệm, thu hồi xe, phạt). **Misinformation** xuất hiện ở 2 case: tên gọi gây hiểu lầm về năng lực (Tesla) và báo cáo thiếu cho cơ quan quản lý (Cruise) | Uber ATG Tempe 2018; Tesla Autopilot EA22-002; Cruise San Francisco 2023 (cả ba: Nguyễn Văn Ba — Mobility) |
| Layer nào hay bắt đầu lỗi? | **Safety system** xuất hiện ở cả 3 case: có căn cứ ở Uber (tắt phanh khẩn cấp, kìm phanh 1 giây không cảnh báo) và Tesla (phạm vi hoạt động rộng, giám sát tài xế yếu); là giả thuyết ở Cruise. **Model / nhận diện** có căn cứ ở Uber, là giả thuyết ở Tesla và Cruise. Kết luận: 2/3 case có căn cứ cho safety system, nên đây là pattern khá chắc trong 3 case của tôi; "lỗi do model" chỉ có căn cứ ở 1/3 case | Uber ATG Tempe 2018 (có căn cứ, NTSB); Tesla Autopilot EA22-002 (có căn cứ, NHTSA); Cruise San Francisco 2023 (giả thuyết) — Nguyễn Văn Ba, Mobility |
| Ngành nào cần human-in-the-loop hoặc guardrail chặt hơn? | Trong Mobility, **chỉ có người ngồi ghế lái là không đủ**: case Uber (người vận hành nhìn xuống 34% thời gian) và Tesla (82% vụ không phanh hoặc phanh quá muộn) cho thấy con người giám sát rất dễ lơ là khi hệ thống chạy tốt phần lớn thời gian. Cần guardrail tự động giám sát lại người giám sát, và quy tắc "không chắc thì dừng hẳn" cho xe không người lái (Cruise). Cần thêm human review ở cấp tổ chức: cơ quan cấp phép có quyền đình chỉ và nhận báo cáo sự cố đầy đủ | Uber ATG Tempe 2018; Tesla Autopilot EA22-002; Cruise San Francisco 2023 (Nguyễn Văn Ba — Mobility) |
