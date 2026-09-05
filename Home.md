Welcome to the DeepSpec wiki!

[R2AI_Share] DeepSeek vừa tung ra một công nghệ có thể ảnh hưởng trực tiếp đến chi phí vận hành AI của cả ngành, tăng throughput từ 51% đến 400% so với MTP truyền thống.
Thay vì tạo từng token theo cách truyền thống:
Token 1 → Token 2 → Token 3…
DSpark sử dụng kỹ thuật Speculative Decoding: một mô hình nhỏ sẽ dự đoán trước nhiều token, sau đó mô hình lớn chỉ cần xác nhận chúng trong một lần chạy duy nhất.
Kết quả theo DeepSeek công bố:
• Tăng throughput từ 51% đến 400% so với MTP truyền thống.
• Một số benchmark ghi nhận mức tăng tốc lên tới 600%.
• Hoạt động trên cả DeepSeek V4 Flash và V4 Pro.
• Có thể áp dụng cho các mô hình khác như Qwen và Gemma.
• Đánh bại các phương pháp phổ biến như Eagle3 và DFlash trong nhiều thử nghiệm.
Điều thú vị là DeepSeek không chỉ công bố kỹ thuật mà còn mở mã nguồn toàn bộ framework DeepSpec, cho phép cộng đồng huấn luyện và đánh giá các draft model cho speculative decoding.
Nếu các kết quả này được tái hiện trong production, DSpark có thể trở thành một trong những bước tiến quan trọng nhất của hạ tầng inference LLM trong năm 2026.