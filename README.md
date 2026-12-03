# NGHIÊN CỨU VÀ ĐÁNH GIÁ HỆ THỐNG PHANH KHẨN CẤP TỰ ĐỘNG AEB

1. Giới thiệu đề tài
Nghiên cứu nguyên lý hoạt động và đánh giá hệ thống phanh khẩn cấp tự động (Automatic Emergency Braking – AEB) trong tình huống xe chủ thể có nguy cơ va chạm với phương tiện phía trước.

2. Mục tiêu nghiên cứu
- Tìm hiểu tổng quan về hệ thống hỗ trợ lái xe nâng cao (ADAS) và hệ thống phanh khẩn cấp tự động (AEB).
- Phân tích cấu tạo, nguyên lý hoạt động và các yếu tố ảnh hưởng đến quá trình kích hoạt AEB.
- Nghiên cứu cơ sở động học và xây dựng mô hình tính toán cho tình huống nguy cơ va chạm.
- Thiết kế và thực hiện các kịch bản mô phỏng để đánh giá hoạt động của AEB.
- Phân tích kết quả thực nghiệm và đánh giá hiệu quả của hệ thống trong các tình huống khảo sát.

3. Phạm vi nghiên cứu
Tập trung nghiên cứu hệ thống AEB trong tình huống xe chủ thể có nguy cơ va chạm với phương tiện phía trước, bao gồm xe phía trước đứng yên, di chuyển chậm và phanh đột ngột.
Nghiên cứu sử dụng công cụ AEB Simulator để thiết lập các tình huống mô phỏng, thu thập dữ liệu và đánh giá kết quả.

4. Thành viên và phân công nhiệm vụ
| STT | Họ và tên | Nhiệm vụ |
|---|---|---|
| 1 | Trương Bích Vân | Phụ trách mục 4.1, 4.3–4.5 và 5.1; lựa chọn công cụ, phân tích thuật toán mô phỏng, thiết kế và thực hiện 29 lượt thực nghiệm, thu thập dữ liệu CSV và trình diễn mô phỏng. Phụ lục A, D. |
| 2 | Nguyễn Minh Đạt | Phụ trách Chương 1, mục 2.1–2.3, 5.5, 5.6.1 và 5.8.7; nghiên cứu tổng quan, cảm biến AEB và các công thức toán học nền tảng như vận tốc tương đối, TTC, thời gian phản ứng, quãng đường phanh và khoảng cách dừng. |
| 3 | Lê Gia Huy | Phụ trách Chương 3, mục 5.2–5.3 và 5.8.5–5.8.6; nghiên cứu tiêu chuẩn, phương pháp, quy trình kiểm thử AEB, các tình huống và điều kiện thử nghiệm, tiêu chí đánh giá; phân tích kết quả thực nghiệm xe phía trước đứng yên và di chuyển chậm. |
| 4 | Trần Minh Trí | Phụ trách mục 2.4–2.7, 4.2 và 4.6–4.7; nghiên cứu cơ sở động học, xây dựng mô hình toán học, vận dụng công thức vào mô hình tính toán và kiểm chứng kết quả thực nghiệm. Phụ lục E. |
| 5 | Nguyễn Đắc Thắng | Phụ trách mục 5.4, 5.6.2–5.6.4, 5.7, 5.8.1–5.8.4, 5.8.8–5.9 và Kết luận; phân tích tình huống xe phía trước phanh đột ngột, ảnh hưởng của ma sát và độ trễ, đánh giá tổng hợp kết quả và đề xuất hướng phát triển. Phụ lục B. |

5. Công việc chung
- Phối hợp rà soát và thống nhất nội dung giữa các chương.
- Kiểm tra tính chính xác của công thức, số liệu, biểu đồ và kết quả thực nghiệm.
- Chuẩn hóa cách trình bày và tài liệu tham khảo.
- Tích hợp nội dung của các thành viên thành báo cáo hoàn chỉnh.
- Kiểm tra sản phẩm và chuẩn bị trình diễn mô phỏng trước khi nộp.

6. Cấu trúc thư mục
TieuLuan-AEB/
│
├── README.md
│
├── 01_QuanLyDuAn/
│   └── Product_Backlog_AEB.xlsx
│
├── 02_NoiDung_NghienCuu/
│   └── Bao_Cao_AEB.docx
│
├── 03_MoPhong_ThucNghiem/
│   ├── README_MoPhong.md
│   ├── Du_Lieu_CSV/
│
└── _BaoCao_CuoiCung/
    └── Bao_Cao_AEB.pdf

7. Công cụ sử dụng
- GitHub: Quản lý tài liệu, theo dõi tiến độ và lưu trữ sản phẩm của nhóm.
- Microsoft Word: Soạn thảo và tổng hợp báo cáo.
- Microsoft Excel: Quản lý bảng công việc, dữ liệu thực nghiệm và kết quả phân tích.
- AEB Simulator: Thiết lập tình huống, thực hiện mô phỏng và xuất dữ liệu thực nghiệm.

8. Quy trình làm việc  
-Thống nhất đề tài, mục tiêu, phạm vi và nội dung nghiên cứu.
-Xây dựng Project Charter, WBS và Product Backlog.
-Phân công nhiệm vụ cho từng thành viên.
-Tiến hành nghiên cứu, xây dựng mô hình và thực hiện mô phỏng.
-Thu thập, xử lý và phân tích dữ liệu thực nghiệm.
-Tổng hợp nội dung, hoàn thiện báo cáo và kiểm tra kết quả.
-Cập nhật tài liệu và sản phẩm lên GitHub.
