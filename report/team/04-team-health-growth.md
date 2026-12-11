# Bài 4 · Team Health & Growth Plan

![Team Health và kế hoạch 30 ngày cho dự án P-018](./04-team-health-growth.png)

> Kế hoạch 1 trang cho 30 ngày tới. Điểm tổng hợp tính từ phiếu chấm 1-5 của 4 thành viên tại [phiếu điểm cá nhân](../working/04-diem-ca-nhan.md).

## Hiện trạng

| Khía cạnh | Điểm trung bình | Thấp - cao | Ghi chú / bằng chứng |
| --- | ---: | --- | --- |
| Chất lượng AI | 3,5 | 3 - 4 | 12/12 ca RAG giả lập và 842 ca pytest đạt, nhưng mới có 10 ca khung chung ở golden dataset, chưa đo trên câu hỏi thật của nhân viên mới. |
| Tiến độ | 3,0 | 2 - 4 | UI v2 và HR Helper Buddy xong đúng hạn, nhưng 2 đầu việc mở khóa pilot (bộ đề chuẩn 200 ca và hồ sơ dữ liệu PR-Q1) đang chậm kế hoạch. |
| Tinh thần team | 2,5 | 1 - 4 | Lệch điểm lớn nhất: nhóm kỹ thuật muốn build thêm tính năng mới, trong khi phía sản phẩm muốn dừng feature để dồn sức làm eval và thủ tục PR-Q1. |
| Tốc độ ra sản phẩm | 3,5 | 3 - 4 | Tốc độ code và chạy test nội bộ nhanh nhờ CI và công cụ hỗ trợ, nhưng chưa đo thời gian thật từ lúc HR báo sai nguồn đến lúc bản sửa tới tay nhân viên. |

**Chỗ điểm lệch nhiều nhất và điều nhóm rút ra:** **Tinh thần team (1 - 4, chênh 3 điểm)** là mục lệch lớn nhất và cũng có điểm trung bình thấp nhất (2,5). Khi trao đổi thẳng, nhóm nhận ra nguyên nhân không phải do mâu thuẫn cá nhân mà do đang nhìn hai thước đo khác nhau (dev đo bằng số tính năng code xong, còn PM đo bằng điều kiện mở khóa chạy thử thật). Nhóm chốt trong 30 ngày tới dùng chung một mục tiêu duy nhất là hoàn tất điều kiện pilot (bộ đề 200 ca + PR-Q1) và đo bằng số dùng thật, tạm gác toàn bộ tính năng ngoài phạm vi Mức 0-1 (như đọc CV, Tutor).

## Lộ trình cải thiện 30 ngày

```mermaid
flowchart LR
    G["Lệch lớn nhất: Tinh thần team (1-4)"] --> W1["Tuần 1: Đóng băng feature, trình pilot, hẹn ATDL, mở tuyển FDE"]
    W1 --> W2["Tuần 2: Gom 200 ca với HR, dựng bảng log chi phí, khảo sát lần 1"]
    W2 --> W3["Tuần 3: 2 HR chấm chéo >= 90%, chỉnh PR-Q1, phỏng vấn FDE"]
    W3 --> W4["Tuần 4: Ký PR-Q1, diễn tập ngắt hệ thống, báo cáo Business L2"]
    W4 --> Done["Ngày 30: Mở khóa pilot, Tinh thần team >= 3,5"]
```

## Kế hoạch 30 ngày

| 2-3 điều cần cải thiện | Việc thực hiện trong 30 ngày | Người phụ trách | Dấu hiệu hoàn thành |
| --- | --- | --- | --- |
| 1. Thống nhất mục tiêu ưu tiên và mở khóa pilot | Tuần 1 đóng băng tính năng ngoài luồng lõi, trình đề xuất pilot 90 ngày cho GĐ HR và đặt lịch rà PR-Q1 với ATDL. Tuần 2-3 phối hợp HR gom bộ đề 200 ca (gồm >= 40 ca ngoài phạm vi/sai quyền) và hoàn thiện hồ sơ PR-Q1. Tuần 4 diễn tập nút khóa nhanh Mức 1 về Mức 0. | AI PM (chính), AI Engineer, Backend / QA | Trước ngày 30: có >= 200 ca chuẩn (2 HR chấm khớp >= 90%), 100% hạng mục PR-Q1 được ký duyệt, diễn tập ngắt hệ thống đạt. |
| 2. Đo chất lượng và chi phí thật thay vì ước lượng | Tuần 2 dựng bảng theo dõi log token, tỷ lệ HR sửa nháp và thời gian từ lúc HR báo lỗi nguồn đến lúc cập nhật xong. Tuần 3-4 chạy thử đo trên nhóm test nội bộ và chốt báo cáo chi phí/lượt đầu tiên thay cho số ước lượng. | Fullstack Dev, AI PM | >= 98% lượt chạy thử ghi đủ log token, trích dẫn và thời gian xử lý; có báo cáo chi phí và thời gian cập nhật thực tế vào ngày 30. |
| 3. Nâng an toàn tâm lý và lịch rà trở ngại | Tổ chức họp rà soát ngắn 15 phút mỗi chiều thứ Sáu để mọi người nêu thẳng chỗ vướng kỹ thuật hoặc phạm vi; chạy khảo sát nhanh ẩn danh 3 câu vào cuối tuần 2 và cuối tuần 4. | Trưởng nhóm / AI PM | Hoàn thành đủ 4 buổi rà soát tuần và 2 đợt khảo sát; điểm trung bình Tinh thần team tăng lên >= 3,5 và độ lệch thu hẹp còn <= 1,5 điểm. |

- **Một năng lực cần nâng cho một vai trò:** Vai trò **AI PM**, trục **Business**, từ mức hiện tại **L1** hướng tới **L2**. Hoạt động phát triển cụ thể trong 30 ngày: trực tiếp thiết kế định nghĩa chỉ số dùng thật (tỷ lệ HR duyệt không phải sửa, đơn giá token/lượt thực tế), tổng hợp bảng số liệu tuần từ log thật và tập trình bày báo cáo mốc ngày 30 cho lãnh đạo HR thay vì chỉ báo tiến độ tính năng.
- **Một vị trí cần tuyển hoặc hỗ trợ:** **Tuyển 1 Kỹ sư triển khai tại đơn vị (FDE)** (ưu tiên số 1 ở Bài 3) để trực tiếp đồng hành cùng chuyên viên HR khi nạp nguồn và xử lý lỗi trong đợt chạy thử. Trong 30 ngày đầu lúc chờ ứng viên nhận việc (mở tin tuần 1, phỏng vấn tuần 3, chốt tuần 4), tạm phân công 1 Fullstack Dev dành 2 buổi/tuần ngồi cùng HR và hợp tác thêm cố vấn HR bán thời gian để gỡ nhanh bộ đề 200 ca.
