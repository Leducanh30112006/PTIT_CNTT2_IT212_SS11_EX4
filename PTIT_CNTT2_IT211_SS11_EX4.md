# Bài 4: Chiến Lược Sinh Dữ Liệu Giả Lập & Test Case

## 1. Mega-Prompt

```text
Đóng vai Senior Java Developer.

Hãy thực hiện các yêu cầu sau:

1. Sinh Mock Data dạng JSON gồm 5 user:
- Đăng nhập đúng.
- Sai mật khẩu.
- Tài khoản bị khóa.
- Username chứa SQL Injection.
- Mật khẩu rỗng.

2. Giả định phương thức:
login(String username, String password)

3. Sinh mã nguồn JUnit 5 bằng Java để đọc Mock Data và kiểm thử đầy đủ 5 trường hợp trên.

Chỉ trả về:
- Code block JSON.
- Code block Java.
```

---

## 2. Mock Data (JSON)

```json
[
  {
    "username": "admin",
    "password": "123456",
    "expected": "SUCCESS"
  },
  {
    "username": "admin",
    "password": "wrong123",
    "expected": "INVALID_PASSWORD"
  },
  {
    "username": "lockedUser",
    "password": "123456",
    "expected": "ACCOUNT_LOCKED"
  },
  {
    "username": "' OR '1'='1",
    "password": "123456",
    "expected": "INVALID_USERNAME"
  },
  {
    "username": "user01",
    "password": "",
    "expected": "EMPTY_PASSWORD"
  }
]
```

---

## 3. JUnit 5 Test

```java
import org.junit.jupiter.api.Test;
import static org.junit.jupiter.api.Assertions.*;

public class UserAuthenticationTest {

    UserAuthentication auth = new UserAuthentication();

    @Test
    void testLogin() {

        assertEquals("SUCCESS",
                auth.login("admin", "123456"));

        assertEquals("INVALID_PASSWORD",
                auth.login("admin", "wrong123"));

        assertEquals("ACCOUNT_LOCKED",
                auth.login("lockedUser", "123456"));

        assertEquals("INVALID_USERNAME",
                auth.login("' OR '1'='1", "123456"));

        assertEquals("EMPTY_PASSWORD",
                auth.login("user01", ""));
    }
}
```