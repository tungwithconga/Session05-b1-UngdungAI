# Bài 1: Phân tích và lựa chọn Prompt tối ưu

## 1. Đáp án lựa chọn

**Chọn phương án B.**

Phương án B là tối ưu nhất vì prompt có đầy đủ thông tin nghiệp vụ và kỹ thuật để AI thiết kế thuật toán tính thuế thu nhập cá nhân lũy tiến một cách chính xác.

---

## 2. Lý do chọn phương án B

Phương án B tốt nhất vì có các ưu điểm sau:

* Xác định rõ vai trò của AI: Java Developer chuyên nghiệp kiêm chuyên gia tài chính.
* Nêu rõ nhiệm vụ: viết class Java tính thuế TNCN lũy tiến.
* Cung cấp đầy đủ dữ liệu tính toán:

    * Giảm trừ bản thân: 11.000.000 VND.
    * Giảm trừ người phụ thuộc: 4.400.000 VND/người.
    * Bảo hiểm bắt buộc: 10,5% tổng thu nhập.
    * Biểu thuế lũy tiến 7 bậc.
* Yêu cầu sử dụng `BigDecimal` để tránh sai số khi tính tiền.
* Bắt AI phân tích từng bước trước khi viết code.
* Có ví dụ dry-run để kiểm tra logic tính toán.

Điểm mạnh nhất của phương án B là áp dụng kỹ thuật **Chain-of-thought**, tức là yêu cầu AI suy luận theo từng bước trước khi sinh mã nguồn. Điều này giúp giảm nguy cơ sai logic ở các ranh giới bậc thuế.

---

## 3. Phân tích theo 5 thành phần của Prompt

| Thành phần       | Thể hiện trong phương án B                                 |
| ---------------- | ---------------------------------------------------------- |
| Vai trò          | Java Developer chuyên nghiệp kiêm chuyên gia tài chính     |
| Nhiệm vụ         | Viết class Java tính thuế TNCN lũy tiến                    |
| Bối cảnh         | Tính thuế từ tổng thu nhập, số người phụ thuộc và bảo hiểm |
| Ràng buộc        | Java 17, dùng `BigDecimal`, có biểu thuế cụ thể            |
| Định dạng đầu ra | Phân tích, liệt kê công thức, dry-run, sau đó viết code    |

Như vậy, phương án B có cấu trúc prompt rõ ràng, đầy đủ và phù hợp nhất với bài toán tính thuế.

---

## 4. Lý do loại trừ phương án A

Phương án A:

> "Hãy viết hàm Java tính thuế thu nhập cá nhân lũy tiến theo biểu thuế Việt Nam hiện hành. Hãy tối ưu nhất."

Phương án A không tối ưu vì quá ngắn và mơ hồ.

Các nhược điểm chính:

* Không nêu rõ mức giảm trừ bản thân.
* Không nêu rõ mức giảm trừ người phụ thuộc.
* Không nêu rõ tỷ lệ bảo hiểm.
* Không cung cấp biểu thuế cụ thể.
* Không yêu cầu dùng `BigDecimal`.
* Không có ví dụ kiểm thử.
* Cụm từ “tối ưu nhất” không rõ nghĩa.

Vì thiếu dữ liệu, AI có thể sinh code sai, tính sai bậc thuế hoặc dùng kiểu dữ liệu `double`, gây sai số khi tính tiền.

---

## 5. Lý do loại trừ phương án C

Phương án C:

> "Hãy đóng vai trò Senior Developer. Hãy viết một class Java tính thuế TNCN lũy tiến sử dụng Java Stream API song song để tính toán cực nhanh các bậc thuế lũy tiến nhằm tối ưu hiệu năng."

Phương án C không phù hợp vì tập trung sai mục tiêu.

Các nhược điểm chính:

* Bài toán tính thuế chỉ có 7 bậc, không cần tối ưu hiệu năng bằng parallel stream.
* Quan trọng nhất là tính đúng nghiệp vụ, không phải tính nhanh.
* Không nêu rõ mức giảm trừ.
* Không nêu rõ tỷ lệ bảo hiểm.
* Không nêu rõ biểu thuế.
* Không yêu cầu dùng `BigDecimal`.
* Dễ tạo ra code phức tạp nhưng không đảm bảo đúng logic.

Do đó, phương án C có nguy cơ làm sai bản chất bài toán.

---

## 6. Ví dụ dry-run

Giả sử:

* Tổng thu nhập: 30.000.000 VND.
* Số người phụ thuộc: 1.
* Không tính bảo hiểm.

Thu nhập tính thuế:

```text
30.000.000 - 11.000.000 - 4.400.000 = 14.600.000 VND
```

Tính thuế theo từng bậc:

| Bậc   | Phần thu nhập tính thuế | Thuế suất | Tiền thuế |
| ----- | ----------------------: | --------: | --------: |
| Bậc 1 |               5.000.000 |        5% |   250.000 |
| Bậc 2 |               5.000.000 |       10% |   500.000 |
| Bậc 3 |               4.600.000 |       15% |   690.000 |

Tổng thuế phải nộp:

```text
250.000 + 500.000 + 690.000 = 1.440.000 VND
```

---

## 7. Mã nguồn Java hoàn chỉnh

```java
import java.math.BigDecimal;
import java.math.RoundingMode;

public class PersonalIncomeTaxCalculator {

    private static final BigDecimal PERSONAL_DEDUCTION = new BigDecimal("11000000");
    private static final BigDecimal DEPENDENT_DEDUCTION = new BigDecimal("4400000");
    private static final BigDecimal INSURANCE_RATE = new BigDecimal("0.105");

    private static final BigDecimal[] LIMITS = {
            new BigDecimal("5000000"),
            new BigDecimal("10000000"),
            new BigDecimal("18000000"),
            new BigDecimal("32000000"),
            new BigDecimal("52000000"),
            new BigDecimal("80000000")
    };

    private static final BigDecimal[] RATES = {
            new BigDecimal("0.05"),
            new BigDecimal("0.10"),
            new BigDecimal("0.15"),
            new BigDecimal("0.20"),
            new BigDecimal("0.25"),
            new BigDecimal("0.30"),
            new BigDecimal("0.35")
    };

    public static BigDecimal calculateTax(
            BigDecimal grossIncome,
            int dependents,
            boolean hasInsurance
    ) {
        if (grossIncome.compareTo(BigDecimal.ZERO) < 0 || dependents < 0) {
            throw new IllegalArgumentException("Dữ liệu đầu vào không hợp lệ");
        }

        BigDecimal insurance = hasInsurance
                ? grossIncome.multiply(INSURANCE_RATE)
                : BigDecimal.ZERO;

        BigDecimal taxableIncome = grossIncome
                .subtract(insurance)
                .subtract(PERSONAL_DEDUCTION)
                .subtract(DEPENDENT_DEDUCTION.multiply(BigDecimal.valueOf(dependents)));

        if (taxableIncome.compareTo(BigDecimal.ZERO) <= 0) {
            return BigDecimal.ZERO;
        }

        BigDecimal tax = BigDecimal.ZERO;
        BigDecimal previousLimit = BigDecimal.ZERO;

        for (int i = 0; i < RATES.length; i++) {
            BigDecimal upperLimit = i < LIMITS.length ? LIMITS[i] : null;

            BigDecimal taxablePart;

            if (upperLimit == null) {
                taxablePart = taxableIncome.subtract(previousLimit);
            } else {
                taxablePart = taxableIncome.min(upperLimit).subtract(previousLimit);
            }

            if (taxablePart.compareTo(BigDecimal.ZERO) > 0) {
                tax = tax.add(taxablePart.multiply(RATES[i]));
            }

            if (upperLimit == null || taxableIncome.compareTo(upperLimit) <= 0) {
                break;
            }

            previousLimit = upperLimit;
        }

        return tax.setScale(0, RoundingMode.HALF_UP);
    }

    public static void main(String[] args) {
        BigDecimal tax = calculateTax(new BigDecimal("30000000"), 1, false);
        System.out.println("Thuế TNCN phải nộp: " + tax + " VND");
    }
}
```

---

## 8. Kết luận

Phương án B là lựa chọn đúng nhất vì prompt rõ ràng, đầy đủ dữ liệu, có ràng buộc kỹ thuật và yêu cầu AI phân tích từng bước trước khi viết code. Điều này giúp hạn chế lỗi làm tròn số, lỗi tính sai bậc thuế và lỗi hiểu sai nghiệp vụ.

Phương án A quá chung chung, còn phương án C tập trung vào tối ưu hiệu năng không cần thiết. Vì vậy, phương án B phù hợp nhất cho bài toán thiết kế thuật toán tính thuế TNCN lũy tiến bằng Java.
