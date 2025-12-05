# Tài liệu: Quy ước Lập trình (Coding Convention) MMenu API (Node.js/Express)

Tài liệu này tổng hợp các quy ước và tiêu chuẩn chung dành cho team Backend MMenu API (Node.js/Express), được đúc kết từ vai trò của một Senior Developer và Technical Mentor.

**Triết lý cốt lõi:** "Code không chỉ chạy đúng mà còn phải sạch, hiệu quả, dễ bảo trì và dễ mở rộng."

---

## 1. Triết lý chung & Chất lượng Code

* **Rõ ràng & Ngắn gọn:** Ưu tiên code rõ ràng, dễ hiểu. Nếu có thể viết ngắn gọn hơn mà vẫn giữ được sự rõ ràng thì hãy thực hiện.
* **Không tái phát minh bánh xe (DRY):** Luôn kiểm tra các hàm `common`, `utils` hoặc thư viện đã có trước khi viết logic mới.
* **Tránh "Noise":** Chỉ commit những thay đổi thực sự cần thiết. Tránh các thay đổi về format, xuống dòng không liên quan đến mục tiêu chính của PR.
* **Ưu tiên Collection Methods:** Sử dụng các hàm bậc cao của array (như `.map`, `.filter`, `.forEach`, `.reduce`) thay vì viết các vòng `for` đơn giản (1-2 dòng) để code ngắn gọn và dễ đọc hơn.
* **Sử dụng Lodash:** Khi xử lý data, ưu tiên sử dụng lodash (`_`) cho các thao tác phổ biến để tránh lỗi null/undefined.

## 2. Kiến trúc & Cấu trúc Code (Express MVC)

* **Tuân thủ MVC Pattern:**
    * **Routes:** Định nghĩa endpoints và mapping tới controllers
    * **Controllers:** Xử lý HTTP request/response, validate input
    * **Services:** Chứa business logic
    * **Models:** Định nghĩa database schema (Mongoose/Sequelize)
    * **Middlewares:** Xử lý authentication, validation, logging
    * **Utils:** Các hàm tiện ích dùng chung
* **Cấu trúc thư mục:**
    ```
    src/
    ├── config/          # Configuration files
    ├── controllers/     # Request handlers (v1)
    ├── controllers_v2/  # Request handlers (v2)
    ├── models/          # Database models
    ├── routes/          # Route definitions
    ├── services/        # Business logic
    ├── middlewares/     # Express middlewares
    ├── utils/           # Utility functions
    ├── validations/     # Request validation schemas
    └── app.js           # Express app setup
    ```
* **Giới hạn độ dài:**
    * **File:** Một file không nên vượt quá 500 dòng
    * **Hàm/Function:** Một hàm không nên dài quá 50 dòng
    * Nếu vượt quá giới hạn, đó là dấu hiệu cho thấy file/hàm đang làm quá nhiều việc và cần được chia nhỏ (refactor)
* **Sử dụng Early Return:** Ưu tiên sử dụng "early return" (guard clauses) để giảm độ sâu của các khối `if-else` và làm logic code sáng sủa hơn

## 3. JavaScript Best Practices

* **Modern JavaScript:** Sử dụng ES6+ features:
    * Arrow functions
    * Destructuring
    * Template literals
    * Spread operator
    * Optional chaining (`?.`)
    * Nullish coalescing (`??`)
* **Const vs Let:** Ưu tiên `const`, chỉ dùng `let` khi cần reassign
* **Tránh var:** Không sử dụng `var`
* **Async/Await:** Luôn sử dụng async/await thay vì callback hoặc Promise chains

## 4. Function Naming & Parameter Conventions

### 4.1. Private Function Naming

* **Private/Internal Functions PHẢI có prefix underscore (`_`):**
  ```javascript
  // ✅ Good: Private function với underscore prefix
  const _normalizeHourMinute = (hourPart, minutePart) => {
    return `${hourPart.padStart(2, "0")}:${minutePart.padStart(2, "0")}`;
  };

  const _formatNumberToHourMinute = ({ value, emptyDisplay }) => {
    // ...implementation
  };

  // ❌ Bad: Private function không có underscore prefix
  const normalizeHourMinute = (hourPart, minutePart) => {
    // ...
  };
  ```

* **Quy tắc:**
  - Nếu function KHÔNG được export ra ngoài (private/helper) → PHẢI thêm `_` prefix
  - Nếu function được export (module.exports/export) → KHÔNG thêm `_` prefix
  - Điều này giúp dễ dàng phân biệt public/private APIs

### 4.2. Object Parameters Pattern

* **Function với nhiều parameters (≥2) NÊN sử dụng object destructuring:**
  ```javascript
  // ✅ Good: Explicit object parameters
  const _formatNumberToHourMinute = ({ value, emptyDisplay }) => {
    if (value === 0) return emptyDisplay;
    const parsed = dayjs(value);
    return parsed.isValid() ? parsed.format("HH:mm") : emptyDisplay;
  };

  // Caller rõ ràng và dễ hiểu
  _formatNumberToHourMinute({ value: timestamp, emptyDisplay: "-" });

  // ❌ Bad: Positional parameters không rõ ràng
  const formatNumberToHourMinute = (value, emptyDisplay) => {
    // ...
  };

  // Caller khó đọc và dễ nhầm lẫn thứ tự
  formatNumberToHourMinute(timestamp, "-");
  ```

* **Lý do:**
  - Caller explicitly hiểu rõ ý nghĩa của từng parameter
  - Dễ dàng thêm/xóa parameters mà không ảnh hưởng đến thứ tự
  - Self-documenting code

* **Exceptions:** Function với 1 parameter hoặc parameters rõ ràng (e.g., `Array.map(callback)`) có thể giữ positional parameters

### 4.3. Error Handling với Try-Catch

* **Exported functions NÊN có try-catch với fallback value:**
  ```javascript
  // ✅ Good: Function có try-catch fallback về emptyDisplay
  const formatTimeToHourMinute = (value, emptyDisplay = "") => {
    try {
      if (value === null || value === undefined) {
        return emptyDisplay;
      }

      if (typeof value === "number") {
        return _formatNumberToHourMinute({ value, emptyDisplay });
      }

      if (typeof value === "string") {
        return _formatStringToHourMinute({ value, emptyDisplay });
      }

      const parsedValue = dayjs(value);
      return parsedValue.isValid()
        ? parsedValue.format("HH:mm")
        : emptyDisplay;
    } catch (error) {
      logger.error("Error formatting time to HH:mm:", error);
      return emptyDisplay;
    }
  };

  // ❌ Bad: Caller phải tự xử lý fallback
  const time = formatTimeToHourMinute(value, "") || null;  // KHÔNG CẦN THIẾT!
  ```

* **Quy tắc:**
  - Function PHẢI handle errors internally và return safe fallback value
  - Caller KHÔNG NÊN sử dụng `|| null` hoặc `|| undefined` sau khi gọi function
  - Fallback value nên được truyền vào như một parameter (e.g., `emptyDisplay`)

* **Benefits:**
  - Giảm code duplication ở callers
  - Consistent error handling
  - Safer runtime execution
  - Cleaner caller code

### 4.4. Public Function Documentation (JSDoc)

* **Tất cả exported functions PHẢI có JSDoc comments:**
  ```javascript
  /**
   * Formats various time value types into HH:mm format.
   *
   * @param {*} value - The time value to format (can be Date, string, number, null, or undefined)
   * @param {string} [emptyDisplay=""] - The fallback string to return if value is invalid or cannot be formatted
   * @returns {string} Formatted time string in HH:mm format, or emptyDisplay if formatting fails
   *
   * @example
   * // Format timestamp
   * formatTimeToHourMinute(1609459200000, "-") // "10:00"
   *
   * @example
   * // Handle null/invalid values
   * formatTimeToHourMinute(null, "-") // "-"
   */
  const formatTimeToHourMinute = (value, emptyDisplay = "") => {
    try {
      if (value === null || value === undefined) {
        return emptyDisplay;
      }

      if (typeof value === "number") {
        return _formatNumberToHourMinute({ value, emptyDisplay });
      }

      if (typeof value === "string") {
        return _formatStringToHourMinute({ value, emptyDisplay });
      }

      const parsedValue = dayjs(value);
      return parsedValue.isValid()
        ? parsedValue.format("HH:mm")
        : emptyDisplay;
    } catch (error) {
      logger.error("Error formatting time to HH:mm:", error);
      return emptyDisplay;
    }
  };

  module.exports = { formatTimeToHourMinute };
  ```

* **JSDoc PHẢI bao gồm:**
  - **Description**: Mô tả ngắn gọn function làm gì (WHY, không phải WHAT)
  - **@param**: Mô tả chi tiết từng parameter, bao gồm type và ý nghĩa
  - **@returns**: Mô tả giá trị trả về và các trường hợp đặc biệt
  - **@example**: Ít nhất 1-2 ví dụ sử dụng thực tế
  - **@throws** (nếu có): Mô tả các exceptions có thể xảy ra

* **Private functions CÓ THỂ có JSDoc nhưng không bắt buộc:**
  - Nếu logic phức tạp → NÊN có JSDoc
  - Nếu đơn giản và tên hàm đã self-explanatory → KHÔNG cần

* **Ví dụ BAD - Không đủ thông tin:**
  ```javascript
  // ❌ Bad: Comment quá chung chung, không có ví dụ
  /**
   * Format time
   */
  const formatTimeToHourMinute = (value) => {
    // ...
  };
  ```

* **Ví dụ GOOD - Đầy đủ thông tin:**
  ```javascript
  // ✅ Good: Mô tả rõ ràng, có examples, edge cases
  /**
   * Calculates the total working hours by subtracting break time from total time.
   *
   * @param {Object} params - The parameters object
   * @param {number} params.totalMinutes - Total minutes including breaks
   * @param {number} params.breakMinutes - Break time in minutes
   * @returns {number} Net working hours rounded to 2 decimal places
   *
   * @example
   * // 8 hours with 1 hour break = 7 hours working time
   * calculateWorkingHours({ totalMinutes: 480, breakMinutes: 60 }) // 7.00
   *
   * @example
   * // Handle zero break time
   * calculateWorkingHours({ totalMinutes: 480, breakMinutes: 0 }) // 8.00
   */
  const calculateWorkingHours = ({ totalMinutes, breakMinutes }) => {
    return Math.round((totalMinutes - breakMinutes) / 60 * 100) / 100;
  };
  ```

### 4.5. Unit Testing Requirements

* **Tất cả utility functions và service methods PHẢI có unit tests:**
  - Test file đặt cùng thư mục với source file
  - Tên file: `[filename].test.js` hoặc `[filename].spec.js`
  - Coverage: **Minimum 90%** cho utility functions

* **Test PHẢI cover các boundary cases sau:**

  **1. Null/Undefined**
  ```javascript
  describe('formatTimeToHourMinute', () => {
    it('should return emptyDisplay for null value', () => {
      expect(formatTimeToHourMinute(null, '-')).toBe('-');
    });

    it('should return emptyDisplay for undefined value', () => {
      expect(formatTimeToHourMinute(undefined, '-')).toBe('-');
    });
  });
  ```

  **2. Empty Values**
  ```javascript
  it('should return emptyDisplay for empty string', () => {
    expect(formatTimeToHourMinute('', '-')).toBe('-');
  });

  it('should return emptyDisplay for whitespace-only string', () => {
    expect(formatTimeToHourMinute('   ', '-')).toBe('-');
  });
  ```

  **3. Extreme Numbers**
  ```javascript
  it('should handle zero', () => {
    expect(formatTimeToHourMinute(0, '-')).toBe('-');
  });

  it('should handle negative numbers', () => {
    expect(formatTimeToHourMinute(-1000)).toBeDefined();
  });

  it('should handle very large numbers', () => {
    expect(formatTimeToHourMinute(Number.MAX_SAFE_INTEGER)).toBeDefined();
  });
  ```

  **4. Invalid Input**
  ```javascript
  it('should not throw on invalid input', () => {
    expect(() => formatTimeToHourMinute('invalid')).not.toThrow();
  });

  it('should handle unexpected types gracefully', () => {
    expect(() => formatTimeToHourMinute({})).not.toThrow();
  });
  ```

  **5. Exception Handling**
  ```javascript
  it('should handle and log errors gracefully', () => {
    const loggerSpy = jest.spyOn(logger, 'error').mockImplementation(() => {});

    const result = formatTimeToHourMinute(problematicValue, 'fallback');

    expect(result).toBe('fallback');
    expect(loggerSpy).toHaveBeenCalled();
    loggerSpy.mockRestore();
  });
  ```

* **Test Structure Best Practices:**
  - Sử dụng `describe` để group related tests
  - Sử dụng `it` với descriptive names
  - Mỗi test chỉ test một behavior
  - Sử dụng `beforeEach` / `afterEach` để setup/cleanup
  - Mock external dependencies (API calls, database, etc.)

* **Coverage Requirements:**
  - **Utils functions**: 100% coverage (lines, branches, functions)
  - **Business logic**: Minimum 90% coverage
  - **Controllers**: Minimum 80% coverage
  - **Generated code**: Không yêu cầu coverage

* **Running Tests:**
  ```bash
  npm test              # Run all tests
  npm run test:watch    # Run tests in watch mode
  npm run test:coverage # Generate coverage report
  npm run test:unit     # Run only unit tests
  ```

## 5. Xử lý Lỗi & Logging

* **Try-Catch:**
    * Luôn wrap async operations trong try-catch
    * Xử lý lỗi ở service layer hoặc controller layer
    * Log lỗi chi tiết trước khi throw hoặc response
* **Error Logging to Slack:**
    * Mọi lỗi quan trọng phải được log ra Slack
    * Kiểm tra xem lỗi đã được xử lý ở caller chưa để tránh log duplicate
    * Sử dụng `slack.sendErrorMessage()` hoặc tương tự
* **HTTP Status Codes:** Sử dụng đúng HTTP status codes:
    * `200 OK`: Success
    * `201 Created`: Resource created
    * `400 Bad Request`: Invalid input
    * `401 Unauthorized`: Authentication failed
    * `403 Forbidden`: No permission
    * `404 Not Found`: Resource not found
    * `500 Internal Server Error`: Server error
* **ApiError Class:** Sử dụng `ApiError` class để throw errors với status code và message rõ ràng

## 6. Lập trình An toàn & Phòng thủ (Defensive Programming)

* **Xử lý Null/Undefined:**
    * Luôn kiểm tra null/undefined cẩn thận
    * Sử dụng lodash cho safe access: `_.get()`, `_.has()`, `_.isEmpty()`
    * Sử dụng optional chaining: `object?.property`
    * Sử dụng nullish coalescing: `value ?? defaultValue`
* **Validation:**
    * Validate tất cả input từ client bằng Joi schemas
    * Validate dữ liệu từ database trước khi sử dụng
    * Sanitize input để tránh injection (sử dụng `express-mongo-sanitize`, `xss-clean`)
* **Array Operations:**
    * Luôn kiểm tra `array.length` trước khi access
    * Sử dụng `.find()` thay vì `[0]`
    * Kiểm tra kết quả `-1` khi sử dụng `.indexOf()` hoặc `.findIndex()`

## 7. Database & Query Optimization

* **Mongoose Best Practices:**
    * Luôn định nghĩa indexes cho fields thường xuyên query
    * Sử dụng `.lean()` khi không cần Mongoose document methods
    * Sử dụng `.select()` để chỉ lấy fields cần thiết
* **N+1 Query Problem:**
    * Luôn kiểm tra và tránh N+1 queries
    * Sử dụng `.populate()` hoặc aggregation khi cần load related data
* **Pagination:** Luôn implement pagination cho list endpoints
* **Transactions:** Sử dụng transaction cho các operations cần atomic
* **Soft Delete:** Ưu tiên soft delete (`deleted: true`) thay vì hard delete khi có thể

## 8. Async/Await & Promise

* **Async/Await:** Luôn sử dụng async/await thay vì callback hoặc Promise chains
* **CẤM `Promise.all()`:**
    * Tuyệt đối không sử dụng `Promise.all()` trong production code
    * Lý do: Một promise fail sẽ làm tất cả fail, khó debug và control flow
    * Thay vào đó: Xử lý tuần tự hoặc sử dụng pattern khác phù hợp với business logic
* **CẤM Vòng lặp vô hạn (Infinite Loop):**
    * **Tuyệt đối không được** code có khả năng gây ra vòng lặp vô hạn
    * Luôn đảm bảo điều kiện dừng rõ ràng trong các vòng lặp `while`, `for`, `do-while`
    * Sử dụng biến đếm hoặc điều kiện break để tránh infinite loop
    * Với recursive functions: Luôn có base case rõ ràng và kiểm tra depth limit
    * **Ví dụ tốt:** Giới hạn số lần retry, timeout cho các vòng lặp chờ
* **Error Handling:** Luôn có try-catch cho tất cả async operations

```javascript
// Bad: Promise.all()
const results = await Promise.all([
  fetchUser(),
  fetchOrders(),
  fetchProducts()
]);

// Good: Sequential
const user = await fetchUser();
const orders = await fetchOrders();
const products = await fetchProducts();

// Bad: Infinite loop risk - no exit condition
while (true) {
  const data = await fetchData();
  if (data) process(data);
  // Nguy hiểm: có thể chạy mãi nếu data luôn có giá trị
}

// Bad: Infinite loop risk - condition never false
let count = 0;
while (count >= 0) {
  doSomething();
  count++; // count sẽ luôn >= 0, loop vô hạn!
}

// Good: Có giới hạn và điều kiện dừng rõ ràng
const MAX_RETRIES = 3;
let retryCount = 0;
while (retryCount < MAX_RETRIES) {
  try {
    const data = await fetchData();
    if (data) {
      process(data);
      break; // Thoát loop khi thành công
    }
  } catch (error) {
    retryCount++;
    if (retryCount >= MAX_RETRIES) {
      throw new Error('Max retries exceeded');
    }
  }
}

// Good: Recursive với base case và depth limit
const MAX_DEPTH = 10;
function traverse(node, depth = 0) {
  if (!node || depth >= MAX_DEPTH) return; // Base case + depth limit

  process(node);
  traverse(node.left, depth + 1);
  traverse(node.right, depth + 1);
}
```

## 9. Comments Best Practices

* **QUY TẮC VÀNG:** Comments phải giải thích **WHY** (tại sao), không phải **WHAT** (cái gì)
* **❌ BAD Comments - Chỉ mô tả code làm gì:**
  ```javascript
  // Get user data
  const user = await User.findById(userId);

  // Check if user exists
  if (!user) throw new Error('User not found');

  // Update user status
  user.status = 'active';
  ```

* **✅ GOOD Comments - Giải thích business logic và WHY:**
  ```javascript
  // Bypass cache to ensure latest payroll calculation status
  const user = await User.findById(userId).lean().exec();

  // Cannot process payroll if user account is suspended or deleted
  if (!user || user.status === 'deleted') {
    throw new Error('User not found');
  }

  // Auto-activate account after successful payment verification
  user.status = 'active';
  ```

* **Khi nào CẦN comment:**
  - Business logic phức tạp (WHY we chose this approach)
  - Workarounds hoặc hacks (WHY we need this temporary solution)
  - Complex algorithms (WHY this formula/calculation)
  - Non-obvious decisions (WHY not use simpler approach)
  - Integration quirks (WHY we handle 3rd party API this way)

* **Khi nào KHÔNG CẦN comment:**
  - Code đã self-explanatory
  - Function/variable names đã mô tả rõ mục đích
  - Standard patterns (error handling, validation, CRUD operations)
  - Obvious operations (loop, map, filter)

* **Lodash Usage Comments:**
  ```javascript
  // ❌ Bad - Chỉ mô tả WHAT
  // Use lodash to get value
  const value = _.get(obj, 'path.to.value');

  // ✅ Good - Giải thích WHY
  // 3rd party API response structure may vary - safe access to prevent crashes
  const value = _.get(obj, 'data.results.0.value', defaultValue);
  ```

## 10. Quy trình & Quản lý Pull Request (PR)

* **Một PR, Một việc:** Mỗi Pull Request (PR) chỉ nên tập trung giải quyết một vấn đề duy nhất:
    * Logic mới
    * Bug fix
    * Refactor
    * KHÔNG được mix logic với refactor trong cùng một PR
* **PR Proto độc lập:** Nếu PR có sửa đổi file `*.proto`, PR đó **chỉ** được phép chứa các thay đổi liên quan đến file `*.proto`
* **Version Requirements:**
    * **Bắt buộc** tăng version trong file `version.json`
    * **Bắt buộc** update `VERSION.md` theo đúng template (xem bên dưới)
* **Dependencies:**
    * Đã có description Trello? Nếu chưa có description → KHÔNG CODE
    * Đã có proto? Nếu chưa có proto → KHÔNG CODE
    * Nếu có phụ thuộc proto, đảm bảo PR Proto đã được merge trước
* **Feature Flag:** Mọi chức năng nghiệp vụ mới phải được quản lý bằng Feature Flag
* **Localization PR riêng:** Nếu PR có sửa đổi file localization, PR đó **chỉ** được phép chứa các thay đổi liên quan đến localization

### VERSION.md Template (Bắt buộc)

```markdown
## 1.2.3 [feat] (Do Tri Quoc)
- country: all
- feat: create mmenu pull request template
- [issue](https://github.com/mmenuio/mmenu-mono-repo/issues/xxx)
```

## 11. Testing

* **Unit Tests:**
    * Viết unit test cho business logic quan trọng (services, utils)
    * Test coverage ít nhất 70% cho service layer
    * Sử dụng Jest framework
* **Integration Tests:**
    * Test các API endpoints quan trọng
    * Test database interactions
    * Test error cases
* **Test Command:** `npm run test`

## 12. Performance & Optimization

* **Caching:**
    * Implement caching cho data ít thay đổi
    * Sử dụng Redis khi cần
* **Query Optimization:**
    * Select only needed fields (`.select()`)
    * Use pagination
    * Avoid N+1 queries
    * Use indexes properly
* **Compression:** Sử dụng compression middleware cho response
* **Rate Limiting:** Implement rate limiting cho public APIs

## 13. Security

* **Authentication & Authorization:**
    * Luôn validate JWT token (sử dụng passport middleware)
    * Check permissions ở protected endpoints
* **Input Sanitization:**
    * Sử dụng `express-mongo-sanitize` để tránh NoSQL injection
    * Sử dụng `xss-clean` để tránh XSS attacks
    * Validate input với Joi schemas
* **Sensitive Data:**
    * Không log sensitive data (password, token, credit card)
    * Sử dụng environment variables cho secrets (`.env` file)
    * Không commit `.env` file
* **CORS:** Configure CORS properly
* **Helmet:** Sử dụng helmet middleware để set security headers

## 14. Code Review Checklist

Trước khi submit PR, tự review theo checklist sau:

- [ ] Diff description rõ ràng
- [ ] Link issue trong PR
- [ ] Đã tăng version trong `version.json`
- [ ] Đã update `VERSION.md` theo template
- [ ] Đã có description Trello
- [ ] Đã có proto (nếu cần)
- [ ] Xử lý lỗi try-catch đầy đủ
- [ ] Log lỗi ra Slack khi cần
- [ ] Không có function nào > 50 dòng (hoặc có giải thích hợp lý)
- [ ] PR chỉ làm một việc (logic hoặc refactor, không mix)
- [ ] Kiểm tra null/undefined với lodash
- [ ] Code có thể viết ngắn hơn không?
- [ ] Sử dụng array methods (map, filter) thay vì for loops
- [ ] Sử dụng early return
- [ ] **KHÔNG sử dụng Promise.all()**
- [ ] **KHÔNG có rủi ro vòng lặp vô hạn (infinite loop)** - tất cả loops có điều kiện dừng rõ ràng
- [ ] Recursive functions có base case và depth limit
- [ ] Localization (nếu có) được tách riêng PR
- [ ] Joi validation schemas được định nghĩa đầy đủ
- [ ] Đã test trên local
- [ ] Đã viết tests cho logic mới

## 15. Best Practices Cụ thể

### Controller Pattern
```javascript
// Good: Controller xử lý request/response
const createUser = catchAsync(async (req, res) => {
  const user = await userService.createUser(req.body);
  res.status(httpStatus.CREATED).send(user);
});
```

### Service Pattern
```javascript
// Good: Service chứa business logic
const createUser = async (userBody) => {
  if (await User.isEmailTaken(userBody.email)) {
    throw new ApiError(httpStatus.BAD_REQUEST, 'Email already taken');
  }
  return User.create(userBody);
};
```

### Validation Schema (Joi)
```javascript
// Good: Joi schema
const createUser = {
  body: Joi.object().keys({
    email: Joi.string().required().email(),
    password: Joi.string().required().min(8),
    name: Joi.string().required(),
  }),
};
```

### Safe Data Access
```javascript
// Bad
const userName = user.profile.name; // Có thể throw error nếu profile null

// Good
const userName = _.get(user, 'profile.name', 'Unknown');
// Or
const userName = user?.profile?.name ?? 'Unknown';
```

### Error Handling
```javascript
// Good
const getUser = async (userId) => {
  try {
    const user = await User.findById(userId);
    if (!user) {
      throw new ApiError(httpStatus.NOT_FOUND, 'User not found');
    }
    return user;
  } catch (error) {
    logger.error(`Error fetching user: ${error.message}`);
    // Log to Slack for critical errors
    await slack.sendErrorMessage(error);
    throw error;
  }
};
```

### Route Definition
```javascript
// Good: Routes với validation và auth
router
  .route('/')
  .post(auth('manageUsers'), validate(userValidation.createUser), userController.createUser)
  .get(auth('getUsers'), validate(userValidation.getUsers), userController.getUsers);

router
  .route('/:userId')
  .get(auth('getUsers'), validate(userValidation.getUser), userController.getUser)
  .patch(auth('manageUsers'), validate(userValidation.updateUser), userController.updateUser)
  .delete(auth('manageUsers'), validate(userValidation.deleteUser), userController.deleteUser);
```

## 16. Common Middlewares

* **auth:** Authentication middleware (passport JWT)
* **validate:** Request validation (Joi)
* **catchAsync:** Async error handler wrapper
* **rateLimiter:** Rate limiting
* **clsHooked:** Context local storage for tracing
* **customerLanguage:** Set customer language from header

## 17. Logging

* **Logger:** Sử dụng winston logger
* **Log Levels:**
    * `error`: Errors cần attention
    * `warn`: Warnings
    * `info`: General info
    * `debug`: Debug info (chỉ dev)
* **Structured Logging:** Log với context (userId, requestId, etc.)

---

**Lưu ý:** Tài liệu này là living document và sẽ được cập nhật theo thời gian dựa trên feedback và best practices mới.
