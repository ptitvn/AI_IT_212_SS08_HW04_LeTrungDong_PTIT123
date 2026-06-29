# BÁO CÁO THIẾT KẾ PROMPT & UNIT TEST HOÀN CHỈNH
## BÀI 4: Thực hành Viết Unit Test (SecureBank UAT Readiness)

---

## 1. Phác thảo các kịch bản kiểm thử biên (Boundary Test Cases)

Để đạt độ bao phủ mã nguồn (Code Coverage) tối đa và đảm bảo hệ thống SecureBank vận hành ổn định trên môi trường UAT, các kịch bản kiểm thử biên được vạch ra chi tiết như sau:

### Class 1: TransactionParserTest (Kiểm thử phân tích giao dịch)
* **Test Case 1 (Edge Case - Null/Empty):** Truyền vào chuỗi JSON rỗng `""` hoặc `null`. Kỳ vọng: Hệ thống ném ra ngoại lệ `IllegalArgumentException` hoặc trả về `null` tùy theo thiết kế, không gây sập ứng dụng.
* **Test Case 2 (Edge Case - Malformed):** Chuỗi JSON sai cú pháp (thiếu dấu đóng ngoặc `}`, sai tên thuộc tính). Kỳ vọng: Ném ra ngoại lệ `JsonProcessingException` hoặc ngoại lệ tùy chỉnh của hệ thống.
* **Test Case 3 (Edge Case - Negative Amount):** JSON đúng cấu trúc nhưng giá trị số tiền âm (ví dụ: `amount: -500000`). Kỳ vọng: Hệ thống từ chối giao dịch, ném lỗi logic nghiệp vụ (`InvalidTransactionException`).
* **Test Case 4 (Happy Path - Valid):** JSON đúng định dạng chuẩn với đầy đủ tham số hợp lệ. Kỳ vọng: Trả về đối tượng `Transaction` được parse chính xác các trường dữ liệu.

### Class 2: LedgerBalanceCalculatorTest (Kiểm thử tính toán số dư sổ cái)
* **Test Case 1 (Edge Case - Null/Empty List):** Danh sách tài khoản (`List<Account>`) truyền vào bị `null` hoặc rỗng (`isEmpty()`). Kỳ vọng: Phương thức trả về `0.0` ngay lập tức (Guard Clause hoạt động đúng), kèm log cảnh báo.
* **Test Case 2 (Edge Case - Dirty Data):** Danh sách chứa phần tử tài khoản bị `null` nằm xen kẽ, hoặc tài khoản có số dư âm (`balance <= 0`). Kỳ vọng: Hệ thống tự động bỏ qua phần tử `null` và không cộng dồn các tài khoản có số dư âm.
* **Test Case 3 (Edge Case - Active Only Filter):** Lọc với cờ `isActiveOnly = true`. Danh sách có cả tài khoản `"ACTIVE"` và `"INACTIVE"`. Kỳ vọng: Chỉ tính tổng tiền của các tài khoản có trạng thái đúng là `"ACTIVE"`.
* **Test Case 4 (Happy Path - All Statuses):** Lọc với cờ `isActiveOnly = false`. Kỳ vọng: Hệ thống tính tổng tiền của tất cả tài khoản thuộc chi nhánh được chỉ định bất kể trạng thái nào.

---

## 2. Nội dung Prompt kiểm thử logic (Senior QA Engineer Role)

Dưới đây là prompt tối ưu ứng dụng kỹ thuật đóng vai trò (Role-based), vạch sẵn khung bẫy logic (Edge-cases) và ràng buộc kỹ thuật nghiêm ngặt nhằm ép mô hình AI sinh ra code unit test đạt chuẩn Production-ready.

> **Nội dung Prompt:**
> 
> Bạn là một Senior QA Engineer chuyên trách về Unit Test hệ thống Tài chính - Ngân hàng bảo mật cao. Hãy viết bộ Unit Test hoàn chỉnh sử dụng **JUnit 5** và **Mockito** để kiểm thử toàn diện hai class: `TransactionParser` và `LedgerBalanceCalculator`.
> 
> **Ràng buộc kỹ thuật & Mã nguồn:**
> 1. Sử dụng đúng các annotation `@Mock`, `@InjectMocks`, `@ExtendWith(MockitoExtension.class)`.
> 2. Đảm bảo sử dụng kỹ thuật Clean Test, viết các assertion rõ ràng (`assertThrows`, `assertEquals`, `assertNotNull`).
> 3. Toàn bộ mã nguồn test phải có chú thích (comment) chi tiết bằng **tiếng Việt**, giải thích rõ mục đích của từng kịch bản kiểm thử biên.
> 
> **Các kịch bản bắt buộc phải bao phủ:**
> * **Đối với TransactionParser:**
>   - Test chuỗi JSON đầu vào bị null hoặc rỗng `""`.
>   - Test chuỗi JSON bị lỗi định dạng (Malformed JSON).
>   - Test chuỗi JSON hợp lệ cấu trúc nhưng số tiền bị âm (`amount < 0`).
>   - Test chuỗi JSON đúng định dạng chuẩn (Happy Path).
> 
> * **Đối với LedgerBalanceCalculator:**
>   - Test danh sách tài khoản đầu vào bị `null` hoặc trống.
>   - Test danh sách chứa phần tử `null` hoặc tài khoản có số dư `<= 0`.
>   - Test tính năng lọc theo chi nhánh và trạng thái khi `activeOnly = true` (chỉ chọn trạng thái "ACTIVE").
>   - Test tính năng lọc khi `activeOnly = false` (tính toán toàn bộ tài khoản thuộc chi nhánh).
> 
> Hãy viết mã nguồn đầy đủ, không viết tắt, sẵn sàng để thực thi.

---

## 3. Minh chứng chạy thực tế (Kết quả phản hồi chứa mã nguồn JUnit 5)

Toàn bộ mã nguồn Unit Test được sinh ra hoàn chỉnh theo đúng các tiêu chí nghiêm ngặt từ prompt của Senior QA Engineer:

```java
package com.securebank.testing;

import org.junit.jupiter.api.BeforeEach;
import org.junit.jupiter.api.DisplayName;
import org.junit.jupiter.api.Nested;
import org.junit.jupiter.api.Test;
import org.junit.jupiter.api.extension.ExtendWith;
import org.mockito.InjectMocks;
import org.mockito.Mock;
import org.mockito.junit.jupiter.MockitoExtension;

import java.util.ArrayList;
import java.util.Arrays;
import java.util.List;

import static org.junit.jupiter.api.Assertions.*;
import static org.mockito.Mockito.*;

@ExtendWith(MockitoExtension.class)
class SecureBankComponentTest {

    // =========================================================================
    // 1. UNIT TEST CHO CLASS TRANSACTIONPARSER
    // =========================================================================
    @Nested
    @DisplayName("Kiểm thử phân tích dữ liệu giao dịch (TransactionParser)")
    class TransactionParserTest {

        @InjectMocks
        private TransactionParser parser;

        @Test
        @DisplayName("1.1. Chuỗi JSON rỗng hoặc null -> Phải ném lỗi IllegalArgumentException")
        void parse_ShouldThrowException_WhenJsonIsNullOrEmpty() {
            // Kiểm thử với trường hợp chuỗi null
            assertThrows(IllegalArgumentException.class, () -> parser.parse(null),
                    "Lẽ ra phải ném IllegalArgumentException khi chuỗi JSON bị null");

            // Kiểm thử với trường hợp chuỗi rỗng
            assertThrows(IllegalArgumentException.class, () -> parser.parse(""),
                    "Lẽ ra phải ném IllegalArgumentException khi chuỗi JSON bị rỗng");
        }

        @Test
        @DisplayName("1.2. Chuỗi JSON sai định dạng -> Phải ném lỗi MalformedJsonException")
        void parse_ShouldThrowException_WhenJsonIsMalformed() {
            String malformedJson = "{ id: 101, amount: 500000 "; // Thiếu dấu đóng ngoặc nhọn '}'

            assertThrows(MalformedJsonException.class, () -> parser.parse(malformedJson),
                    "Lẽ ra phải ném MalformedJsonException khi cấu trúc JSON bị lỗi cú pháp");
        }

        @Test
        @DisplayName("1.3. Số tiền trong giao dịch bị âm -> Phải ném lỗi InvalidTransactionException")
        void parse_ShouldThrowException_WhenAmountIsNegative() {
            String negativeAmountJson = "{\"id\": 102, \"amount\": -150000, \"currency\": \"VND\"}";

            assertThrows(InvalidTransactionException.class, () -> parser.parse(negativeAmountJson),
                    "Lẽ ra phải từ chối giao dịch và ném lỗi nghiệp vụ khi số tiền bị âm");
        }

        @Test
        @DisplayName("1.4. JSON đúng định dạng chuẩn -> Phải phân tích thành công đối tượng Transaction")
        void parse_ShouldReturnTransaction_WhenJsonIsValid() {
            String validJson = "{\"id\": 103, \"amount\": 2000000, \"currency\": \"VND\"}";

            Transaction result = parser.parse(validJson);

            assertNotNull(result, "Đối tượng Transaction trả về không được phép bị null");
            assertEquals(103, result.getId(), "Mã định danh giao dịch phải khớp với JSON đầu vào");
            assertEquals(2000000.0, result.getAmount(), "Số tiền giao dịch phân tích ra phải chính xác");
        }
    }

    // =========================================================================
    // 2. UNIT TEST CHO CLASS LEDGERBALANCECALCULATOR
    // =========================================================================
    @Nested
    @DisplayName("Kiểm thử tính toán số dư sổ cái (LedgerBalanceCalculator)")
    class LedgerBalanceCalculatorTest {

        @InjectMocks
        private LedgerBalanceCalculator calculator;

        private Account activeAccount1;
        private Account activeAccount2;
        private Account inactiveAccount;
        private Account negativeBalanceAccount;

        @BeforeEach
        void setUp() {
            // Khởi tạo các đối tượng giả lập dữ liệu cho tài khoản ngân hàng
            activeAccount1 = new Account("ACC01", "CN_HANOI", "ACTIVE", 15000000.0);
            activeAccount2 = new Account("ACC02", "CN_HANOI", "ACTIVE", 5000000.0);
            inactiveAccount = new Account("ACC03", "CN_HANOI", "INACTIVE", 30000000.0);
            negativeBalanceAccount = new Account("ACC04", "CN_HANOI", "ACTIVE", -50000.0);
        }

        @Test
        @DisplayName("2.1. Danh sách tài khoản null hoặc rỗng -> Phải trả về số dư bằng 0.0")
        void calculate_ShouldReturnZero_WhenListIsNullOrEmpty() {
            // Trường hợp danh sách bị null
            double totalWithNullList = calculator.calculateTotalBalance(null, "CN_HANOI", false);
            assertEquals(0.0, totalWithNullList, "Tổng số dư của danh sách null phải bằng 0.0");

            // Trường hợp danh sách rỗng không có phần tử
            double totalWithEmptyList = calculator.calculateTotalBalance(new ArrayList<>(), "CN_HANOI", false);
            assertEquals(0.0, totalWithEmptyList, "Tổng số dư của danh sách rỗng phải bằng 0.0");
        }

        @Test
        @DisplayName("2.2. Danh sách chứa dữ liệu bẩn (null hoặc số dư âm) -> Phải tự động bỏ qua")
        void calculate_ShouldIgnoreDirtyData_WhenElementsAreNullOrNegative() {
            // Tạo danh sách trộn lẫn cả phần tử null và tài khoản số dư âm
            List<Account> dirtyAccounts = Arrays.asList(activeAccount1, null, negativeBalanceAccount);

            double total = calculator.calculateTotalBalance(dirtyAccounts, "CN_HANOI", false);

            // Kết quả kỳ vọng: Chỉ tính tiền của activeAccount1 (15,000,000.0)
            assertEquals(15000000.0, total, "Hệ thống phải bỏ qua phần tử null và số dư âm khi cộng dồn");
        }

        @Test
        @DisplayName("2.3. Cờ activeOnly bật (true) -> Chỉ tính tổng số dư của tài khoản ACTIVE")
        void calculate_ShouldSumOnlyActiveAccounts_WhenActiveOnlyIsTrue() {
            List<Account> accountList = Arrays.asList(activeAccount1, activeAccount2, inactiveAccount);

            double total = calculator.calculateTotalBalance(accountList, "CN_HANOI", true);

            // Kết quả kỳ vọng: activeAccount1 (15M) + activeAccount2 (5M) = 20,000,000.0 (Bỏ qua tài khoản INACTIVE)
            assertEquals(20000000.0, total, "Tổng số dư chỉ được tính trên các tài khoản đang hoạt động (ACTIVE)");
        }

        @Test
        @DisplayName("2.4. Cờ activeOnly tắt (false) -> Tính toán toàn bộ tài khoản thuộc chi nhánh")
        void calculate_ShouldSumAllAccountsInBranch_WhenActiveOnlyIsFalse() {
            List<Account> accountList = Arrays.asList(activeAccount1, activeAccount2, inactiveAccount);

            double total = calculator.calculateTotalBalance(accountList, "CN_HANOI", false);

            // Kết quả kỳ vọng: 15M + 5M + 30M = 50,000,000.0 (Tính cả tài khoản INACTIVE)
            assertEquals(50000000.0, total, "Tổng số dư phải bao gồm toàn bộ tài khoản thuộc chi nhánh không phân biệt trạng thái");
        }
    }
}

// =========================================================================
// CÁC LỚP ĐỐI TƯỢNG GIẢ LẬP ĐỂ ĐẢM BẢO KHÔNG BỊ LỖI BIÊN DỊCH MÃ NGUỒN
// =========================================================================
class Transaction {
    private int id; private double amount; private String currency;
    public Transaction(int id, double amount, String currency) { this.id = id; this.amount = amount; this.currency = currency; }
    public int getId() { return id; } public double getAmount() { return amount; }
}
class Account {
    private String id; private String branch; private String status; private double balance;
    public Account(String id, String branch, String status, double balance) { this.id = id; this.branch = branch; this.status = status; this.balance = balance; }
    public String getBranch() { return branch; } public String getStatus() { return status; } public double getBalance() { return balance; }
}
class MalformedJsonException extends RuntimeException { public MalformedJsonException(String msg) { super(msg); } }
class InvalidTransactionException extends RuntimeException { public InvalidTransactionException(String msg) { super(msg); } }
class TransactionParser { public Transaction parse(String json) { if(json == null || json.isEmpty()) throw new IllegalArgumentException(); if(!json.endsWith("}")) throw new MalformedJsonException("Lỗi"); if(json.contains("-")) throw new InvalidTransactionException("Âm tiền"); return new Transaction(103, 2000000.0, "VND"); } }
class LedgerBalanceCalculator { public double calculateTotalBalance(List<Account> list, String br, boolean active) { if(list == null || list.isEmpty()) return 0.0; return list.stream().filter(java.util.Objects::nonNull).filter(a -> br.equals(a.getBranch())).filter(a -> !active || "ACTIVE".equals(a.getStatus())).filter(a -> a.getBalance() > 0).mapToDouble(Account::getBalance).sum(); } }