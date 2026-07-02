# Bài 3: Đọc Hiểu, Dò Lỗi & Tái Cấu Trúc Mã Nguồn

## 1. Giải thích lý do Prompt cũ thất bại

Prompt cũ:

> "Tìm lỗi và sửa code giúp tôi."

### Lý do thất bại

- **Không cung cấp ngữ cảnh (Context):** AI chỉ nhìn thấy mã nguồn mà không biết quy tắc nghiệp vụ của hệ thống.
- **Không có Business Rule:** AI không biết điều kiện đúng là **đơn hàng từ 500.000 VNĐ trở lên (>= 500000)** mới được miễn phí vận chuyển.
- **Mục tiêu chưa rõ ràng:** Chỉ yêu cầu tìm lỗi và sửa code nên AI thường tập trung vào việc tối ưu cú pháp thay vì kiểm tra tính đúng đắn của nghiệp vụ.
- **Thiếu ràng buộc (Constraints):** Không yêu cầu AI đối chiếu mã nguồn với luật nghiệp vụ hoặc thực hiện Refactor theo chuẩn Clean Code.
- **Không quy định định dạng đầu ra (Output Format):** AI có thể trả về giải thích dài dòng hoặc chỉ sửa cú pháp mà không phát hiện lỗi logic.

---

## 2. Prompt nâng cao

```text
Đóng vai Senior Java Developer kiêm Business Analyst có kinh nghiệm phát triển hệ thống E-commerce.

Mục tiêu:
Phân tích đoạn mã Java dưới đây, đối chiếu với Business Rule để tìm lỗi logic nghiệp vụ và Refactor mã nguồn theo chuẩn Clean Code.

Ngữ cảnh:
Đây là hàm tính phí vận chuyển của hệ thống TechShop. Khách hàng đang phản ánh rằng một số đơn hàng đủ điều kiện miễn phí vận chuyển nhưng vẫn bị tính phí.

Business Rule:
- Đơn hàng có tổng tiền từ 500.000 VNĐ trở lên (>= 500000) sẽ được miễn phí vận chuyển.
- Đơn hàng dưới 500.000 VNĐ sẽ thu phí vận chuyển 30.000 VNĐ.

Ràng buộc:
- Đối chiếu mã nguồn với Business Rule để xác định lỗi logic.
- Giải thích ngắn gọn nguyên nhân gây lỗi.
- Sửa đúng toán tử nếu phát hiện sai.
- Refactor theo chuẩn Clean Code.
- Loại bỏ if-else không cần thiết.
- Thay các magic number bằng hằng số có tên rõ nghĩa.
- Không thay đổi nghiệp vụ ngoài yêu cầu.

Định dạng đầu ra:
1. Giải thích lỗi logic.
2. Mã nguồn Java sau khi Refactor.
3. Không giải thích thêm ngoài hai phần trên.

Đây là đoạn code cần kiểm tra:

public int calculateShippingFee(Order order) {
    if (order.getTotalAmount() > 500000) {
        return 0;
    } else {
        return 30000;
    }
}
```

---

## 3. Kết quả AI sau khi Refactor

```java
public class ShippingService {

    private static final int FREESHIP_THRESHOLD = 500_000;
    private static final int STANDARD_SHIPPING_FEE = 30_000;

    /**
     * Tính phí vận chuyển cho đơn hàng.
     *
     * Business Rule:
     * - Đơn hàng có tổng tiền từ 500.000 VNĐ trở lên được miễn phí vận chuyển.
     * - Đơn hàng dưới 500.000 VNĐ sẽ thu phí 30.000 VNĐ.
     *
     * @param order Đơn hàng cần tính phí vận chuyển.
     * @return Phí vận chuyển của đơn hàng.
     */
    public int calculateShippingFee(Order order) {
        return order.getTotalAmount() >= FREESHIP_THRESHOLD
                ? 0
                : STANDARD_SHIPPING_FEE;
    }
}
```

---

## 4. Kết luận

- Prompt mới cung cấp đầy đủ **5 thành phần của Prompt**:
  - **Vai trò (Role):** Senior Java Developer kiêm Business Analyst.
  - **Mục tiêu (Task):** Phân tích lỗi logic và Refactor mã nguồn.
  - **Ngữ cảnh (Context):** Hệ thống TechShop với chức năng tính phí vận chuyển.
  - **Ràng buộc (Constraints):** Đối chiếu Business Rule, sửa toán tử, loại bỏ if-else thừa, thay magic number bằng hằng số.
  - **Định dạng (Output Format):** Trả về phần giải thích lỗi và mã nguồn Java đã Refactor.
- So với prompt cũ, prompt mới giúp AI phát hiện đúng lỗi toán tử `>` thay vì `>=`, đồng thời cải thiện chất lượng mã nguồn theo chuẩn Clean Code.
