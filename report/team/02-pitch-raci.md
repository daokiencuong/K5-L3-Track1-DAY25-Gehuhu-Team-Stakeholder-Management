# Bài 2 · Pitch kết luận trước và RACI

![Pitch kết luận trước và bảng RACI cho dự án P-018](./02-pitch-raci.png)

## Stakeholder chính

- Người / vai trò: Giám đốc Nhân sự (Trưởng khối HR)
- Mối lo chính: Lo công cụ trích nhầm bản chính sách cũ hoặc lẫn tài liệu giữa các phòng ban làm ảnh hưởng trực tiếp tới uy tín và kỷ luật vận hành của phòng HR; đồng thời lo mất công triển khai chạy thử nhưng chuyên viên HR không tin dùng, cuối cùng vẫn quay về trả lời tay.

## Pitch của nhóm · tối đa nửa trang

- **Kết luận / đề xuất:** Đề xuất chạy thử **P-018 Onboarding Buddy** cho **20-30 nhân viên mới trong 90 ngày**, giới hạn trong kho tài liệu Four C nội bộ đã được HR duyệt. Trong 60 ngày đầu chạy **Mức 0** (AI chỉ soạn nháp kèm đoạn trích gốc, HR duyệt 100%); chỉ bật **Mức 1** cho nhóm câu hỏi thường gặp ở ngày 60 khi vượt đủ cổng kiểm thử. Chưa mở tính năng đọc CV hay kết nối HRIS.
- **Lý do:** (1) Khóa rủi ro ngay từ thiết kế: backend tách quyền theo công ty, phòng ban và vị trí; thiếu nguồn thì từ chối rõ ràng và chuyển về hộp phản hồi HR thay vì tự suy đoán. (2) Khoanh gọn chi phí và điểm dừng: giới hạn trần đề xuất 1.000 lượt thử trong 90 ngày, chi phí vận hành trực tiếp ước lượng tối đa 3,4 triệu đồng (theo trần ước lượng Mức 0 là 3.400 đ/lượt); ngày 90 chốt mở rộng hoặc dừng bằng số đo thực tế.
- **Bằng chứng:** Trên dữ liệu giả lập hiện tại (2 workspace thử nghiệm trong báo cáo QA nội bộ P-018), hệ thống đạt 12/12 ca hỏi đáp RAG (0 lỗi an toàn, trích dẫn đủ nguồn) và 842 ca pytest backend. Vì đây mới là số đo giả lập, trong đợt thử nhóm sẽ đo trực tiếp trên câu hỏi thật: tỷ lệ trả lời đúng có trích dẫn >= 95% trên >= 500 ca, tỷ lệ HR phải sửa nháp < 15%, 0 ca rò rỉ sai quyền và chi phí thực từng lượt.
- **Việc cần quyết định:** Cần Giám đốc Nhân sự phê duyệt **trước thứ Sáu tuần này** (tính từ khi nhóm chốt lịch pilot): (1) cho chọn 1 đợt 20-30 nhân viên mới chạy thử 90 ngày; (2) phân công 1 chuyên viên HR (dự kiến ~10 giờ/tuần) duyệt kho nguồn và cùng chấm bộ đề 200 ca; (3) đồng ký yêu cầu hoàn tất hồ sơ dữ liệu PR-Q1/AUTH-01 với phụ trách An toàn dữ liệu trước ngày 30.

**Phản biện có khả năng gặp:** "Nếu 60 ngày đầu vẫn phải duyệt 100% nháp thì HR càng thêm việc, còn khi bật Mức 1 mà Buddy trích nhầm bản chính sách cũ thì ai chịu trách nhiệm?"

**Câu trả lời:** Mức 0 chỉ chạy ngắn trên 20-30 nhân viên để thu số đo thật; mỗi nháp đã gắn sẵn đoạn trích nguồn giúp HR đối chiếu nhanh khoảng 2 phút. Chính HR cùng chọn câu hỏi vào bộ đề 200 ca và duyệt cổng trước khi bật Mức 1. Tài liệu đã ghim không tự bị ghi đè khi có bản mới; nếu nguồn sai nghiêm trọng, HR có nút tạm ẩn riêng nguồn/bài bị ảnh hưởng. Bất kỳ lúc nào phát sinh từ **1 ca rò rỉ sai quyền**, nhóm kỹ thuật khóa ngay Mức 1 về Mức 0 và chịu trách nhiệm khắc phục kỹ thuật; còn tính chính xác của văn bản gốc vẫn nằm ở khâu duyệt xuất bản của HR.

*Ghi chú phạm vi:* Các mốc 20-30 nhân viên, 90 ngày, trần 1.000 lượt / 3,4 triệu đồng và 10 giờ/tuần là phạm vi và ước lượng đề xuất cho pilot, chưa phải ngân sách hay số đo đã duyệt; toàn bộ ước lượng chi phí sẽ được thay bằng số đo log thực tế trong đợt chạy thử.

## RACI · 6 dòng

R: thực hiện · A: chịu trách nhiệm cuối · C: hỏi ý kiến trước khi làm · I: báo sau khi làm. Mỗi dòng đúng một A, ít nhất một R; AI không bao giờ là A. Bốn dòng đầu là việc nội bộ của team (R và A nằm trong team). Hai dòng có dấu `*` là quyết định thuộc thẩm quyền phía doanh nghiệp: PM chuẩn bị hồ sơ đề xuất (R), stakeholder giữ vai trò A và cần được họ xác nhận trước khi chạy thử.

| Công việc / quyết định | R | A | C | I |
| --- | --- | --- | --- | --- |
| 1. Xây bộ đề chuẩn 200 ca theo vị trí & 4 nhóm Four C | AI Engineer, Fullstack Dev | AI PM | Chuyên viên HR vận hành | Giám đốc Nhân sự |
| 2. Lập hồ sơ kỹ thuật PR-Q1 & kiểm tra phân quyền workspace | AI PM, AI Engineer | Backend / QA | Phụ trách ATDL & IT | Chuyên viên HR vận hành |
| 3. Theo dõi log chi phí, tỷ lệ trích đúng & báo cáo mốc 30/60/90 | Fullstack Dev | AI PM | AI Engineer, Chuyên viên HR | Giám đốc Nhân sự |
| 4. Tạm dừng hệ thống (khóa Mức 1 về Mức 0 khi có rò rỉ quyền / sai nặng) | Backend / QA | AI Engineer | AI PM | Chuyên viên HR, ATDL & IT, Giám đốc Nhân sự |
| 5. Phê duyệt hồ sơ dữ liệu PR-Q1 & cho phép dùng email nhân viên thật * | AI PM | Phụ trách ATDL & IT | AI Engineer | Chuyên viên HR, Giám đốc Nhân sự |
| 6. Xin quyết định dùng chính thức & mở rộng sau ngày 90 * | AI PM | Giám đốc Nhân sự | Chuyên viên HR, ATDL & IT, AI Engineer | Toàn bộ team dự án |

Pitch cá nhân 3 câu cho stakeholder khác được ghi tại: [phiếu nháp](../working/02-pitch-ca-nhan.md).
