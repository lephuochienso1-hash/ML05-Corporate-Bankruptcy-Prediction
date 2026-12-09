# ML05: Dự báo phá sản doanh nghiệp với dữ liệu nhiều chiều và lớp hiếm
*(Corporate Bankruptcy Prediction with High-Dimensional, Rare-Event Data)*

## 1. Giới thiệu đề tài
Đồ án kết thúc học phần Học máy (Machine Learning). Đề tài tập trung vào bài toán phân loại nhị phân có dữ liệu mất cân bằng nghiêm trọng (tỷ lệ lớp phá sản ~3,2%) trên không gian 95 chỉ số tài chính, hướng tới lựa chọn tập đặc trưng gọn (tối đa 15 chỉ số), ổn định và đánh giá rủi ro theo chi phí.

## 2. Nguồn dữ liệu (Dataset)
- **Tên bộ dữ liệu:** Taiwanese Bankruptcy Prediction (UCI ID 572)
- **Nguồn chính thức:** [UCI Machine Learning Repository](https://archive.ics.uci.edu/dataset/572/taiwanese+bankruptcy+prediction)
- **DOI:** `10.24432/C5004D`
- **Giấy phép:** CC BY 4.0

## 3. Cấu trúc thư mục dự án
- `data/`: Hướng dẫn tải dữ liệu gốc (không lưu trữ trực tiếp file dữ liệu lớn).
- `notebooks/`: Các Jupyter/Colab Notebook phân tích dữ liệu (EDA) và thực nghiệm.
- `src/`: Mã nguồn Python xử lý dữ liệu, lựa chọn đặc trưng và huấn luyện.
- `models/`: Lưu trữ các mô hình đã huấn luyện.
- `app/`: Ứng dụng demo cảnh báo rủi ro doanh nghiệp.
- `reports/`: Đề xuất dự án (Proposal), báo cáo tổng kết, hình ảnh và slide.