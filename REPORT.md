# Báo cáo kết quả Lab 16 - Phương án dự phòng CPU Node

1. **Lý do sử dụng CPU:** Do tài khoản AWS bị hạn chế hạn mức (Quota) cho các dòng máy GPU (G/VT instances) và yêu cầu tăng hạn mức bị từ chối/trì hoãn, tôi đã chuyển sang sử dụng máy chủ CPU cấu hình cao r5.2xlarge để đảm bảo hoàn thành bài Lab đúng hạn theo phương án dự phòng (Phần 7).
2. **Thời gian Training:** Kết quả training với LightGBM trên CPU cực kỳ ấn tượng, chỉ mất 1.0691 giây. Điều này cho thấy với các thuật toán Gradient Boosting, CPU mạnh vẫn đáp ứng rất tốt tốc độ xử lý mà không nhất thiết cần GPU.
3. **Độ chính xác (AUC):** Mô hình đạt chỉ số AUC-ROC là 0.7809, một con số khá ổn định cho bài toán phát hiện gian lận thẻ tín dụng mà chưa qua tinh chỉnh sâu.
4. **Tốc độ dự đoán (Inference):** Tốc độ cực nhanh với độ trễ chỉ khoảng 0.000002 giây/dòng, cho thấy khả năng ứng dụng thực tế cao trong các hệ thống đòi hỏi phản hồi thời gian thực.
5. **Kết luận**: Việc sử dụng CPU Node thay thế GPU cho bài toán này là giải pháp tối ưu về mặt chi phí và khả năng triển khai khi gặp rào cản về hạn mức tài nguyên trên Cloud.

