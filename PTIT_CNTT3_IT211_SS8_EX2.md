# BÀI 2: Thực hành Gỡ lỗi từ Stack Trace

---

### 1. Nội dung Prompt gỡ lỗi tối ưu thiết kế (Áp dụng cấu trúc 5 thành phần cốt lõi)

> **Role:** Hãy đóng vai trò là một chuyên gia gỡ lỗi Java xuất sắc (Java Debugger) kiêm Chuyên gia tối ưu hóa cơ sở dữ liệu quan hệ (Database Administrator/Database Engineer).
> **Context:** Hệ thống ngân hàng 'SecureBank' sử dụng cơ sở dữ liệu H2 để chạy thử nghiệm các giao dịch. Khi gọi hàm lưu thông tin giao dịch, ứng dụng lập tức bị sập và trả về một ngoại lệ liên quan đến tính toàn vẹn dữ liệu. Dưới đây là mã nguồn của Repository và nhật ký lỗi (Stack Trace) thu được từ Console:
>
> *Mã nguồn gây lỗi:*
> ```java
> import java.sql.Connection;
> import java.sql.PreparedStatement;
>  
> public class TransactionRepository {
>     private Connection connection;
>  
>     public void saveTransaction(String transactionId, Long userId, double amount) throws Exception {
>         String sql = "INSERT INTO transactions (id, user_id, amount) VALUES (?, ?, ?)";
>         PreparedStatement ps = connection.prepareStatement(sql);
>         ps.setString(1, transactionId);
>         ps.setLong(2, userId);
>         ps.setDouble(3, amount);
>         ps.executeUpdate();
>     }
> }
> ```
>
> *Dấu vết lỗi xuất hiện ở Console (Stack Trace):*
> ```text
> org.h2.jdbc.JdbcSQLIntegrityConstraintViolationException: Referential integrity constraint violation: "CONSTRAINT_FOREIGN_KEY_USER: PUBLIC.TRANSACTIONS FOREIGN KEY(USER_ID) REFERENCES PUBLIC.USERS(ID) (99)"; SQL statement:
>  INSERT INTO transactions (id, user_id, amount) VALUES (?, ?, ?) [23506-214] at org.h2.message.DbException.getJdbcSQLException(DbException.java:502)
> at TransactionRepository.saveTransaction(TransactionRepository.java:13) at Main.main(Main.java:10)
> ```
>
> **Goal:** Nhiệm vụ của bạn là giải nghĩa chi tiết thông báo lỗi trên để chỉ ra nguyên nhân gốc rễ (Root Cause) của sự cố rò rỉ và sập luồng dữ liệu này.
> **Constraint:** Tối ưu hóa lại hàm `saveTransaction`:
> 1. Bổ sung một hàm phụ trợ hoặc câu lệnh truy vấn để kiểm tra xem `userId` có tồn tại trong bảng `USERS` của cơ sở dữ liệu hay không trước khi thực hiện câu lệnh `INSERT`.
> 2. Nếu `userId` không tồn tại, hãy chủ động ném ra ngoại lệ tùy chỉnh (Custom Exception) có tên là `UserNotFoundException` kèm thông báo lỗi rõ ràng, thay vì để cơ sở dữ liệu ném lỗi thô làm sập hệ thống.
> 3. Đảm bảo đóng tài nguyên (`PreparedStatement`, `ResultSet`) an toàn bằng cấu trúc `try-with-resources`.
     > **Format:** Trình bày phản hồi rõ ràng thành 2 phần: (1) Giải nghĩa lỗi và chỉ ra nguyên nhân gốc rễ, (2) Khối mã nguồn Java hoàn chỉnh đã sửa đổi an toàn có kèm chú thích tiếng Việt.

---

### 2. Minh chứng chạy thực tế: Toàn bộ phản hồi của AI

Chào bạn, tôi đã phân tích mã nguồn và dấu vết lỗi cơ sở dữ liệu từ Console của bạn. Dưới đây là báo cáo giải nghĩa lỗi và phương án khắc phục an toàn chuẩn mã nguồn doanh nghiệp:

#### Phần 1: Giải nghĩa lỗi & Nguyên nhân gốc rễ (Root Cause Analysis)

Dựa trên thông báo Stack Trace: `Referential integrity constraint violation: "CONSTRAINT_FOREIGN_KEY_USER: PUBLIC.TRANSACTIONS FOREIGN KEY(USER_ID) REFERENCES PUBLIC.USERS(ID) (99)" at TransactionRepository.saveTransaction(TransactionRepository.java:13)`, nguyên nhân cốt lõi được xác định như sau:

1. **Vi phạm ràng buộc khóa ngoại (Foreign Key Constraint Violation):** Trong thiết kế cơ sở dữ liệu của SecureBank, bảng `TRANSACTIONS` có thuộc tính `USER_ID` đóng vai trò là một khóa ngoại (Foreign Key) tham chiếu trực tiếp đến cột `ID` của bảng `USERS`.
2. **Dữ liệu mồ côi (Orphan Data Entry):** Tại dòng 13 (`ps.executeUpdate();`), mã nguồn thực hiện chèn một bản ghi giao dịch có giá trị `userId = 99` (được hiển thị qua ký tự `(99)` trong log lỗi). Tuy nhiên, trong bảng `USERS` hiện tại hoàn toàn **không tồn tại** bất kỳ bản ghi nhân viên hay khách hàng nào có `ID = 99`.
3. **Hệ quả sập luồng:** Công cụ cơ sở dữ liệu H2 đã kích hoạt rào chắn bảo vệ để ngăn chặn việc chèn dữ liệu rác, lập tức ném ngược ngoại lệ mã lỗi `[23506-214]` lên tầng ứng dụng. Do tầng Java Code của bạn không có cơ chế kiểm tra trước, ứng dụng đã bị sập (Crash) ngay tại thời điểm runtime.

---

#### Phần 2: Mã nguồn Java hoàn chỉnh đã sửa đổi an toàn

Để khắc phục triệt để, chúng ta khai báo thêm lớp ngoại lệ tùy chỉnh `UserNotFoundException`. Trong lớp `TransactionRepository`, ta áp dụng câu lệnh điều kiện bảo vệ (Guard Clause) bằng cách chạy một câu lệnh `SELECT` nhanh để xác định sự tồn tại của người dùng trước khi tiến hành ghi dữ liệu giao dịch.

##### 1. Khai báo Lớp ngoại lệ tùy chỉnh (UserNotFoundException)

```java
package com.securebank.repository.exception;

/**
 * Ngoại lệ nghiệp vụ khi không tìm thấy thông tin khách hàng trong cơ sở dữ liệu.
 */
public class UserNotFoundException extends RuntimeException {
    public UserNotFoundException(String message) {
        super(message);
    }
}
```
#### 2. Lớp Repository tối ưu hóa, phòng vệ dữ liệu (TransactionRepository)
```Java
package com.securebank.repository;

import com.securebank.repository.exception.UserNotFoundException;
import java.sql.Connection;
import java.sql.PreparedStatement;
import java.sql.ResultSet;

public class TransactionRepository {
    
    private Connection connection;

    // Constructor nhận kết nối database từ Connection Pool
    public TransactionRepository(Connection connection) {
        this.connection = connection;
    }

    /**
     * Lưu trữ thông tin giao dịch an toàn vào cơ sở dữ liệu.
     * @param transactionId Mã định danh giao dịch
     * @param userId Mã định danh người dùng
     * @param amount Số tiền giao dịch
     * @throws UserNotFoundException nếu userId không tồn tại trong bảng USERS
     * @throws Exception nếu xảy ra các lỗi kết nối SQL khác
     */
    public void saveTransaction(String transactionId, Long userId, double amount) throws Exception {
        // 🛡️ Bước 1: Kiểm duyệt các điều kiện biên đầu vào cấp ứng dụng
        if (transactionId == null || transactionId.trim().isEmpty()) {
            throw new IllegalArgumentException("Mã giao dịch (transactionId) không được để trống.");
        }
        if (userId == null) {
            throw new IllegalArgumentException("Mã người dùng (userId) không được mang giá trị null.");
        }
        if (amount <= 0) {
            throw new IllegalArgumentException("Số tiền thực hiện giao dịch phải lớn hơn 0.");
        }

        // 🛡️ Bước 2: Chạy câu lệnh kiểm tra sự tồn tại của khách hàng trong bảng USERS trước
        String checkUserSql = "SELECT 1 FROM users WHERE id = ?";
        
        // Sử dụng try-with-resources để tự động giải phóng tài nguyên PreparedStatement và ResultSet an toàn
        try (PreparedStatement checkPs = connection.prepareStatement(checkUserSql)) {
            checkPs.setLong(1, userId);
            
            try (ResultSet rs = checkPs.executeQuery()) {
                if (!rs.next()) {
                    // 🛡️ Nếu ResultSet trống, chứng tỏ user không tồn tại -> Chủ động ném lỗi nghiệp vụ, chặn đứng Insert lỗi
                    throw new UserNotFoundException("Giao dịch thất bại: Người dùng có ID '" + userId + "' không tồn tại trên hệ thống.");
                }
            }
        }

        // 🛡️ Bước 3: Thực hiện câu lệnh INSERT khi và chỉ khi userId đã được xác thực hợp lệ
        String insertSql = "INSERT INTO transactions (id, user_id, amount) VALUES (?, ?, ?)";
        
        try (PreparedStatement insertPs = connection.prepareStatement(insertSql)) {
            insertPs.setString(1, transactionId);
            insertPs.setLong(2, userId);
            insertPs.setDouble(3, amount);
            
            // Thực thi ghi dữ liệu an toàn 100%, loại bỏ hoàn toàn rủi ro Foreign Key Constraint Violation
            insertPs.executeUpdate();
        }
    }
}
```