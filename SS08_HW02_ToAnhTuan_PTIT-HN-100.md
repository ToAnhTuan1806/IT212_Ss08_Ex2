# BÀI 2: THỰC HÀNH GỠ LỖI TỪ STACK TRACE

---

## Phần 1: Thiết kế Prompt gỡ lỗi (Debugging Prompt) tối ưu

> **Role:** Bạn là một Java Debugger chuyên nghiệp và là Chuyên gia tối ưu hóa mã nguồn cho các hệ thống Tài chính - Ngân hàng.
>
> **Context:** Khi chạy thử nghiệm phương thức lưu giao dịch của hệ thống SecureBank vào cơ sở dữ liệu quan hệ (H2 Database), hệ thống đột ngột bị sập và ném ra ngoại lệ hiển thị trên màn hình Console.
>
> **Task:** Hãy phân tích đoạn mã nguồn và Stack Trace được cung cấp dưới đây để thực hiện hai nhiệm vụ:
> 1. Giải nghĩa chi tiết thông báo lỗi và chỉ ra nguyên nhân gốc rễ (Root Cause) của sự cố.
> 2. Tối ưu và sửa đổi lại class `TransactionRepository` để xử lý triệt để lỗi này một cách an toàn.
>
> **Mã nguồn gây lỗi:**
> ```java
> import java.sql.Connection;
> import java.sql.PreparedStatement;
>  
> public class TransactionRepository {
>     private Connection connection;
>  
>     public void saveTransaction(String transactionId, Long userId, double amount) throws Exception {
>         // Lỗi logic: Không kiểm tra xem userId có tồn tại trong bảng Users hay không
>         // Dẫn đến lỗi vi phạm khóa ngoại (Foreign Key Constraint Violation) dưới CSDL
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
> **Dấu vết lỗi xuất hiện ở Console (Stack Trace):**
> ```text
> org.h2.jdbc.JdbcSQLIntegrityConstraintViolationException: Referential integrity constraint violation: "CONSTRAINT_FOREIGN_KEY_USER: PUBLIC.TRANSACTIONS FOREIGN KEY(USER_ID) REFERENCES PUBLIC.USERS(ID) (99)"; SQL statement:
>  INSERT INTO transactions (id, user_id, amount) VALUES (?, ?, ?) [23506-214] at org.h2.message.DbException.getJdbcSQLException(DbException.java:502)
> at TransactionRepository.saveTransaction(TransactionRepository.java:13) at Main.main(Main.java:10)
> ```
>
> **Ràng buộc sửa đổi mã nguồn (Technical Constraints):**
> - Bổ sung logic tiền kiểm tra (Pre-check): Thực hiện một câu lệnh `SELECT` để kiểm tra xem `userId` có thực sự tồn tại trong bảng `USERS` trước khi thực hiện câu lệnh `INSERT`.
> - Nếu `userId` không tồn tại, lập tức ném ra một ngoại lệ tùy chỉnh có tên là `UserNotFoundException` (hãy định nghĩa nhanh ngoại lệ này dưới dạng một `RuntimeException` hoặc `Exception` tùy chọn) kèm thông điệp rõ ràng, thay vì để CSDL ném lỗi làm sập hệ thống.
> - Đảm bảo đóng kín tài nguyên (`PreparedStatement`, `ResultSet`) sau khi sử dụng bằng cơ chế Try-with-resources để tránh rò rỉ bộ nhớ (Memory Leak).

---

## Phần 2: Minh chứng chạy thực tế (Text Log Biểu diễn Hội thoại với AI)

```text
[User]: (Nội dung Prompt gỡ lỗi ở Phần 1)

[AI]: 

### 1. Phân tích và Giải nghĩa nguyên nhân gốc rễ (Root Cause Analysis)

Dựa trên Stack Trace và mã nguồn được cung cấp, dưới đây là phân tích chi tiết về sự cố:

- **Ngoại lệ ném ra:** `org.h2.jdbc.JdbcSQLIntegrityConstraintViolationException` (Cụ thể là `Referential integrity constraint violation`).
- **Vị trí gây lỗi:** Lỗi xảy ra tại dòng số 13 trong file `TransactionRepository.java` (lệnh `ps.executeUpdate();`), được gọi từ hàm `main` tại dòng 10 của file `Main.java`.
- **Ý nghĩa thông báo lỗi:** `FOREIGN KEY(USER_ID) REFERENCES PUBLIC.USERS(ID) (99)`. Điều này chỉ ra rằng hệ thống đang cố gắng thêm một bản ghi vào bảng `TRANSACTIONS` với giá trị `user_id` là `99`. Tuy nhiên, trong bảng `USERS`, hoàn toàn không có bản ghi nào sở hữu `id = 99`.
- **Nguyên nhân gốc rễ (Root Cause):** Mã nguồn hiện tại đang thiếu đi bước kiểm tra tính hợp lệ của dữ liệu đầu vào (Data Validation) ở tầng ứng dụng. Khi ứng dụng chuyển thẳng dữ liệu xuống tầng CSDL, hệ quản trị cơ sở dữ liệu (RDBMS) đã kích hoạt cơ chế bảo vệ toàn vẹn dữ liệu và chặn hành vi này lại bằng một `Constraint Violation Exception`. Trong môi trường Enterprise, việc phụ thuộc hoàn toàn vào CSDL để bắt lỗi logic sẽ gây tốn tài nguyên và khó kiểm soát luồng nghiệp vụ.

---

### 2. Giải pháp và Mã nguồn đã sửa đổi an toàn

Để khắc phục, chúng ta sẽ tạo thêm custom exception `UserNotFoundException`. Đồng thời tại `TransactionRepository`, ta áp dụng mô hình "Fail-Fast" bằng cách chạy một câu lệnh `SELECT COUNT` để kiểm tra sự tồn tại của User. Nếu không tìm thấy, hệ thống sẽ chặn lại ngay lập tức tại tầng nghiệp vụ.

#### Định nghĩa ngoại lệ tùy chỉnh: `UserNotFoundException.java`

```java
package com.securebank.exception;

/**
 * Ngoại lệ tùy chỉnh được ném ra khi không tìm thấy UserId hợp lệ trong hệ thống.
 */
public class UserNotFoundException extends Exception {
    public UserNotFoundException(String message) {
        super(message);
    }
}
```

## Phần 3: Mã nguồn đã tối ưu: TransactionRepository.java
```java
import com.securebank.exception.UserNotFoundException;
import java.sql.Connection;
import java.sql.PreparedStatement;
import java.sql.ResultSet;

public class TransactionRepository {
    private Connection connection;

    /**
     * Lưu giao dịch vào cơ sở dữ liệu sau khi đã kiểm tra tính hợp lệ của UserId.
     *
     * @param transactionId ID của giao dịch
     * @param userId        ID của người dùng thực hiện giao dịch
     * @param amount        Số tiền giao dịch
     * @throws UserNotFoundException Nếu userId không tồn tại trong bảng USERS
     * @throws Exception             Nếu gặp các lỗi SQL hoặc hệ thống khác
     */
    public void saveTransaction(String transactionId, Long userId, double amount) throws Exception {
        // 1. Kiểm tra đầu vào cơ bản
        if (userId == null) {
            throw new IllegalArgumentException("UserId không được phép để null.");
        }

        // 2. Kiểm tra sự tồn tại của userId trong bảng USERS (Pre-check)
        String checkUserSql = "SELECT COUNT(1) FROM users WHERE id = ?";
        
        // Sử dụng Try-with-resources để tự động đóng tài nguyên, tránh rò rỉ bộ nhớ
        try (PreparedStatement checkPs = connection.prepareStatement(checkUserSql)) {
            checkPs.setLong(1, userId);
            try (ResultSet rs = checkPs.executeQuery()) {
                if (rs.next() && rs.getInt(1) == 0) {
                    // Nếu số lượng tìm thấy bằng 0 -> Ném ra ngoại lệ tùy chỉnh ngay lập tức
                    throw new UserNotFoundException("Không thể thực hiện giao dịch. Người dùng có ID [" + userId + "] không tồn tại trong hệ thống.");
                }
            }
        }

        // 3. Thực hiện câu lệnh INSERT an toàn sau khi đã vượt qua bước tiền kiểm tra
        String insertSql = "INSERT INTO transactions (id, user_id, amount) VALUES (?, ?, ?)";
        
        try (PreparedStatement insertPs = connection.prepareStatement(insertSql)) {
            insertPs.setString(1, transactionId);
            insertPs.setLong(2, userId);
            insertPs.setDouble(3, amount);
            insertPs.executeUpdate();
        }
    }
}