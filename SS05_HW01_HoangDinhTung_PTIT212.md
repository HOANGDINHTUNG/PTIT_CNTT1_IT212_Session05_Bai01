### BÀI 1: Phân tích & Lựa chọn (Kỹ thuật Prompt suy luận theo các bước - Chain-of-thought)

**1. Đáp án lựa chọn:**

- Phương án tối ưu nhất là **Phương án B**.

**2. Phân tích chi tiết tại sao Phương án B là tối ưu nhất (dựa trên CoT và 5 thành phần):**

Phương án B vượt trội vì định nghĩa đầy đủ cấu trúc 5 thành phần (Role - Goal - Context - Constraint - Format) và sử dụng mượt mà kỹ thuật **Chain-of-Thought (CoT)**, đóng vai trò như các lan can bảo vệ AI khỏi những ảo giác lập trình:

- **Role (Vai trò):** _"Java Developer chuyên nghiệp kiêm chuyên gia tài chính"_. Buộc AI trang bị cả tư duy lập trình tối ưu lẫn nghiệp vụ tính toán dòng tiền chặt chẽ.
- **Goal (Mục tiêu):** _"viết một class Java tính thuế thu nhập cá nhân (TNCN) lũy tiến dựa trên thu nhập chịu thuế"_.
- **Context & Constraint (Ngữ cảnh & Ràng buộc):** Bắt buộc _"Sử dụng Java 17, kiểu dữ liệu BigDecimal"_. Đây là chỉ thị đắt giá nhất, chặn đứng lỗ hổng sai số thập phân (Rounding Error) nếu AI tự ý xài float/double. Hơn nữa, nó ấn định rõ biểu thuế giả định ở ngay trong prompt, tránh tình trạng AI "vay mượn" bảng thuế của quốc gia khác từ kho tri thức.
- **Format & Quy trình thực hiện (CoT):** _"Đừng viết code ngay. Hãy phân tích và suy luận từng bước..."_. Đây là cốt lõi của CoT:
  - Bắt AI diễn giải (Phân tích cách xác định thu nhập, liệt kê công thức) -> Tái củng cố logic thuật toán.
  - Phép thử _Dry-run (chạy thử bằng tay với số 30M, 1 phụ thuộc)_ -> Ép AI kiểm chứng lại công thức bằng một ca tính toán nháp cụ thể trước khi triển khai code. Điều này giảm tỷ lệ làm tròn hoặc sai lệch cận trên - cận dưới tại các mốc phân chia ranh giới thuế của thuật toán về mức tối thiểu.

**3. Phân tích lý do loại trừ các phương án còn lại:**

- **Nhược điểm của Phương án A (Zero-shot thô sơ):**
  - Prompt _"Hãy viết hàm Java tính thuế... Hãy tối ưu nhất"_ là cách hỏi Zero-shot cực kỳ rủi ro.
  - Thiếu toàn bộ Role/Constraint: AI có thể sẽ tuỳ tiện dùng kiểu dữ liệu `double`, dẫn đến sai số ở mức vài chục đồng tiền Việt Nam (không chắp nhận được trong dự án ngân hàng, HR).
  - Không có định hướng CoT (Dry-run hay phân tích trước): AI thường sinh thẳng luồng `if-else` lồng nhau. Nếu AI tính sai khoảng chặn ranh giới của các bậc thì thuật toán sẽ âm thầm thâm hụt tiền mà không ai hay biết.

- **Nhược điểm của Phương án C (Sai lệch công cụ - Over-engineering):**
  - Prompt _"sử dụng Java Stream API song song để tính toán cực nhanh..."_ thể hiện sự lạm dụng kỹ thuật mù quáng (Over-engineering).
  - Thuật toán tính thuế cá nhân ở đây xử lý biến đầu vào đơn lẻ (1 chuỗi con số thu nhập của 1 cá nhân) trải qua các rẽ nhánh bậc thang. **Stream API/Parallel** được thiết kế để xử lý lượng lớn dữ liệu trong cấu trúc như Collections (List, Set).
  - Bắt ép dòng tiền đơn lẻ phải Stream sẽ khiến mã nguồn bị phình to (boilerplate), đọc khó, tạo thread thừa thãi và không đem lại bất kỳ cải thiện hiệu năng nào ở quy mô xử lý cấp phát thuế một nhân viên.

**4. Mã nguồn Java hoàn chỉnh tính thuế TNCN (Tạo ra từ Prompt B):**

```java
import java.math.BigDecimal;
import java.math.RoundingMode;
import java.util.List;

public class PersonalIncomeTaxCalculator {
    // Định nghĩa các mức giảm trừ (Bản thân 11M, Phụ thuộc 4.4M)
    private static final BigDecimal SELF_DEDUCTION = new BigDecimal("11000000");
    private static final BigDecimal DEPENDENT_DEDUCTION = new BigDecimal("4400000");
    private static final BigDecimal INSURANCE_RATE = new BigDecimal("0.105"); // 10.5%

    // Lớp nội bộ để mô hình hóa từng bậc thuế lũy tiến
    private static class TaxBracket {
        final BigDecimal upTo; // Khoảng cách thu nhập nằm trong bậc này
        final BigDecimal rate; // Thuế suất

        TaxBracket(BigDecimal upTo, BigDecimal rate) {
            this.upTo = upTo;
            this.rate = rate;
        }
    }

    /*
     * Khởi tạo 7 bậc thuế lũy tiến theo yêu cầu prompt
     * Bậc 1: Đến 5 triệu VND (5%)
     * Bậc 2: Trên 5 triệu đến 10 triệu VND (10%) -> khoảng là 5 triệu
     * Bậc 3: Trên 10 triệu đến 18 triệu VND (15%) -> khoảng là 8 triệu
     * Bậc 4: Trên 18 triệu đến 32 triệu VND (20%) -> khoảng là 14 triệu
     * Bậc 5: Trên 32 triệu đến 52 triệu VND (25%) -> khoảng là 20 triệu
     * Bậc 6: Trên 52 triệu đến 80 triệu VND (30%) -> khoảng là 28 triệu
     * Bậc 7: Trên 80 triệu VND (35%) -> Không giới hạn trên
     */
    private static final List<TaxBracket> BRACKETS = List.of(
        new TaxBracket(new BigDecimal("5000000"), new BigDecimal("0.05")),
        new TaxBracket(new BigDecimal("5000000"), new BigDecimal("0.10")),
        new TaxBracket(new BigDecimal("8000000"), new BigDecimal("0.15")),
        new TaxBracket(new BigDecimal("14000000"), new BigDecimal("0.20")),
        new TaxBracket(new BigDecimal("20000000"), new BigDecimal("0.25")),
        new TaxBracket(new BigDecimal("28000000"), new BigDecimal("0.30")),
        new TaxBracket(null, new BigDecimal("0.35"))
    );

    /**
     * Tính thuế TNCN lũy tiến phần thu nhập chịu thuế sau khi trừ các khoản giảm trừ + bảo hiểm
     */
    public BigDecimal calculateTax(BigDecimal totalIncome, int dependents) {
        if (totalIncome == null || totalIncome.compareTo(BigDecimal.ZERO) <= 0) {
            return BigDecimal.ZERO;
        }
        if (dependents < 0) dependents = 0;

        // 1. Tính các khoản giảm trừ
        BigDecimal insuranceDeduction = totalIncome.multiply(INSURANCE_RATE);
        BigDecimal totalDependentDeduction = DEPENDENT_DEDUCTION.multiply(new BigDecimal(dependents));
        BigDecimal totalDeductions = SELF_DEDUCTION.add(totalDependentDeduction).add(insuranceDeduction);

        // 2. Xác định thu nhập tính thuế
        BigDecimal taxableIncome = totalIncome.subtract(totalDeductions);

        // Nếu giảm trừ nhiều hơn hoặc bằng thu nhập => miễn đóng thuế
        if (taxableIncome.compareTo(BigDecimal.ZERO) <= 0) {
            return BigDecimal.ZERO;
        }

        // 3. Tính thuế lũy tiến bằng cách quét qua từng bậc
        BigDecimal totalTax = BigDecimal.ZERO;
        BigDecimal remainingTaxableIncome = taxableIncome;

        for (TaxBracket bracket : BRACKETS) {
            if (remainingTaxableIncome.compareTo(BigDecimal.ZERO) <= 0) {
                break; // Đã xử lý hết thu nhập tinh thuế
            }

            BigDecimal taxableAmountInBracket;

            // Nếu có ranh giới trên và khoản chưa tính thuế lớn hơn hoặc bằng ranh giới của bậc
            if (bracket.upTo != null && remainingTaxableIncome.compareTo(bracket.upTo) >= 0) {
                taxableAmountInBracket = bracket.upTo;
            } else {
                // Thu nhập còn lại nằm gọn trong bậc này (hoặc bậc 7 vô cực)
                taxableAmountInBracket = remainingTaxableIncome;
            }

            // Nhân với rate của bậc hiện tại
            BigDecimal taxForBracket = taxableAmountInBracket.multiply(bracket.rate);
            totalTax = totalTax.add(taxForBracket);

            // Khấu trừ phần thu nhập vừa được áp thuế để sang bậc tiếp theo (nếu còn)
            remainingTaxableIncome = remainingTaxableIncome.subtract(taxableAmountInBracket);
        }

        // 4. Định dạng tiền tệ làm tròn Half_UP tránh lẻ
        return totalTax.setScale(0, RoundingMode.HALF_UP);
    }

    // ========== Dry-run thủ công (Theo đúng yêu cầu Prompt B) ==========
    // Ví dụ: Thu nhập 30 triệu, 1 phụ thuộc, 0 bảo hiểm (Vì hàm chính luôn tính 10.5% nên ta có hàm overload)
    public BigDecimal calculateTaxNoInsurance(BigDecimal totalIncome, int dependents) {
        BigDecimal totalDependentDeduction = DEPENDENT_DEDUCTION.multiply(new BigDecimal(Math.max(dependents, 0)));
        BigDecimal totalDeductions = SELF_DEDUCTION.add(totalDependentDeduction);
        BigDecimal taxableIncome = totalIncome.subtract(totalDeductions);

        if (taxableIncome.compareTo(BigDecimal.ZERO) <= 0) return BigDecimal.ZERO;

        BigDecimal totalTax = BigDecimal.ZERO;
        BigDecimal remainingTaxableIncome = taxableIncome;

        for (TaxBracket bracket : BRACKETS) {
            if (remainingTaxableIncome.compareTo(BigDecimal.ZERO) <= 0) break;

            BigDecimal taxableAmountInBracket;
            if (bracket.upTo != null && remainingTaxableIncome.compareTo(bracket.upTo) >= 0) {
                taxableAmountInBracket = bracket.upTo;
            } else {
                taxableAmountInBracket = remainingTaxableIncome;
            }

            totalTax = totalTax.add(taxableAmountInBracket.multiply(bracket.rate));
            remainingTaxableIncome = remainingTaxableIncome.subtract(taxableAmountInBracket);
        }
        return totalTax.setScale(0, RoundingMode.HALF_UP);
    }

    public static void main(String[] args) {
        PersonalIncomeTaxCalculator calculator = new PersonalIncomeTaxCalculator();

        // Demo: 30 triệu VND, 1 người phụ thuộc, không bảo hiểm
        // Thu nhập tính thuế = 30,000,000 - 11,000,000 - 4,400,000 = 14,600,000 VND
        // Bậc 1: 5tr * 5% = 250,000 VND
        // Bậc 2: 5tr * 10% = 500,000 VND
        // Bậc 3: 4.6tr * 15% = 690,000 VND
        // TỔNG CỘNG: 1,440,000 VND. (Văn bản xác thực quá trình)

        BigDecimal testTax = calculator.calculateTaxNoInsurance(new BigDecimal("30000000"), 1);
        System.out.println("Kết quả Dry-run thuế TNCN phải nộp: " + testTax + " VND");
    }
}
```
