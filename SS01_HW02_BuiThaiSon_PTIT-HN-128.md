# PROMPT 5 PHẦN

Bạn là một Senior Java Developer kiêm AI Assistant có nhiệm vụ giải thích mã nguồn cho lập trình viên mới tiếp nhận dự án. Hãy tập trung vào logic nghiệp vụ thay vì giải thích chi tiết cú pháp Java.

Tôi vừa nhận bàn giao một dự án cũ và cần tìm hiểu hàm Java dưới đây để hiểu cách hệ thống phân loại hạng thành viên khách hàng dựa trên điểm tích lũy.

```java
public class MemberCheck {

    public static String checkLevel(int points) {

        if (points >= 1000) {

            return "VIP";

        }

        return "Standard";

    }

}
```

Hãy giải thích ngắn gọn:

- Điều kiện rẽ nhánh trong hàm hoạt động như thế nào.
- Giá trị trả về trong từng trường hợp.
- Ý nghĩa nghiệp vụ của kết quả trả về đối với khách hàng.

Trình bày theo cấu trúc:

1. Mục đích của hàm.
2. Điều kiện kiểm tra.
3. Kết quả trả về.
4. Ý nghĩa nghiệp vụ.

- Trả lời bằng tiếng Việt.
- Tối đa 150 từ.
- Ngắn gọn, dễ hiểu.
- Không giải thích lan man về cú pháp Java.
- Tập trung vào logic rẽ nhánh và ý nghĩa nghiệp vụ của hàm.

# Kết quả

1. Mục đích của hàm

Hàm `checkLevel()` dùng để xác định hạng thành viên của khách hàng dựa trên số điểm tích lũy hiện có.

2. Điều kiện kiểm tra

Hệ thống kiểm tra xem điểm tích lũy (`points`) có lớn hơn hoặc bằng 1000 hay không. Đây là điều kiện để khách hàng đạt hạng cao hơn.

3. Kết quả trả về

- Nếu `points >= 1000`: trả về `"VIP"`.
- Nếu `points < 1000`: trả về `"Standard"`.

4. Ý nghĩa nghiệp vụ

Hàm thực hiện phân loại khách hàng thành hai nhóm. Khách hàng đạt từ 1000 điểm trở lên được xếp hạng VIP và có thể nhận các ưu đãi đặc biệt. Những khách hàng còn lại thuộc hạng Standard, áp dụng các chính sách và quyền lợi thông thường.
