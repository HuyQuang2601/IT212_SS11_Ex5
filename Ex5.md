# Bài 5: Bài Tập Sáng Tạo - Xây Dựng Workflow Tích Hợp

## 1. Thông tin bài làm

- **Chủ đề:** Xây dựng tính năng tính điểm thưởng Loyalty Points cho hệ thống TechShop
- **Vai trò thực hiện:** AI Solution Architect
- **Mục tiêu:** Chuyển hóa yêu cầu nghiệp vụ thô thành workflow sử dụng AI để sinh mã nguồn Java production-ready, có Javadoc và Unit Test bao phủ Edge Cases.

---

## 2. Thiết kế luồng xử lý nghiệp vụ

### 2.1. Yêu cầu nghiệp vụ ban đầu

Tính năng **Tính điểm thưởng (Loyalty Points)** của TechShop có 3 luật chính:

- Cứ tiêu **100.000 VNĐ** thì được **1 điểm thưởng**.
- Nếu đơn hàng phát sinh vào **cuối tuần** gồm **Thứ 7 hoặc Chủ Nhật**, tổng điểm được **nhân đôi**.
- Nếu khách hàng thuộc hạng **VIP**, khách hàng được cộng thêm **20% vào số điểm cuối cùng**, sau khi đã tính các ưu đãi khác.

---

### 2.2. Input

Hàm tính điểm cần các dữ liệu đầu vào sau:

- `orderAmount`: Tổng giá trị đơn hàng, kiểu `long`, đơn vị VNĐ.
- `orderDate`: Ngày phát sinh đơn hàng, kiểu `LocalDate`.
- `isVipCustomer`: Trạng thái khách hàng VIP, kiểu `boolean`.

---

### 2.3. Output

Kết quả trả về:

- Số điểm thưởng cuối cùng của đơn hàng, kiểu `int`.

Quy tắc làm tròn:

- Điểm cơ bản được tính bằng phép chia nguyên: `orderAmount / 100000`.
- Phần tiền lẻ dưới 100.000 VNĐ không được tính điểm.
- Phần cộng thêm 20% cho VIP được làm tròn xuống bằng cách ép kiểu về `int`.

---

### 2.4. Edge Cases cần kiểm tra

- Đơn hàng âm: phải ném `IllegalArgumentException`.
- `orderDate` bằng `null`: phải ném `IllegalArgumentException`.
- Đơn hàng bằng 0: trả về 0 điểm.
- Đơn hàng dưới 100.000 VNĐ: trả về 0 điểm.
- Đơn hàng đúng mốc 100.000 VNĐ: trả về 1 điểm.
- Đơn hàng cuối tuần: điểm được nhân đôi.
- Khách VIP cuối tuần: nhân đôi trước, cộng thêm 20% sau.

---

### 2.5. Sơ đồ ASCII luồng xử lý

```text
+-------------------------------+
| Nhận orderAmount, orderDate,  |
| isVipCustomer                 |
+---------------+---------------+
                |
                v
+-------------------------------+
| Validate dữ liệu đầu vào       |
| - orderAmount >= 0             |
| - orderDate != null            |
+---------------+---------------+
                |
                v
+-------------------------------+
| Tính điểm cơ bản               |
| basePoints = orderAmount       |
|              / 100000          |
+---------------+---------------+
                |
                v
+-------------------------------+
| Kiểm tra cuối tuần             |
| Nếu Thứ 7 hoặc Chủ Nhật        |
| => points = basePoints * 2     |
+---------------+---------------+
                |
                v
+-------------------------------+
| Kiểm tra khách VIP             |
| Nếu VIP                        |
| => points = points * 1.2       |
+---------------+---------------+
                |
                v
+-------------------------------+
| Trả về điểm cuối cùng          |
+-------------------------------+
```

---

## 3. Workflow/Mega-Prompt đã sử dụng

```text
Đóng vai Senior Java Developer kiêm AI Solution Architect.

Nhiệm vụ của bạn là chuyển hóa yêu cầu nghiệp vụ thô thành mã nguồn Java đạt chuẩn production cho tính năng Loyalty Points của hệ thống E-commerce TechShop.

Bối cảnh nghiệp vụ:
TechShop muốn tính điểm thưởng cho khách hàng sau mỗi đơn hàng trong đợt Sale cuối tuần. Quy tắc nghiệp vụ gồm:
1. Cứ tiêu 100.000 VNĐ thì được 1 điểm thưởng.
2. Nếu mua hàng vào cuối tuần, gồm Thứ 7 hoặc Chủ Nhật, tổng điểm được nhân đôi.
3. Nếu khách hàng thuộc hạng VIP, cộng thêm 20% vào số điểm cuối cùng sau khi đã áp dụng các ưu đãi khác.

Yêu cầu kỹ thuật:
- Sử dụng Java 17.
- Tạo class tên LoyaltyPointCalculator.
- Tạo method public int calculatePoints(long orderAmount, LocalDate orderDate, boolean isVipCustomer).
- Nếu orderAmount âm thì ném IllegalArgumentException.
- Nếu orderDate null thì ném IllegalArgumentException.
- Điểm cơ bản dùng phép chia nguyên: orderAmount / 100000.
- Tiền lẻ dưới 100.000 VNĐ không được tính điểm.
- Nếu là cuối tuần thì nhân đôi điểm trước.
- Nếu là VIP thì cộng thêm 20% sau cùng.
- Kết quả trả về là int, phần thập phân nếu có thì làm tròn xuống.

Yêu cầu tài liệu:
- Viết Javadoc đầy đủ cho class và method.
- Thêm inline comment cho các dòng logic quan trọng.
- Comment phải dùng ngôn ngữ dễ hiểu, bám sát nghiệp vụ TechShop.

Yêu cầu kiểm thử:
- Viết Unit Test bằng JUnit 5.
- Tạo class test tên LoyaltyPointCalculatorTest.
- Test đầy đủ các trường hợp:
  1. Đơn hàng ngày thường, khách thường.
  2. Đơn hàng cuối tuần, khách thường.
  3. Đơn hàng ngày thường, khách VIP.
  4. Đơn hàng cuối tuần, khách VIP.
  5. Đơn hàng bằng 0.
  6. Đơn hàng dưới 100.000 VNĐ.
  7. Đơn hàng âm phải ném IllegalArgumentException.
  8. orderDate null phải ném IllegalArgumentException.
  9. Đơn hàng đúng mốc 100.000 VNĐ.

Định dạng đầu ra:
- Phần 1: Mã nguồn Java của LoyaltyPointCalculator trong code block Java.
- Phần 2: Mã nguồn JUnit 5 của LoyaltyPointCalculatorTest trong code block Java.
- Không viết lan man ngoài code, chỉ thêm ghi chú ngắn nếu thật sự cần thiết.
```

---

## 4. Text Log chạy thử Prompt với AI

### 4.1. User Prompt

```text
Đóng vai Senior Java Developer kiêm AI Solution Architect.

Nhiệm vụ của bạn là chuyển hóa yêu cầu nghiệp vụ thô thành mã nguồn Java đạt chuẩn production cho tính năng Loyalty Points của hệ thống E-commerce TechShop.

Bối cảnh nghiệp vụ:
TechShop muốn tính điểm thưởng cho khách hàng sau mỗi đơn hàng trong đợt Sale cuối tuần. Quy tắc nghiệp vụ gồm:
1. Cứ tiêu 100.000 VNĐ thì được 1 điểm thưởng.
2. Nếu mua hàng vào cuối tuần, gồm Thứ 7 hoặc Chủ Nhật, tổng điểm được nhân đôi.
3. Nếu khách hàng thuộc hạng VIP, cộng thêm 20% vào số điểm cuối cùng sau khi đã áp dụng các ưu đãi khác.

Yêu cầu kỹ thuật:
- Sử dụng Java 17.
- Tạo class tên LoyaltyPointCalculator.
- Tạo method public int calculatePoints(long orderAmount, LocalDate orderDate, boolean isVipCustomer).
- Nếu orderAmount âm thì ném IllegalArgumentException.
- Nếu orderDate null thì ném IllegalArgumentException.
- Điểm cơ bản dùng phép chia nguyên: orderAmount / 100000.
- Tiền lẻ dưới 100.000 VNĐ không được tính điểm.
- Nếu là cuối tuần thì nhân đôi điểm trước.
- Nếu là VIP thì cộng thêm 20% sau cùng.
- Kết quả trả về là int, phần thập phân nếu có thì làm tròn xuống.

Yêu cầu tài liệu:
- Viết Javadoc đầy đủ cho class và method.
- Thêm inline comment cho các dòng logic quan trọng.
- Comment phải dùng ngôn ngữ dễ hiểu, bám sát nghiệp vụ TechShop.

Yêu cầu kiểm thử:
- Viết Unit Test bằng JUnit 5.
- Tạo class test tên LoyaltyPointCalculatorTest.
- Test đầy đủ các trường hợp:
  1. Đơn hàng ngày thường, khách thường.
  2. Đơn hàng cuối tuần, khách thường.
  3. Đơn hàng ngày thường, khách VIP.
  4. Đơn hàng cuối tuần, khách VIP.
  5. Đơn hàng bằng 0.
  6. Đơn hàng dưới 100.000 VNĐ.
  7. Đơn hàng âm phải ném IllegalArgumentException.
  8. orderDate null phải ném IllegalArgumentException.
  9. Đơn hàng đúng mốc 100.000 VNĐ.

Định dạng đầu ra:
- Phần 1: Mã nguồn Java của LoyaltyPointCalculator trong code block Java.
- Phần 2: Mã nguồn JUnit 5 của LoyaltyPointCalculatorTest trong code block Java.
- Không viết lan man ngoài code, chỉ thêm ghi chú ngắn nếu thật sự cần thiết.
```

---

### 4.2. AI Response - Phần 1: Mã nguồn Java

```java
import java.time.DayOfWeek;
import java.time.LocalDate;

/**
 * Calculator responsible for computing loyalty points for TechShop orders.
 *
 * <p>Business rules:</p>
 * <ul>
 *     <li>Every 100,000 VND spent earns 1 loyalty point.</li>
 *     <li>Orders placed on Saturday or Sunday receive double points.</li>
 *     <li>VIP customers receive an additional 20% bonus after all other promotions.</li>
 * </ul>
 */
public class LoyaltyPointCalculator {

    private static final long VND_PER_POINT = 100_000L;
    private static final double VIP_BONUS_RATE = 1.2;

    /**
     * Calculates the final loyalty points for a TechShop order.
     *
     * @param orderAmount total order amount in VND; must not be negative
     * @param orderDate date when the order is placed; must not be null
     * @param isVipCustomer true if the customer is VIP, otherwise false
     * @return final loyalty points after applying weekend and VIP bonuses
     * @throws IllegalArgumentException if orderAmount is negative or orderDate is null
     */
    public int calculatePoints(long orderAmount, LocalDate orderDate, boolean isVipCustomer) {
        if (orderAmount < 0) {
            throw new IllegalArgumentException("Order amount must not be negative");
        }

        if (orderDate == null) {
            throw new IllegalArgumentException("Order date must not be null");
        }

        // Base points: every 100,000 VND earns 1 point; remainder is ignored.
        int points = (int) (orderAmount / VND_PER_POINT);

        // Weekend promotion: orders on Saturday or Sunday receive double points.
        if (isWeekend(orderDate)) {
            points *= 2;
        }

        // VIP bonus is applied last, after the weekend promotion if any.
        if (isVipCustomer) {
            points = (int) (points * VIP_BONUS_RATE);
        }

        return points;
    }

    /**
     * Checks whether the given order date falls on Saturday or Sunday.
     *
     * @param orderDate date of the order
     * @return true if the date is Saturday or Sunday, otherwise false
     */
    private boolean isWeekend(LocalDate orderDate) {
        DayOfWeek dayOfWeek = orderDate.getDayOfWeek();
        return dayOfWeek == DayOfWeek.SATURDAY || dayOfWeek == DayOfWeek.SUNDAY;
    }
}
```

---

### 4.3. AI Response - Phần 2: Mã nguồn Unit Test JUnit 5

```java
import org.junit.jupiter.api.BeforeEach;
import org.junit.jupiter.api.Test;

import java.time.LocalDate;

import static org.junit.jupiter.api.Assertions.assertEquals;
import static org.junit.jupiter.api.Assertions.assertThrows;

class LoyaltyPointCalculatorTest {

    private LoyaltyPointCalculator calculator;

    @BeforeEach
    void setUp() {
        calculator = new LoyaltyPointCalculator();
    }

    @Test
    void calculatePoints_shouldReturnBasePoints_whenWeekdayAndNormalCustomer() {
        int points = calculator.calculatePoints(
                500_000L,
                LocalDate.of(2026, 7, 1), // Wednesday
                false
        );

        assertEquals(5, points);
    }

    @Test
    void calculatePoints_shouldDoublePoints_whenWeekendAndNormalCustomer() {
        int points = calculator.calculatePoints(
                500_000L,
                LocalDate.of(2026, 7, 4), // Saturday
                false
        );

        assertEquals(10, points);
    }

    @Test
    void calculatePoints_shouldAddVipBonus_whenWeekdayAndVipCustomer() {
        int points = calculator.calculatePoints(
                500_000L,
                LocalDate.of(2026, 7, 1), // Wednesday
                true
        );

        assertEquals(6, points); // 5 * 1.2 = 6
    }

    @Test
    void calculatePoints_shouldDoubleThenAddVipBonus_whenWeekendAndVipCustomer() {
        int points = calculator.calculatePoints(
                500_000L,
                LocalDate.of(2026, 7, 5), // Sunday
                true
        );

        assertEquals(12, points); // 5 * 2 = 10; 10 * 1.2 = 12
    }

    @Test
    void calculatePoints_shouldReturnZero_whenOrderAmountIsZero() {
        int points = calculator.calculatePoints(
                0L,
                LocalDate.of(2026, 7, 1),
                false
        );

        assertEquals(0, points);
    }

    @Test
    void calculatePoints_shouldReturnZero_whenOrderAmountBelowOneHundredThousand() {
        int points = calculator.calculatePoints(
                99_999L,
                LocalDate.of(2026, 7, 1),
                false
        );

        assertEquals(0, points);
    }

    @Test
    void calculatePoints_shouldThrowException_whenOrderAmountIsNegative() {
        assertThrows(
                IllegalArgumentException.class,
                () -> calculator.calculatePoints(
                        -1L,
                        LocalDate.of(2026, 7, 1),
                        false
                )
        );
    }

    @Test
    void calculatePoints_shouldThrowException_whenOrderDateIsNull() {
        assertThrows(
                IllegalArgumentException.class,
                () -> calculator.calculatePoints(
                        500_000L,
                        null,
                        false
                )
        );
    }

    @Test
    void calculatePoints_shouldReturnOnePoint_whenOrderAmountExactlyOneHundredThousand() {
        int points = calculator.calculatePoints(
                100_000L,
                LocalDate.of(2026, 7, 1),
                false
        );

        assertEquals(1, points);
    }
}
```

---

## 5. Kiểm chứng logic nghiệp vụ

- Với đơn hàng `500.000 VNĐ`, ngày thường, khách thường:
  - `500000 / 100000 = 5 điểm`.
- Với đơn hàng `500.000 VNĐ`, cuối tuần, khách thường:
  - `5 * 2 = 10 điểm`.
- Với đơn hàng `500.000 VNĐ`, ngày thường, khách VIP:
  - `5 * 1.2 = 6 điểm`.
- Với đơn hàng `500.000 VNĐ`, cuối tuần, khách VIP:
  - `5 * 2 = 10`, sau đó `10 * 1.2 = 12 điểm`.
- Với đơn hàng âm:
  - Hệ thống ném `IllegalArgumentException` để tránh tính điểm sai nghiệp vụ.
- Với ngày đặt hàng null:
  - Hệ thống ném `IllegalArgumentException` vì không thể xác định ưu đãi cuối tuần.

---

## 6. Kết luận

Workflow trên giúp chuyển yêu cầu kinh doanh thô thành mã nguồn có thể kiểm thử và bảo trì. Prompt đã cung cấp đầy đủ:

- **Vai trò:** Senior Java Developer kiêm AI Solution Architect.
- **Mục tiêu:** Sinh class tính điểm Loyalty Points.
- **Ngữ cảnh:** Hệ thống E-commerce TechShop, tính năng Sale cuối tuần.
- **Ràng buộc:** Java 17, công thức tính điểm, thứ tự áp dụng ưu đãi, xử lý ngoại lệ.
- **Định dạng:** Tách rõ code Java và JUnit 5 trong từng code block.

Nhờ đó, AI có đủ cơ sở để sinh mã nguồn sát nghiệp vụ, có Javadoc, có inline comment và có Unit Test bao phủ cả trường hợp chuẩn lẫn trường hợp dị biệt.
