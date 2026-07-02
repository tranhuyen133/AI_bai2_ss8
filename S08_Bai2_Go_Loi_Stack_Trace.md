# Bài 2 (Session 12): Thực hành Gỡ lỗi từ Stack Trace

## Phần 1: Prompt gỡ lỗi (Debugging Prompt)

```text
# VAI TRÒ:
Bạn là một Java Debugger chuyên nghiệp, giỏi phân tích stack trace và sửa lỗi toàn vẹn dữ liệu (data integrity) trong ứng dụng JDBC/Spring.

# NHIỆM VỤ:
Phân tích và sửa lỗi cho phương thức saveTransaction dưới đây, dựa trên stack trace thực tế từ console.

# MÃ NGUỒN GÂY LỖI:
public class TransactionRepository {
    private Connection connection;

    public void saveTransaction(String transactionId, Long userId, double amount) throws Exception {
        String sql = "INSERT INTO transactions (id, user_id, amount) VALUES (?, ?, ?)";
        PreparedStatement ps = connection.prepareStatement(sql);
        ps.setString(1, transactionId);
        ps.setLong(2, userId);
        ps.setDouble(3, amount);
        ps.executeUpdate();
    }
}

# STACK TRACE (Console):
org.h2.jdbc.JdbcSQLIntegrityConstraintViolationException: Referential integrity constraint violation:
"CONSTRAINT_FOREIGN_KEY_USER: PUBLIC.TRANSACTIONS FOREIGN KEY(USER_ID) REFERENCES PUBLIC.USERS(ID) (99)";
SQL statement: INSERT INTO transactions (id, user_id, amount) VALUES (?, ?, ?) [23506-214]
    at TransactionRepository.saveTransaction(TransactionRepository.java:13)
    at Main.main(Main.java:10)

# RÀNG BUỘC:
1. Giải nghĩa rõ thông báo lỗi và chỉ ra NGUYÊN NHÂN GỐC RỄ (Root Cause).
2. Tối ưu lại hàm: BỔ SUNG bước kiểm tra userId có tồn tại trong bảng Users trước khi INSERT.
3. Nếu userId KHÔNG tồn tại → ném ngoại lệ tùy chỉnh UserNotFoundException (thay vì để CSDL ném lỗi làm sập hệ thống).
4. Dùng PreparedStatement có tham số hóa, đóng tài nguyên đúng cách (try-with-resources).

# ĐỊNH DẠNG ĐẦU RA:
1. Phần giải nghĩa nguyên nhân lỗi (Root Cause Analysis).
2. Code block Java: class UserNotFoundException.
3. Code block Java: class TransactionRepository đã sửa an toàn.
```

## Phần 2: Text log minh chứng (AI phản hồi)

> Lưu ý: Đề yêu cầu minh chứng thật — nên chạy lại prompt trên AI thật rồi thay bằng log của bạn.

```text
[User → AI]: (dán toàn bộ Prompt ở Phần 1)

[AI → Output]:

### Phân tích nguyên nhân gốc rễ (Root Cause)
- Lỗi: JdbcSQLIntegrityConstraintViolationException — vi phạm ràng buộc khóa ngoại CONSTRAINT_FOREIGN_KEY_USER.
- Ý nghĩa: bảng transactions có cột user_id tham chiếu tới Users(id). Câu INSERT cố lưu một giao dịch với user_id không tồn tại trong bảng Users → CSDL từ chối và ném lỗi.
- Root cause: Code không kiểm tra sự tồn tại của userId trước khi INSERT. Giá trị (99) trong thông báo là userId không có thật.
- Hệ quả: lỗi phát sinh ở tầng CSDL, không được xử lý ở tầng ứng dụng nên làm sập chương trình.

### UserNotFoundException.java
public class UserNotFoundException extends RuntimeException {
    public UserNotFoundException(String message) {
        super(message);
    }
}

### TransactionRepository.java (đã sửa an toàn)
import java.sql.Connection;
import java.sql.PreparedStatement;
import java.sql.ResultSet;

public class TransactionRepository {

    private Connection connection;

    public void saveTransaction(String transactionId, Long userId, double amount) throws Exception {
        // Bước 1: Kiểm tra userId có tồn tại trong bảng Users hay không
        if (!userExists(userId)) {
            throw new UserNotFoundException("Không tìm thấy user với id = " + userId);
        }

        // Bước 2: Chỉ INSERT khi user hợp lệ
        String sql = "INSERT INTO transactions (id, user_id, amount) VALUES (?, ?, ?)";
        try (PreparedStatement ps = connection.prepareStatement(sql)) {
            ps.setString(1, transactionId);
            ps.setLong(2, userId);
            ps.setDouble(3, amount);
            ps.executeUpdate();
        }
    }

    private boolean userExists(Long userId) throws Exception {
        String checkSql = "SELECT 1 FROM users WHERE id = ?";
        try (PreparedStatement ps = connection.prepareStatement(checkSql)) {
            ps.setLong(1, userId);
            try (ResultSet rs = ps.executeQuery()) {
                return rs.next();
            }
        }
    }
}
```
