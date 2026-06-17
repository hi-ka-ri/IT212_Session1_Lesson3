# BÀI 3: Đọc hiểu & Dò lỗi qua Prompt (AI Verification)

## Prompt mới do thiết kế

```text
Hãy kiểm tra đoạn code Java dưới đây dưới góc độ nghiệp vụ tính thuế VAT. Đặc biệt phân tích trường hợp giá trị amount bằng 0 hoặc là số âm, vì đây là dữ liệu không hợp lệ đối với một hóa đơn bán hàng. Hãy chỉ ra lỗi logic nếu có và sửa lại code Java để ngăn việc tính VAT cho các giá trị đầu vào không hợp lệ.

public class TaxCalculator {

    public static double calculateVAT(double amount) {

        return amount * 0.1;

    }

}
```

## Đoạn code Java đã được AI sửa đổi

```java
public class TaxCalculator {

    public static double calculateVAT(double amount) {

        if (amount <= 0) {
            throw new IllegalArgumentException(
                "Amount must be greater than 0"
            );
        }

        return amount * 0.1;
    }

}
```
