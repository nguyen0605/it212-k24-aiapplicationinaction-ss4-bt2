# BÀI 2: Tối ưu Prompt (Thực hành viết Prompt giải nghĩa Stack Trace và gỡ lỗi)

## 1. Nội dung Prompt sau khi tối ưu

```text
Hãy đóng vai trò là một chuyên gia gỡ lỗi Java (Java Debugger). Tôi đang chạy thử nghiệm một lớp Java quản lý người dùng (UserManager) và gặp lỗi sập chương trình.

Dưới đây là mã nguồn của class UserManager:
```java
import java.util.List;

public class UserManager {
    private List<String> users; 
    
    public void addUser(String user) {
        users.add(user); 
    }
}
```

Và đây là Stack Trace hiển thị trên console:
```text
Exception in thread "main" java.lang.NullPointerException: Cannot invoke "java.util.List.add(Object)" because "this.users" is null
 	at UserManager.addUser(UserManager.java:7)
 	at Main.main(Main.java:6)
```

Nhiệm vụ của bạn:
1. Giải thích nguyên nhân gốc rễ (Root Cause) của lỗi trên dựa vào mã nguồn và Stack Trace.
2. Đề xuất phương án sửa lỗi an toàn nhất (khởi tạo danh sách bằng ArrayList) mà không phá vỡ tính bao đóng (Encapsulation) của OOP (ví dụ không để lộ trực tiếp thuộc tính nội bộ ra ngoài).
3. Cung cấp mã nguồn Java hoàn chỉnh sau khi sửa lỗi. Giải thích ngắn gọn bằng tiếng Việt.
```

---

## 2. Minh chứng thực tế (Prompt & Phản hồi của AI)

```markdown
### Lượt Chat: Gỡ lỗi NullPointerException trong UserManager

**User Prompt:**
> Hãy đóng vai trò là một chuyên gia gỡ lỗi Java (Java Debugger). Tôi đang chạy thử nghiệm một lớp Java quản lý người dùng (UserManager) và gặp lỗi sập chương trình.
>
> Dưới đây là mã nguồn của class UserManager:
> ```java
> import java.util.List;
> 
> public class UserManager {
>     private List<String> users; 
>     
>     public void addUser(String user) {
>         users.add(user); 
>     }
> }
> ```
> 
> Và đây là Stack Trace hiển thị trên console:
> ```text
> Exception in thread "main" java.lang.NullPointerException: Cannot invoke "java.util.List.add(Object)" because "this.users" is null
>  	at UserManager.addUser(UserManager.java:7)
>  	at Main.main(Main.java:6)
> ```
> 
> Nhiệm vụ của bạn:
> 1. Giải thích nguyên nhân gốc rễ (Root Cause) của lỗi trên dựa vào mã nguồn và Stack Trace.
> 2. Đề xuất phương án sửa lỗi an toàn nhất (khởi tạo danh sách bằng ArrayList) mà không phá vỡ tính bao đóng (Encapsulation) của OOP (ví dụ không để lộ trực tiếp thuộc tính nội bộ ra ngoài).
> 3. Cung cấp mã nguồn Java hoàn chỉnh sau khi sửa lỗi. Giải thích ngắn gọn bằng tiếng Việt.

**AI Response:**
Xin chào, tôi là Java Debugger. Dưới đây là phân tích và giải pháp khắc phục lỗi cho bạn:

### 1. Nguyên nhân gốc rễ (Root Cause)
Lỗi `java.lang.NullPointerException` xảy ra ở dòng `users.add(user)` của file `UserManager.java:7` do biến danh sách `users` mới chỉ được khai báo kiểu dữ liệu `List<String>` nhưng chưa được khởi tạo đối tượng thực tế (giá trị mặc định của nó là `null`). 
Khi phương thức `addUser` được gọi và thực hiện hành vi thêm phần tử qua `users.add(user)`, máy ảo Java (JVM) không thể gọi phương thức `add()` trên một tham chiếu `null`, dẫn đến sập chương trình.

### 2. Phương án sửa lỗi an toàn
Để khắc phục lỗi này mà vẫn giữ nguyên nguyên lý bao đóng (Encapsulation) của OOP:
* **Khởi tạo danh sách:** Chúng ta nên khởi tạo `users` bằng `new ArrayList<>()` ngay khi khai báo hoặc trong hàm tạo (constructor). Điều này đảm bảo danh sách luôn tồn tại trước khi sử dụng.
* **Bảo vệ đóng gói:** Thuộc tính `users` được giữ ở mức truy cập `private`. Chúng ta không cung cấp trực tiếp setter cho `users` hoặc phương thức getter trả về trực tiếp tham chiếu của danh sách này nhằm ngăn chặn các đối tượng bên ngoài thay đổi cấu trúc dữ liệu nội bộ một cách không kiểm soát. Thay vào đó, nếu cần lấy danh sách, ta có thể trả về một danh sách không thể sửa đổi (`Collections.unmodifiableList(users)`).

### 3. Mã nguồn Java hoàn chỉnh sau khi sửa đổi

```java
import java.util.ArrayList;
import java.util.Collections;
import java.util.List;

public class UserManager {
    // Khởi tạo danh sách bằng ArrayList ngay khi khai báo để tránh NullPointerException
    private final List<String> users = new ArrayList<>();

    // Thêm người dùng vào danh sách (đảm bảo tính bao đóng)
    public void addUser(String user) {
        if (user != null && !user.trim().isEmpty()) {
            this.users.add(user);
        } else {
            throw new IllegalArgumentException("Tên người dùng không hợp lệ");
        }
    }

    // Trả về danh sách chỉ đọc để bảo toàn tính bao đóng, tránh chỉnh sửa trực tiếp từ bên ngoài
    public List<String> getUsers() {
        return Collections.unmodifiableList(this.users);
    }
}
```
```
