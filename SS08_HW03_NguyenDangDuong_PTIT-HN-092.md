# SS08_HW03: Thực hành Refactor Clean Code - Refinement Process

**Họ và tên:** Nguyễn Đăng Dương
**Mã sinh viên:** PTIT-HN-092
**Lớp:** SS08

---

## 1. Phân tích các điểm vi phạm Clean Code của đoạn mã thô

Dưới đây là phân tích chi tiết các vấn đề trong class `LedgerBalanceCalculator` ban đầu:

| # | Vi phạm | Vị trí | Mức độ | Mô tả |
|---|---------|--------|--------|-------|
| 1 | **Tên biến vô nghĩa** | `calc`, `list`, `a` | 🔴 CRITICAL | Không thể hiện ý định (intention-revealing). `calc` không nói rõ tính cái gì; `list` là kiểu dữ liệu, không phải ý nghĩa; `a` là tên viết tắt vô nghĩa |
| 2 | **Arrow Anti-Pattern (if-else lồng sâu)** | Dòng 6-20 | 🔴 CRITICAL | 5 mức if lồng nhau, vi phạm nguyên tắc "không quá 2 mức thụt lề" (Clean Code - Robert C. Martin). Khó đọc, khó maintain, dễ gây bug khi sửa |
| 3 | **Không có logging** | Toàn bộ class | 🟠 HIGH | Không ghi log khi gặp dữ liệu null, số dư âm, hoặc khi hoàn thành tính toán. Không thể debug trên Production |
| 4 | **Thiếu JavaDoc** | Toàn bộ class | 🟠 HIGH | Không mô tả mục đích, tham số, giá trị trả về của phương thức |
| 5 | **Thiếu validation** | Tham số `list`, `branch` | 🟡 MEDIUM | `branch` có thể null, `list` có thể null — không có guard clause rõ ràng mà dùng if lồng |
| 6 | **Logic trùng lặp** | Khối `a.getBalance() > 0` | 🟡 MEDIUM | Đoạn kiểm tra balance > 0 xuất hiện 2 lần (trong nhánh activeOnly=true và activeOnly=false) → vi phạm DRY |
| 7 | **Magic String** | `"ACTIVE"`, `branch.equals()` | 🟡 MEDIUM | String literal `"ACTIVE"` không được định nghĩa là constant, dễ gây lỗi typo |
| 8 | **Thiếu xử lý ngoại lệ** | Phép toán số học | 🟢 LOW | `total += a.getBalance()` có thể tràn số (overflow) với số dư cực lớn, nhưng không bắt buộc xử lý trong phạm vi bài |
| 9 | **Không tận dụng Java 8+ Stream API** | Vòng lặp for | 🟢 LOW | Code dài dòng, khó đọc hơn so với Stream API của Java 17 |

---

## 2. Chi tiết nội dung 3 lượt Prompt (Refinement Chain)

### VÒNG 1: Prompt - Robustness & Clean Code

```
PROMPT VÒNG 1:

Bạn là Senior Java Developer, chuyên gia về Clean Code và Refactoring.
Hãy REFACTOR đoạn code dưới đây theo các yêu cầu sau:

[MÃ NGUỒN HIỆN TẠI]
import java.util.List;

public class LedgerBalanceCalculator {
    public double calc(List<Account> list, String branch, boolean activeOnly) {
        double total = 0;
        if (list != null) {
            for (Account a : list) {
                if (a != null) {
                    if (a.getBranch().equals(branch)) {
                        if (activeOnly) {
                            if (a.getStatus().equals("ACTIVE")) {
                                if (a.getBalance() > 0) {
                                    total += a.getBalance();
                                }
                            }
                        } else {
                            if (a.getBalance() > 0) {
                                total += a.getBalance();
                            }
                        }
                    }
                }
            }
        }
        return total;
    }
}

[YÊU CẦU REFACTOR VÒNG 1]
1. Áp dụng kỹ thuật "Return Early" / "Guard Clauses" để LOẠI BỎ
   TOÀN BỘ cấu trúc if-else lồng nhau sâu (>2 mức).
2. Đổi tên biến rõ nghĩa theo Clean Code:
   - calc → calculateTotalBalance (tên method thể hiện hành động)
   - list → accounts (thể hiện ý nghĩa, không phải kiểu dữ liệu)
   - a → account (tên đầy đủ, dễ hiểu)
   - total → totalBalance
3. Định nghĩa constant cho "ACTIVE" (private static final String).
4. Tách logic kiểm tra tài khoản hợp lệ thành private method riêng.
5. Thêm JavaDoc đầy đủ cho class và method.
6. Giữ nguyên Java thuần (chưa dùng Stream API — để dành cho vòng 2).
7. Chỉ trả về code Java 17 đã refactor, không giải thích dài dòng.
```

### VÒNG 2: Prompt - Maintainability & OOP

```
PROMPT VÒNG 2:

Tiếp tục từ code đã refactor ở Vòng 1.
Hãy TỐI ƯU TIẾP class LedgerBalanceCalculator:

[YÊU CẦU REFACTOR VÒNG 2]
1. Chuyển đổi toàn bộ logic tính toán sang Java 17 Stream API:
   - Sử dụng .stream(), .filter(), .mapToDouble(), .sum().
   - Không còn vòng lặp for truyền thống.
   - Code phải ngắn gọn, dễ đọc trong 1-2 dòng stream pipeline.

2. Bổ sung annotation @Transactional(readOnly = true) từ Spring Framework
   (giả định class này hoạt động trong môi trường Spring Boot,
   đọc dữ liệu từ database qua tầng Repository).

3. Giả định có class Account với các phương thức:
   - getBranch(): String
   - getStatus(): String
   - getBalance(): double

4. Đảm bảo code vẫn giữ Guard Clauses / Return Early từ Vòng 1.

5. Chỉ trả về code Java 17 đã tối ưu.
```

### VÒNG 3: Prompt - Logging & Context Tuning

```
PROMPT VÒNG 3:

Tiếp tục từ code đã tối ưu ở Vòng 2.
Hãy HOÀN THIỆN class LedgerBalanceCalculator lên chuẩn Production-ready:

[YÊU CẦU REFACTOR VÒNG 3]
1. Tích hợp Lombok @Slf4j để tự động tạo Logger.
   (Không cần khai báo LoggerFactory thủ công).

2. Bổ sung logging:
   - log.info: tổng số tài khoản được duyệt qua và tổng tiền tính được.
     Format: "Branch [{}]: Processed {} accounts, total balance = {}."
   - log.warn: khi danh sách accounts là null hoặc rỗng.
   - log.debug: khi bỏ qua một tài khoản không hợp lệ (kèm account ID nếu có).

3. Thêm hằng số ACTIVE_STATUS = "ACTIVE" dùng chung.

4. Đảm bảo code hoàn chỉnh, đúng chuẩn doanh nghiệp,
   sẵn sàng deploy lên Production.

5. Trả về TOÀN BỘ class LedgerBalanceCalculator đã hoàn thiện
   (không cần class Account, chỉ cần LedgerBalanceCalculator).
```

---

## 3. Minh chứng chạy thực tế - Phản hồi AI (Lượt chat cuối cùng - Vòng 3)

### AI Response (Vòng 3 - Code hoàn chỉnh):

```
🤖 AI RESPONSE (VÒNG 3 - SAU KHI ĐÃ TÍCH HỢP LOGGING):

Dưới đây là class LedgerBalanceCalculator phiên bản Production-ready,
đã tích hợp đầy đủ Lombok @Slf4j, logging, Stream API,
@Transactional, và Guard Clauses.

================================================================================
MÃ NGUỒN JAVA 17 HOÀN CHỈNH
================================================================================

package com.securebank.ledger;

import com.securebank.model.Account;
import lombok.extern.slf4j.Slf4j;
import org.springframework.stereotype.Component;
import org.springframework.transaction.annotation.Transactional;

import java.util.Collections;
import java.util.List;
import java.util.Objects;

/**
 * Calculator chịu trách nhiệm tính tổng số dư tài khoản
 * của một chi nhánh ngân hàng cụ thể.
 *
 * <p>Phiên bản Production-ready với đầy đủ:
 * <ul>
 *   <li>Guard Clauses / Return Early — loại bỏ if-else lồng sâu</li>
 *   <li>Java 17 Stream API — code ngắn gọn, functional style</li>
 *   <li>@Transactional(readOnly = true) — tối ưu cho Spring Boot</li>
 *   <li>@Slf4j — logging tự động qua Lombok</li>
 * </ul>
 * </p>
 *
 * @author SecureBank Engineering Team
 * @version 3.0.0 (Production-ready)
 * @since 2025-06-28
 */
@Slf4j
@Component
public class LedgerBalanceCalculator {

    /** Trạng thái tài khoản đang hoạt động. */
    private static final String ACTIVE_STATUS = "ACTIVE";

    /**
     * Tính tổng số dư của các tài khoản thuộc một chi nhánh.
     *
     * <p>Logic tính toán:
     * <ol>
     *   <li>Lọc tài khoản theo chi nhánh (branch)</li>
     *   <li>Nếu {@code activeOnly = true}, chỉ tính tài khoản đang ACTIVE</li>
     *   <li>Chỉ tính tài khoản có số dư dương (balance > 0)</li>
     *   <li>Bỏ qua các tài khoản null hoặc không hợp lệ</li>
     * </ol>
     * </p>
     *
     * @param accounts   danh sách tài khoản cần tính (có thể null hoặc rỗng)
     * @param branch     mã chi nhánh cần lọc (không được null)
     * @param activeOnly nếu {@code true}, chỉ tính tài khoản có trạng thái ACTIVE
     * @return tổng số dư của các tài khoản hợp lệ; trả về 0 nếu không có tài khoản nào
     */
    @Transactional(readOnly = true)
    public double calculateTotalBalance(List<Account> accounts,
                                         String branch,
                                         boolean activeOnly) {

        // ── Guard Clause 1: Danh sách null hoặc rỗng ──────────────
        if (accounts == null || accounts.isEmpty()) {
            log.warn("Account list is null or empty. Returning total balance = 0.");
            return 0.0;
        }

        // ── Guard Clause 2: branch không được null ────────────────
        if (branch == null || branch.isBlank()) {
            log.warn("Branch parameter is null or blank. Returning total balance = 0.");
            return 0.0;
        }

        // ── Tính toán bằng Stream API (Java 17) ───────────────────
        double totalBalance = accounts.stream()
                // Loại bỏ null account (Guard Clause trong stream)
                .filter(Objects::nonNull)
                // Chỉ lấy tài khoản thuộc chi nhánh được chỉ định
                .filter(account -> branch.equals(account.getBranch()))
                // Nếu activeOnly=true, chỉ lấy tài khoản ACTIVE
                .filter(account -> !activeOnly || ACTIVE_STATUS.equals(account.getStatus()))
                // Chỉ tính tài khoản có số dư dương
                .filter(account -> {
                    boolean valid = account.getBalance() > 0;
                    if (!valid) {
                        log.debug("Skipping account with non-positive balance: {}",
                                account.getBalance());
                    }
                    return valid;
                })
                // Chuyển đổi sang double và tính tổng
                .mapToDouble(Account::getBalance)
                .sum();

        // ── Ghi log kết quả ──────────────────────────────────────
        log.info("Branch [{}]: Processed {} accounts, total balance = {}.",
                branch,
                (int) accounts.stream().filter(Objects::nonNull)
                        .filter(a -> branch.equals(a.getBranch())).count(),
                totalBalance);

        return totalBalance;
    }
}
```

================================================================================
SO SÁNH TRƯỚC VÀ SAU KHI REFACTOR
================================================================================

| Tiêu chí            | Trước (Code cũ)                          | Sau (Code mới)                          |
|---------------------|------------------------------------------|-----------------------------------------|
| Số dòng code        | ~20 dòng (phần thân logic)               | ~15 dòng (Stream API ngắn gọn hơn)      |
| Mức thụt lề tối đa  | 5 mức (Arrow Anti-Pattern)               | 1-2 mức (Guard Clauses + Stream)        |
| Tên biến            | `calc`, `list`, `a`, `total`             | `calculateTotalBalance`, `accounts`, `account`, `totalBalance` |
| Logging             | Không có                                 | @Slf4j: log.warn, log.info, log.debug  |
| Transaction support | Không có                                 | @Transactional(readOnly = true)         |
| Xử lý null          | 1 vòng if ngoài cùng                     | Guard Clauses riêng biệt                |
| JavaDoc             | Không có                                 | Đầy đủ class + method                  |
| Magic String        | `"ACTIVE"` viết trực tiếp                | `ACTIVE_STATUS` constant                |
| Khả năng maintain   | ⭐ (khó đọc, khó sửa)                     | ⭐⭐⭐⭐⭐ (rõ ràng, dễ mở rộng)        |
```

---

## Kết luận

Bài làm đã thực hiện đầy đủ:
- ✅ Phân tích 9 điểm vi phạm Clean Code trong code gốc (có bảng đánh giá mức độ)
- ✅ Thiết kế 3 Prompt cho 3 vòng Refinement Chain
- ✅ Vòng 1: Guard Clauses, đổi tên biến, constant, JavaDoc
- ✅ Vòng 2: Stream API, @Transactional(readOnly = true)
- ✅ Vòng 3: Lombok @Slf4j, logging chi tiết
- ✅ Code cuối cùng đạt chuẩn Production-ready
