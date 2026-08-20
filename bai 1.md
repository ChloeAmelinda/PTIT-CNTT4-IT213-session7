### **Đáp án lựa chọn: Phương án C**

**Giải thích lý do lựa chọn:**

Phương án C là lựa chọn tối ưu vì **giữ nguyên cấu trúc dữ liệu hiện tại của Production**, cụ thể cột `embedding` vẫn là `vector(1536)`, đồng thời tránh việc phải thay đổi schema database mỗi khi chuyển đổi môi trường.

Nguyên nhân trực tiếp của lỗi là số chiều của vector không giống nhau:

* Production: `text-embedding-3-small` → **1536 chiều**  
* Local: `all-minilm` → **384 chiều**  
* PostgreSQL đang yêu cầu: `vector(1536)`  
* Local lại gửi vào: `vector(384)`

Do đó, thay vì thay đổi database để phù hợp với model 384 chiều, ta nên **chọn model embedding có cùng số chiều với schema hiện tại**.

Ở môi trường Local có thể sử dụng một model chạy qua Ollama có output phù hợp với hệ thống, hoặc tiếp tục sử dụng OpenAI Embedding với API Key riêng cho Dev. Cách này giúp cả Dev và Prod sử dụng **cùng một chuẩn vector dimension**, từ đó giảm nguy cơ phát sinh lỗi khi triển khai.

Đặc biệt, việc giữ cùng một embedding model hoặc ít nhất cùng một chuẩn embedding giữa các môi trường còn giúp kết quả **Cosine Similarity có tính nhất quán hơn**. Nếu Dev dùng một model hoàn toàn khác Prod, dù cố ép về cùng số chiều thì chất lượng và không gian ngữ nghĩa của vector vẫn có thể khác nhau.

Về mặt quản lý hạ tầng, phương án C cũng đơn giản hơn vì không cần viết script để liên tục thay đổi schema database khi chuyển môi trường. Database Production được bảo toàn, hạn chế nguy cơ mất dữ liệu hoặc lỗi migration.

### **Phân tích các phương án loại trừ**

**Phương án A – Không tối ưu**

Việc thay đổi cột từ `vector(1536)` thành `vector(384)` ở Local có thể giải quyết lỗi trước mắt. Tuy nhiên, cách này tạo ra sự khác biệt về schema giữa Dev và Prod.

Khi triển khai lên Production, phải tiếp tục chạy migration để đổi ngược về `vector(1536)`. Nếu thực hiện sai thứ tự hoặc migration không chính xác có thể gây lỗi hệ thống hoặc ảnh hưởng đến dữ liệu.

Ngoài ra, việc thay đổi schema liên tục làm quy trình CI/CD phức tạp hơn và tăng rủi ro khi vận hành. Vì vậy, A chỉ phù hợp khi hai môi trường thực sự cần schema khác nhau và có quy trình migration được quản lý chặt chẽ.

**Phương án B – Có thể sử dụng nhưng chưa tối ưu bằng C**

B có ưu điểm là tách biệt hoàn toàn dữ liệu Local và Production:

* `vector_store_local` → 384 chiều  
* `vector_store_prod` → 1536 chiều

Cách này không làm thay đổi cấu trúc bảng Production và có thể vận hành được. Tuy nhiên, nó tạo thêm bảng và cấu hình riêng, làm hệ thống phức tạp hơn.

Quan trọng hơn, dữ liệu vector 384 chiều và 1536 chiều nằm trong **hai không gian embedding khác nhau**, nên kết quả tìm kiếm tương đồng ở Local có thể không phản ánh chính xác kết quả khi chạy Production. Điều này có thể gây khó khăn khi kiểm thử tính năng Top 3 ticket tương tự.

### **Kết luận**

**Chọn phương án C** vì đây là phương án phù hợp nhất với nguyên tắc:

> **Giữ ổn định schema Production và đồng nhất chuẩn embedding giữa các môi trường.**

Phương án này giúp giảm rủi ro migration database, đơn giản hóa việc triển khai Dev/Prod và quan trọng nhất là đảm bảo hệ thống tìm kiếm vector có **tính nhất quán về không gian ngữ nghĩa**.

**Xếp hạng:**  
**C \> B \> A**

Trong đó, **C là lựa chọn tối ưu**, B là phương án có thể chấp nhận nếu cần tách biệt dữ liệu mạnh giữa các môi trường, còn A có rủi ro vận hành cao nhất.

