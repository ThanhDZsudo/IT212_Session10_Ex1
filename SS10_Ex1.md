# BÀI 1: Phân Tích & Lựa Chọn Chiến Lược Tài Liệu Hóa (Dạng Phân tích)

**Đáp án lựa chọn:** Phương án B

### 1. Lý do Phương án B là lựa chọn tối ưu nhất

Phương án B phát huy tối đa sức mạnh của các công cụ AI phân tích mã nguồn nguyên bản (Codebase-aware AI tools như Antigravity/Cursor), đặc biệt phù hợp để giải quyết các luồng nghiệp vụ phức tạp:

* **Lập chỉ mục toàn cục (Global Indexing & RAG):** Bằng cách index toàn bộ thư mục `Guai-api`, AI nắm được bức tranh tổng thể của toàn bộ dự án. Nó hiểu được cấu trúc thư mục và mối quan hệ phụ thuộc (Dependency) giữa các lớp.
* **Truy vết luồng thực thi (Execution Flow Tracing):** Khi được cung cấp điểm neo (API endpoint `/api/v1/checkout`), AI có khả năng tự động "lần theo dấu vết" từ Controller, đi ngược lên JWT Filter để xác định quyền (Pre-conditions), đi sâu xuống Service để phân tích logic tính toán (Main flow), và tới Repository/Exception Handler để bắt các lỗi (Exceptions). 
* **Đầu ra chuẩn hóa (Structured Output):** Prompt yêu cầu rõ vai trò (System Analyst) và định dạng đầu ra (SRS format: Pre-conditions, Main flow, Exceptions). Điều này giúp AI trực tiếp chuyển đổi ngôn ngữ máy (code) thành ngôn ngữ nghiệp vụ (business logic) mà không cần con người phải tự tổng hợp lại.

### 2. Phân tích lỗ hổng logic và rủi ro của các phương án còn lại

**Phương án A (VSCode + Copilot - Bôi đen từng đoạn):**
* **Thất thoát ngữ cảnh toàn cục (Context Loss):** AI chỉ nhìn thấy "cái cây" mà không thấy "cánh rừng". Nó có thể giải thích rất tốt một hàm tính tổng tiền làm gì, nhưng hoàn toàn không biết hàm đó được gọi khi nào, phân quyền ra sao trong toàn bộ luồng Checkout.
* **Lỗi rãnh hẹp (Silo Effect):** Rất dễ bỏ sót các logic ngầm định như Security Filter (JWT) hay các lớp Interceptor, vì người dùng thường chỉ tập trung bôi đen code trong Service hoặc Controller.
* **Tốn kém nguồn lực:** Con người phải đóng vai trò "máy khâu" để chắp vá hàng chục đoạn giải thích rời rạc thành một tài liệu SRS thống nhất. Rất dễ xảy ra sai sót và mâu thuẫn văn bản.

**Phương án C (Copy/Paste thủ công vào Web ChatGPT/Gemini):**
* **Hạn chế cửa sổ ngữ cảnh (Token Limit & Truncation):** Việc dán 5 file Java lớn cùng lúc có thể vượt quá giới hạn token của giao diện web, hoặc gây ra hiện tượng "Lost in the Middle" (AI quên hoặc bỏ qua các thông tin nằm ở giữa đoạn văn bản dài).
* **Rủi ro thiếu sót file (Incomplete Context):** Luồng thanh toán có thể âm thầm gọi đến các class tiện ích (Utils), cấu hình (Config) hoặc entity dùng chung mà người dùng không nhận ra để copy vào. AI sẽ bị thiếu context để giải nghĩa các biến/hàm này, dẫn đến tài liệu SRS bị "ảo giác" (Hallucination) hoặc không chính xác.
* **Bảo mật thông tin (Security Risk):** Việc copy thủ công mã nguồn lõi của doanh nghiệp dán lên các công cụ public web UI thường vi phạm nghiêm trọng chính sách bảo mật dữ liệu (Data Loss Prevention) của công ty.