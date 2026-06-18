## **1\. Đáp án lựa chọn**

**Phương án C là phương án chính xác và thể hiện đúng bản chất của quy trình Iterative Prompting nhất.**

## **2\. Phân tích chi tiết phương án tối ưu (Phương án C)**

**Phương án C thể hiện trọn vẹn tư duy cốt lõi của Iterative Prompting qua chu kỳ 3 bước khép kín: Đánh giá \-\> Nhận diện lỗi \-\> Tinh chỉnh.**

* **Bước 1: Đánh giá (Evaluation): Người dùng không chấp nhận ngay kết quả đầu tiên của AI mà tiến hành chạy thử, phân tích mã nguồn và nhận thấy thuật toán duyệt từ 2 đến n−1 có độ phức tạp thời gian quá lớn (O(n)), không đáp ứng được yêu cầu về hiệu năng khi xử lý số lớn.**  
* **Bước 2: Nhận diện lỗi (Feedback/Error Identification): Thay vì chỉ chê bai chung chung, người dùng đã cô lập và chỉ rõ vị trí/nguyên nhân gây chậm cho AI biết: *"vòng lặp chạy đến n-1 quá chậm đối với số lớn"*. Điều này giúp AI thu hẹp phạm vi cần sửa đổi.**  
* **Bước 3: Tinh chỉnh (Refinement): Người dùng cung cấp một chỉ dẫn nâng cấp cụ thể, định hướng giải pháp kỹ thuật rõ ràng cho AI: *"yêu cầu sửa vòng lặp chỉ chạy đến căn bậc hai của n để giảm độ phức tạp thuật toán từ O(n) xuống O(n​)"*.**

**Vai trò thực tế: Việc giữ nguyên phiên chat cũ giúp tận dụng tối đa cơ chế "Context Window" (Cửa sổ ngữ cảnh) của AI. AI sẽ ghi nhớ đoạn code cũ ở lượt chat trước và chỉ tập trung sửa đổi đúng phần logic vòng lặp theo yêu cầu mới, giúp tiết kiệm thời gian và giữ được tính nhất quán của mã nguồn.**

## **3\. Phân tích tại sao các phương án còn lại chưa tốt**

### **Phương án A**

* **Sai lầm về tư duy: Đây là tư duy "bỏ cuộc sớm" và coi AI là một công cụ hoàn hảo ngay từ lần gõ phím đầu tiên (One-shot prompting thành công 100%).**  
* **Hệ quả thực tế: Người dùng không tận dụng được tối đa năng lực hỗ trợ của AI. Trong thực tế phát triển phần mềm, việc AI đưa ra phương án đầu tiên chưa tối ưu là rất bình thường. Nếu bỏ cuộc ngay, bạn sẽ mất đi cơ hội huấn luyện AI tạo ra các module code phức tạp hơn mà bản thân có thể lười hoặc tốn thời gian để tự gõ lại.**

### **Phương án B**

* **Sai lầm về tư duy: Mở phiên chat mới sẽ làm xóa sạch toàn bộ ngữ cảnh (Context) trước đó. Việc dán lại prompt cũ và chỉ thay đổi định dạng chữ hoa/chữ thường (Uppercase) hoàn toàn không cung cấp thêm bất kỳ dữ kiện kỹ thuật hay logic mới nào cho AI.**  
* **Hệ quả thực tế: AI rất có thể sẽ lặp lại vết xe đổ và tiếp tục sinh ra đoạn code duyệt từ 2 đến n−1 như cũ (hoặc một biến thể khác tương tự nhưng vẫn không tối ưu). Cách làm này mang tính chất "may rủi", lãng phí tài nguyên và không thể hiện một tư duy làm việc có hệ thống của một kỹ sư phần mềm.**

