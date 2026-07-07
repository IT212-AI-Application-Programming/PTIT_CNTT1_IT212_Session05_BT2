# Bài 2: Tối ưu Prompt (Kỹ thuật Multiple Options, Trade-offs và Phân tích Giả định)

## 1. Nội dung Prompt sau khi tối ưu

Dưới đây là Prompt đã được tối ưu hóa bằng cách kết hợp 3 kỹ thuật tư duy kiến trúc (Multiple Options, Trade-offs, What-if Scenario). Việc này ép AI không chỉ đóng vai "thợ gõ code" (Coder) mà phải làm việc như một Kiến trúc sư Hệ thống (Software Architect).

> **[Vai trò]** Hãy đóng vai trò là một Software Architect (Kiến trúc sư phần mềm) chuyên về hệ thống phân tán và chịu tải cao.
> 
> **[Ngữ cảnh]** Tôi đang xây dựng một Notification Service bằng Spring Boot để gửi thông báo (Email/SMS) cho 1 triệu người dùng khi có sự kiện khuyến mãi flash-sale. Nếu dùng phương thức đồng bộ (Synchronous) gọi thẳng API nhà cung cấp, hệ thống lập tức bị nghẽn và bắn lỗi Timeout.
> 
> **[Yêu cầu & Kỹ thuật áp dụng]** Đừng vội viết code ngay. Hãy phân tích bài toán và cung cấp cho tôi các nội dung sau:
> 1. **(Multiple Options):** Đề xuất ít nhất 3 giải pháp kiến trúc khác nhau để xử lý bất đồng bộ (Asynchronous) tác vụ gửi email/SMS này.
> 2. **(Trade-offs):** Lập một bảng so sánh chi tiết (dạng Markdown) đánh giá 3 giải pháp trên dựa vào các tiêu chí: Ưu điểm, Nhược điểm, Độ phức tạp triển khai, Khả năng mở rộng (Scalability), và Khả năng chống mất dữ liệu (Fault Tolerance).
> 3. **(What-if Scenario):** Phân tích kịch bản rủi ro: "Điều gì sẽ xảy ra nếu vào ngày Black Friday, lượng tải đột ngột (Spike Load) tăng gấp 5 lần (5 triệu user) chỉ trong 1 phút?". Trong kịch bản này, phương án nào sẽ làm sập Server, phương án nào sẽ "sống sót" và tại sao?
> 
> **[Định dạng]** Trình bày phần phân tích kiến trúc trước (bao gồm Bảng so sánh). Sau đó, chọn ra phương án tốt nhất theo kịch bản Black Friday và viết cho tôi một đoạn mã nguồn Java (Spring Boot) để cấu hình nền tảng cho phương án đó.

---

## 2. Kết quả trả về từ AI (Giải pháp Kiến trúc & Mã nguồn)

Dưới đây là kết quả phân tích hệ thống xuất sắc do AI sinh ra, thể hiện rõ khả năng tư duy đa chiều:

### 2.1. Đề xuất 3 giải pháp kiến trúc (Multiple Options)
- **Giải pháp 1: Spring Boot `@Async` (In-memory Thread Pool):** Chạy bất đồng bộ trực tiếp trên bộ nhớ bằng cách tận dụng các luồng (Thread) chạy nền của ứng dụng hiện tại.
- **Giải pháp 2: Message Broker (RabbitMQ / Apache Kafka):** Đẩy thông điệp gửi email vào một hàng đợi tin nhắn (Queue) hoàn toàn độc lập. Các máy chủ (Worker/Consumer) sẽ từ từ kéo tin nhắn từ hàng đợi ra xử lý (Event-driven Architecture).
- **Giải pháp 3: Batch Processing & Database Polling (Spring Batch / Quartz):** Lưu trạng thái cần gửi email vào Database (bảng `Notification_Queue` có status = `PENDING`). Một Cronjob chạy ngầm sẽ quét Database liên tục theo lô (Batch) để gửi rồi chuyển trạng thái thành `SENT`.

### 2.2. Bảng phân tích Đánh đổi (Trade-offs)

| Tiêu chí | Giải pháp 1: Spring `@Async` | Giải pháp 2: Message Queue (RabbitMQ) | Giải pháp 3: Batch Processing (DB) |
| :--- | :--- | :--- | :--- |
| **Ưu điểm** | Cực kỳ dễ code, không tốn tiền cài đặt thêm server bên ngoài. | Tách biệt hoàn toàn, chịu tải khổng lồ, không bao giờ rơi mất tin nhắn. | Quản lý được trạng thái chính xác (ai gửi lỗi, ai thành công), dễ Retry. |
| **Nhược điểm** | Mất sạch dữ liệu nếu Server Crash. Không scale ngang được. | Phải thiết lập, giám sát và bảo trì thêm cụm server Queue. Code phân tán. | Database có thể bị quá tải (Bottleneck) khi phải liên tục đọc/ghi số lượng lớn. |
| **Độ phức tạp** | Rất thấp (Low) | Cao (High) | Trung bình (Medium) |
| **Scalability** | Kém (Bị giới hạn bởi RAM/CPU của một con server đang chạy ứng dụng). | Cực kỳ cao (Có thể cắm thêm hàng trăm Worker để gửi cùng lúc nếu nghẽn). | Trung bình (Bị thắt nút cổ chai tại băng thông I/O của Database). |
| **Fault Tolerance** | Bằng 0 (Ứng dụng rớt mạng là mất sạch tác vụ đang treo trên RAM). | Tuyệt vời (Tin nhắn nằm an toàn trên ổ cứng Queue, Worker chết bật lại vẫn gửi tiếp). | Rất tốt (Dữ liệu nằm sẵn trong CSDL, chết bật lại quét tiếp từ DB). |

### 2.3. Phân tích Giả định (What-if Scenario: Spike Load 5 Triệu Request)
**Điều gì xảy ra khi tải tăng vọt 5 triệu request trong 1 phút?**
- **Sập Server (Crash):** Phương án 1 (`@Async`) sẽ lập tức làm ứng dụng chết đứng. Khi nhận 5 triệu request, bộ nhớ RAM phải gánh hàng triệu đối tượng chờ xử lý, dẫn tới lỗi tràn bộ nhớ `OutOfMemoryError (OOM)`. Toàn bộ email chưa gửi sẽ bốc hơi.
- **Tê liệt Database:** Phương án 3 (Batch) sẽ khiến Database bị khóa bảng (Table Lock/Deadlock) do phải thực thi lệnh `INSERT` 5 triệu dòng trong 1 phút, kéo sập chung các hệ thống khác (như thanh toán, giỏ hàng) đang dùng chung Database.
- **Sống sót (Survivor):** Chỉ có **Phương án 2 (Message Queue)** sống sót nguyên vẹn. Queue hoạt động như một "Bộ giảm xóc" (Shock Absorber). 5 triệu request sẽ được đẩy cực nhanh vào hàng đợi RabbitMQ (vốn thiết kế chỉ để hứng tin nhắn nên đáp ứng chưa tới 1 mili-giây). Khách hàng có thể nhận email chậm hơn 5 phút do Worker gửi từ từ, nhưng máy chủ ứng dụng chính vẫn nhẹ tênh, bảo vệ tuyệt đối trải nghiệm giỏ hàng và thanh toán.

### 2.4. Mã nguồn Java cấu hình kiến trúc tối ưu (RabbitMQ)
Dựa vào phân tích trên, kiến trúc Message Queue là bắt buộc cho tải lớn. Dưới đây là mã nguồn khởi tạo tầng Producer (Đẩy tin nhắn) bằng `RabbitTemplate` trong Spring Boot.

```java
import org.springframework.amqp.rabbit.core.RabbitTemplate;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.stereotype.Service;
import java.util.List;

@Service
public class NotificationProducerService {

    @Autowired
    private RabbitTemplate rabbitTemplate;

    // Tên Exchange và RoutingKey định nghĩa tĩnh
    private static final String EXCHANGE_NAME = "notification.exchange";
    private static final String ROUTING_KEY = "email.routing.key";

    /**
     * Phương thức này không thực hiện gửi email trực tiếp.
     * Nhiệm vụ duy nhất là ĐẨY CÔNG VIỆC sang một máy chủ khác (RabbitMQ).
     */
    public void pushNotificationToQueue(List<String> userEmails, String promotionContent) {
        for (String email : userEmails) {
            // Đóng gói thông tin
            EmailPayload payload = new EmailPayload(email, promotionContent);
            
            // Convert thành JSON và đẩy vào hàng đợi cực nhanh
            rabbitTemplate.convertAndSend(EXCHANGE_NAME, ROUTING_KEY, payload);
        }
        
        // Luồng API chính lập tức trả về phản hồi cho người dùng 
        // không hề có hiện tượng Timeout dù gửi cho hàng triệu email.
        System.out.println("Đã ủy thác thành công " + userEmails.size() + " tác vụ gửi email vào Queue.");
    }
}
```
