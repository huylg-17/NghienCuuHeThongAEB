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
| 1 | Trương Bích Vân | Mục 4.1, 4.3–4.5, 5.1: Chọn công cụ, thiết kế thuật toán, thực hiện 29 lượt mô phỏng, thu thập CSV và trình diễn. Phụ lục A, D. |
| 2 | Nguyễn Minh Đạt | Chương 1, mục 2.1–2.3, 5.5, 5.6.1, 5.8.7: Tổng quan AEB, cảm biến, công thức tốc độ, TTC, thời gian phản ứng, quãng đường phanh và khoảng cách dừng. Phụ lục C. |
| 3 | Lê Gia Huy | Chương 3, mục 5.2–5.3, 5.8.5–5.8.6: Nghiên cứu tiêu chuẩn, quy trình kiểm thử, điều kiện thử nghiệm, tiêu chí đánh giá và phân tích tình huống xe đứng yên, di chuyển chậm. |
| 4 | Trần Minh Trí | Mục 2.4–2.7, 4.2, 4.6–4.7: Nghiên cứu động học, xây dựng mô hình toán học, áp dụng công thức và kiểm chứng thực nghiệm. Phụ lục E. |
| 5 | Nguyễn Đắc Thắng | Mục 5.4, 5.6.2–5.6.4, 5.7, 5.8.1–5.8.4, 5.8.8–5.9, Kết luận: Phân tích tình huống phanh đột ngột, ma sát, độ trễ, tổng hợp kết quả và đề xuất hướng phát triển. Phụ lục B. |

5. Công việc chung
- Phối hợp rà soát và thống nhất nội dung giữa các chương.
- Kiểm tra tính chính xác của công thức, số liệu, biểu đồ và kết quả thực nghiệm.
- Chuẩn hóa cách trình bày và tài liệu tham khảo.
- Tích hợp nội dung của các thành viên thành báo cáo hoàn chỉnh.
- Kiểm tra sản phẩm và chuẩn bị trình diễn mô phỏng trước khi nộp.
```
6. Cấu trúc thư mục
TieuLuan-AEB/
│
├── README.md
│
├── 01_QuanLyDuAn/
│   ├── De_Cuong_Tieu_Luan_AEB.docx
│   └── Product_Backlog_AEB.xlsx
│
├── 02_NoiDung_NghienCuu/
│   └── Bao_Cao_AEB.docx
│
├── 03_MoPhong_ThucNghiem/
│   └── Du_Lieu_CSV/
│
└── 04_BaoCao_CuoiCung/
    └── Bao_Cao_AEB.pdf
```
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
