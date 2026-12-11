# Bài 3 · Thiết kế AI team
![Thiết kế AI Team](./03-ai-team.png)

> Nộp 1 trang gồm sơ đồ team, khoảng trống vai trò và bảng thứ tự bổ sung 3 vị trí.

- **Giai đoạn dự án:** Cuối giai đoạn MVP (đã xong bản chạy trên dữ liệu giả lập), chuẩn bị chạy thử (pilot) 90 ngày cho 20-30 nhân viên mới với quy mô 4 người.
- **Kiến trúc:** **Tập trung** (1 nhóm chung đa chức năng ở giai đoạn 0-6 tháng; dự kiến sau 6 tháng khi có từ 2-3 doanh nghiệp dùng thật sẽ chuyển dần sang **Kết hợp / Hub-and-spoke**).
  - *Nhu cầu phối hợp:* Bài toán P-018 cần phối hợp sát hằng ngày giữa luồng RAG trích dẫn, kiểm soát phân quyền ở backend và giao diện duyệt nguồn/nháp của HR.
  - *Lợi ích của mô hình:* Cả 4 người nắm chung bối cảnh khách hàng, xử lý nhanh lỗi trích dẫn hoặc phản hồi của HR trong ngày mà không tốn chi phí điều phối giữa nhiều nhóm nhỏ.
  - *Hạn chế nhóm cần quản lý:* Team nhỏ dễ xảy ra tình trạng kiêm nhiệm chồng chéo hoặc tự làm tính năng ngoài ưu tiên nếu thiếu danh sách việc chung; đồng thời mô hình tập trung dễ thành nút thắt khi bắt đầu triển khai cùng lúc cho nhiều doanh nghiệp, nên cần tách sớm vai trò triển khai (FDE) ở giai đoạn sau.
- **Loại team theo Team Topologies:** **Stream-aligned team**.
  - *Vì sao phù hợp:* Ở quy mô 4 người và 1 sản phẩm lõi, nhóm cần tự chủ trọn vòng từ lúc nhận tài liệu HR tới lúc nhân viên hỏi đáp được, chưa nên tách sớm sang Platform hay Enabling team gây phân mảnh nguồn lực. Phần chuyên sâu không phải lợi thế lõi (như OCR bản scan PDF/ảnh) sẽ mua API ngoài theo kiểu *X-as-a-Service*.
  - *Mục tiêu team sở hữu:*
    - **Đầu ra:** Đạt >= 60 lượt hỏi đáp đúng có trích dẫn/tuần trong <= 3 phút và 0 lỗi phân quyền ở nhóm pilot; tiến tới Mức 2 hạ tỷ lệ HR duyệt xuống 15% để đạt biên lợi nhuận 81%.
    - **Phạm vi trách nhiệm:** Sở hữu toàn bộ luồng giá trị hội nhập Four C (từ kho tài liệu HR duyệt, duyệt bài/lộ trình, làm quiz >= 70% đến hỏi đáp có trích dẫn và kiểm soát chất lượng/tạm dừng sự cố).

## Sơ đồ và vai trò

```mermaid
flowchart LR
    PM["AI PM / BA (Có - 1)"] --> HRFlow["Luồng duyệt nguồn và lộ trình HR"]
    FE["Fullstack Dev (Có - 1)"] --> HRFlow
    AI["AI Engineer (Có - 1)"] --> RAG["RAG trích dẫn và Guardrails"]
    BE["Backend / QA (Có - 1)"] --> RAG
    RAG --> HRFlow
    FDE["FDE Triển khai (Thiếu - Hiện tại)"] -.-> HRFlow
    HRAdv["Cố vấn HR & Tuân thủ (Thiếu - Hiện tại)"] -.-> PM
    Eval["AI Evals & Data Eng (Thiếu - 6 tháng)"] -.-> RAG
    UX["UX Designer AI (Thiếu - 6 tháng)"] -.-> FE
```

| Vai trò | Hiện tại: có / thiếu | Sau 6 tháng: cần có / còn thiếu | Trách nhiệm |
| --- | --- | --- | --- |
| AI PM (kiêm BA) | Có (1) | Cần có (đã có) | Chốt phạm vi Mức 0-1, làm việc với HR/ATDL, theo dõi chỉ số dùng thật và chi phí/lượt. |
| AI Engineer | Có (1) | Cần có (đã có) | Xây và tối ưu pipeline RAG trích dẫn, guardrails, HR Helper Buddy và quy trình tạm dừng sự cố. |
| Fullstack Developer | Có (1) | Cần có (đã có) | Phát triển giao diện Next.js/React cho HR & Employee, luồng duyệt bài, quiz và hộp phản hồi. |
| Backend / QA Engineer | Có (1) | Cần có (đã có) | Vận hành FastAPI, PostgreSQL/pgvector, tách quyền multi-tenant, pytest và CI. |
| Kỹ sư triển khai tại đơn vị (FDE) | Thiếu | Cần có (còn thiếu) | Ngồi trực tiếp cùng HR khi nạp tài liệu Four C, duyệt nháp và sửa nhanh lỗi phát sinh ở đơn vị. |
| Cố vấn nghiệp vụ HR & Tuân thủ | Thiếu | Hợp tác theo đợt khi cần | Hỗ trợ chuẩn hóa bộ đề 200 ca theo vị trí, chính sách duyệt nguồn và hồ sơ PR-Q1 theo Luật AI. |
| AI Evals & Data Engineer | Chưa cần ngay | Cần có (còn thiếu) | Quản lý bộ đề giữ kín >= 500 ca, test cài bẫy chống thiên lệch và hệ thống đo chi phí tự động cho Mức 2. |
| UX Designer (Sản phẩm AI) | Chưa cần ngay | Cần có (còn thiếu) | Tối ưu trải nghiệm duyệt nháp và đối chiếu nguồn của HR để giữ thời gian duyệt dưới 2 phút/ca. |

## Thứ tự bổ sung 3 vị trí

| Thứ tự | Vị trí | Tự tuyển / thuê ngoài / hợp tác | Vì sao cần lúc này |
| ---: | --- | --- | --- |
| 1 | Kỹ sư triển khai tại đơn vị (FDE) | Tự tuyển | Nút nghẽn lớn nhất hiện tại là 842 ca test chạy tốt ở bản giả lập nhưng chưa có ai bám sát HR lúc nạp tài liệu Four C và duyệt nháp hằng ngày; cần người trong team đi cùng pilot để đưa tỷ lệ dùng thật lên. |
| 2 | Cố vấn nghiệp vụ HR & Tuân thủ dữ liệu | Hợp tác (bán thời gian) | Team thiên về kỹ thuật nên đang chậm ở bộ đề 200 ca và hồ sơ dữ liệu PR-Q1; hợp tác theo đợt giúp mở khóa điều kiện chạy thử trước ngày 30 mà không đội quỹ lương cố định ở giai đoạn MVP. |
| 3 | AI Evals & Data Engineer | Tự tuyển (mở khi chốt Mức 2) | Giai đoạn Mức 0-1 hiện tại AI Engineer có thể kiêm, nhưng để lên Mức 2 (giảm duyệt HR từ 50% xuống 15%, nâng biên lên 81%) cần người chuyên quản bộ đề giữ kín >= 500 ca và đo chi phí/chất lượng hồi quy mỗi khi đổi model. |
