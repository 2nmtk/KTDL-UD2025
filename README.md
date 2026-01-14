Code triển khai tiểu luận môn học "Khai thác Dữ liệu và Ứng dụng"

"Xây dựng và so sánh mô hình học máy phát hiện gian lận giao dịch tài bằng XGBOOST và LSMT"

•	Giai đoạn 1: Chuẩn bị và tiền xử lý dữ liệu: Bộ dữ liệu được sử dụng trong nghiên cứu là Kaggle Credit Card Fraud Detection. Thách thức lớn nhất tại đây là sự mất cân bằng dữ liệu rất lớn (tỷ lệ gian lận chỉ 0.172%). Do đó, trọng tâm của giai đoạn này là áp dụng kỹ thuật SMOTE để tái cấu trúc không gian dữ liệu, đảm bảo mô hình không bị thiên lệch về phía các giao dịch hợp lệ. Bên cạnh đó, các bước chuẩn hóa cho biến số Amount và Time cũng được thực hiện để tối ưu hóa khả năng hội tụ của thuật toán.

•	Giai đoạn 2: Nghiên cứu thiết kế hai luồng thực nghiệm chuyên sâu nhằm đánh giá và phân tích hiệu suất giữa các phương pháp tiếp cận khác nhau:

  >	Luồng A - Tiếp cận dựa trên thuật toán Boosting: Sử dụng thuật toán XGBoost làm mô hình nền tảng. Đây được xem là đường cơ sở đại diện cho nhóm học máy truyền thống, giúp xác định hiệu suất tối đa khi xử lý các đặc trưng dữ liệu dạng bảng. Quá trình thực hiện tập trung vào việc tinh chỉnh các siêu tham số quan trọng như max_depth, learning_rate và đặc biệt là scale_pos_weight để xử lý triệt để tình trạng mất cân bằng dữ liệu, từ đó tối ưu hóa khả năng nhận diện các hành vi bất thường trong tập mẫu.

  > Luồng B - Tiếp cận dựa trên mạng nơ-ron học sâu: Sử dụng mô hình LSTM để khai thác các đặc tính thời gian của dữ liệu. Khác với cách tiếp cận ở Luồng A, kịch bản này tập trung vào việc thiết kế một kiến trúc mạng nơ-ron có khả năng ghi nhớ các trạng thái dài hạn, giúp nắm bắt tính tuần tự và sự phụ thuộc giữa các giao dịch liên tiếp. Quá trình huấn luyện sử dụng bộ tối ưu hóa ADAM cùng các kỹ thuật điều chuẩn để đảm bảo mô hình đạt được độ hội tụ ổn định, từ đó cung cấp một góc nhìn đối sánh về khả năng tự động trích xuất đặc trưng của học sâu so với phương pháp truyền thống.

•	Giai đoạn 3: Đánh giá và Kiểm chứng: Để đảm bảo tính khách quan, cả hai mô hình sẽ được đánh giá trên cùng một tập kiểm thử độc lập (chiếm 20% dữ liệu gốc). Hệ thống chỉ số đánh giá đa chiều bao gồm Precision, Recall, F1-Score và AUC-ROC được sử dụng thay vì độ chính xác đơn thuần, nhằm phản ánh đúng khả năng phát hiện gian lận trong bối cảnh dữ liệu mất cân bằng.
