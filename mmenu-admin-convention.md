# Tài liệu: Quy ước Lập trình (Coding Convention) Dart/Flutter

Tài liệu này tổng hợp các quy ước và tiêu chuẩn chung dành cho team Dart/Flutter, được đúc kết từ vai trò của một Senior Developer và Technical Mentor.

**Triết lý cốt lõi:** "Code không chỉ chạy đúng mà còn phải sạch, hiệu quả, dễ bảo trì và dễ mở rộng."

---

## 1. Triết lý chung & Chất lượng Code

* **Rõ ràng & Ngắn gọn:** Ưu tiên code rõ ràng, dễ hiểu. Nếu có thể viết ngắn gọn hơn mà vẫn giữ được sự rõ ràng thì hãy thực hiện.
* **Không tái phát minh bánh xe (DRY):** Luôn kiểm tra các hàm `common`, `utils` hoặc thư viện đã có trước khi viết logic mới.
* **Tránh "Noise":** Chỉ commit những thay đổi thực sự cần thiết. Tránh các thay đổi về format, xuống dòng không liên quan đến mục tiêu chính của PR.
* **Ưu tiên Collection Lambda:** Sử dụng các hàm bậc cao của collection (như `.map`, `.where`, `.forEach`) thay vì viết các vòng `for` đơn giản (1-2 dòng) để code ngắn gọn và dễ đọc hơn.

## 2. Kiến trúc & Cấu trúc Code

* **Tách biệt Logic:** Tuyệt đối không để business logic (gọi API, tính toán nghiệp vụ phức tạp) ở tầng UI (Widgets).
* **Giới hạn độ dài:**
    * **File:** Một file không nên vượt quá 500 dòng.
    * **Hàm:** Một hàm không nên dài quá 50 dòng.
    * Nếu vượt quá giới hạn, đó là dấu hiệu cho thấy file/hàm đang làm quá nhiều việc và cần được chia nhỏ (refactor).
* **Sử dụng Early Return:** Ưu tiên sử dụng "early return" (guard clauses) để giảm độ sâu của các khối `if-else` và làm logic code sáng sủa hơn.
* **State Management (Bloc):** Khi định nghĩa state cho Bloc, cần định nghĩa rõ ràng kiểu dữ liệu, tránh dùng các kiểu private hoặc ngầm định (ví dụ: `ExampleData data` thay vì `_Data data`).

## 3. Function Naming & Parameter Conventions

### 3.1. Private Function Naming

* **Private/Internal Functions PHẢI có prefix underscore (`_`):**
  ```dart
  // ✅ Good: Private function với underscore prefix
  String _normalizeHourMinute(String hourPart, String minutePart) {
    return '${hourPart.padLeft(2, '0')}:${minutePart.padLeft(2, '0')}';
  }

  String _formatNumberToHourMinute({required int value, required String emptyDisplay}) {
    // ...implementation
  }

  // ❌ Bad: Private function không có underscore prefix
  String normalizeHourMinute(String hourPart, String minutePart) {
    // ...
  }
  ```

* **Quy tắc:**
  - Nếu function KHÔNG được export ra ngoài (private/helper) → PHẢI thêm `_` prefix
  - Nếu function được export hoặc là public method → KHÔNG thêm `_` prefix
  - Điều này giúp dễ dàng phân biệt public/private APIs
  - Dart đã support `_` prefix natively cho private members

### 3.2. Object Parameters Pattern (Named Parameters)

* **Function với nhiều parameters (≥2) NÊN sử dụng named parameters:**
  ```dart
  // ✅ Good: Named parameters rõ ràng
  String _formatNumberToHourMinute({
    required int value,
    required String emptyDisplay,
  }) {
    if (value == 0) return emptyDisplay;
    final parsed = DateTime.fromMillisecondsSinceEpoch(value);
    return DateFormat('HH:mm').format(parsed);
  }

  // Caller rõ ràng và dễ hiểu
  _formatNumberToHourMinute(value: timestamp, emptyDisplay: '-');

  // ❌ Bad: Positional parameters không rõ ràng
  String formatNumberToHourMinute(int value, String emptyDisplay) {
    // ...
  }

  // Caller khó đọc và dễ nhầm lẫn thứ tự
  formatNumberToHourMinute(timestamp, '-');
  ```

* **Lý do:**
  - Caller explicitly hiểu rõ ý nghĩa của từng parameter
  - Dễ dàng thêm/xóa parameters mà không ảnh hưởng đến thứ tự
  - Self-documenting code
  - Dart best practices recommend named parameters

* **Exceptions:** Function với 1 parameter hoặc parameters rõ ràng (e.g., `list.map(callback)`) có thể giữ positional parameters

### 3.3. Error Handling với Try-Catch

* **Public methods NÊN có try-catch với fallback value:**
  ```dart
  // ✅ Good: Method có try-catch fallback về emptyDisplay
  String formatTimeToHourMinute(dynamic value, {String emptyDisplay = ''}) {
    try {
      if (value == null) {
        return emptyDisplay;
      }

      if (value is int) {
        return _formatNumberToHourMinute(value: value, emptyDisplay: emptyDisplay);
      }

      if (value is String) {
        return _formatStringToHourMinute(value: value, emptyDisplay: emptyDisplay);
      }

      final parsedValue = DateTime.parse(value.toString());
      return DateFormat('HH:mm').format(parsedValue);
    } catch (e) {
      logger.error('Error formatting time to HH:mm: $e');
      return emptyDisplay;
    }
  }

  // ❌ Bad: Caller phải tự xử lý fallback
  final time = formatTimeToHourMinute(value, emptyDisplay: '') ?? '';  // KHÔNG CẦN THIẾT!
  ```

* **Quy tắc:**
  - Function PHẢI handle errors internally và return safe fallback value
  - Caller KHÔNG NÊN sử dụng `?? ''` hoặc `?? null` sau khi gọi function
  - Fallback value nên được truyền vào như một named parameter (e.g., `emptyDisplay`)

* **Benefits:**
  - Giảm code duplication ở callers
  - Consistent error handling
  - Safer runtime execution
  - Cleaner caller code

### 3.4. Public Function Documentation (DartDoc)

* **Tất cả public functions/methods PHẢI có DartDoc comments:**
  ```dart
  /// Formats various time value types into HH:mm format.
  ///
  /// Takes a [value] which can be DateTime, String, int, or null, and converts
  /// it to HH:mm format. Returns [emptyDisplay] if the value is invalid or
  /// cannot be formatted.
  ///
  /// Parameters:
  /// - [value]: The time value to format (can be DateTime, String, int, or null)
  /// - [emptyDisplay]: The fallback string to return if formatting fails (default: "")
  ///
  /// Returns a formatted time string in HH:mm format, or [emptyDisplay] if formatting fails.
  ///
  /// Example:
  /// ```dart
  /// // Format timestamp
  /// formatTimeToHourMinute(value: 1609459200000, emptyDisplay: '-'); // "10:00"
  ///
  /// // Handle null/invalid values
  /// formatTimeToHourMinute(value: null, emptyDisplay: '-'); // "-"
  /// ```
  String formatTimeToHourMinute({dynamic value, String emptyDisplay = ''}) {
    try {
      if (value == null) {
        return emptyDisplay;
      }

      if (value is int) {
        return _formatNumberToHourMinute(value: value, emptyDisplay: emptyDisplay);
      }

      if (value is String) {
        return _formatStringToHourMinute(value: value, emptyDisplay: emptyDisplay);
      }

      final parsedValue = DateTime.parse(value.toString());
      return DateFormat('HH:mm').format(parsedValue);
    } catch (e) {
      logger.error('Error formatting time to HH:mm: $e');
      return emptyDisplay;
    }
  }
  ```

* **DartDoc PHẢI bao gồm:**
  - **Description**: Mô tả ngắn gọn function làm gì (WHY, không phải WHAT)
  - **Parameters**: Mô tả chi tiết từng parameter và ý nghĩa
  - **Returns**: Mô tả giá trị trả về và các trường hợp đặc biệt
  - **Example**: Ít nhất 1-2 ví dụ sử dụng thực tế trong code block
  - **Throws** (nếu có): Mô tả các exceptions có thể xảy ra

* **Private functions CÓ THỂ có DartDoc nhưng không bắt buộc:**
  - Nếu logic phức tạp → NÊN có DartDoc
  - Nếu đơn giản và tên hàm đã self-explanatory → KHÔNG cần

* **Ví dụ BAD - Không đủ thông tin:**
  ```dart
  // ❌ Bad: Comment quá chung chung, không có ví dụ
  /// Format time
  String formatTimeToHourMinute(dynamic value) {
    // ...
  }
  ```

* **Ví dụ GOOD - Đầy đủ thông tin:**
  ```dart
  // ✅ Good: Mô tả rõ ràng, có examples, edge cases
  /// Calculates the total working hours by subtracting break time from total time.
  ///
  /// Takes [totalMinutes] including breaks and subtracts [breakMinutes] to get
  /// the net working time. The result is converted to hours and rounded to 2
  /// decimal places.
  ///
  /// Parameters:
  /// - [totalMinutes]: Total minutes including breaks
  /// - [breakMinutes]: Break time in minutes
  ///
  /// Returns net working hours rounded to 2 decimal places.
  ///
  /// Example:
  /// ```dart
  /// // 8 hours with 1 hour break = 7 hours working time
  /// calculateWorkingHours(totalMinutes: 480, breakMinutes: 60); // 7.00
  ///
  /// // Handle zero break time
  /// calculateWorkingHours(totalMinutes: 480, breakMinutes: 0); // 8.00
  /// ```
  double calculateWorkingHours({
    required int totalMinutes,
    required int breakMinutes,
  }) {
    return ((totalMinutes - breakMinutes) / 60 * 100).round() / 100;
  }
  ```

### 3.5. Unit Testing Requirements

* **Tất cả utility functions và business logic methods PHẢI có unit tests:**
  - Test file đặt trong thư mục `test/` với cấu trúc tương ứng
  - Tên file: `[filename]_test.dart`
  - Coverage: **Minimum 90%** cho utility functions

* **Test PHẢI cover các boundary cases sau:**

  **1. Null/Undefined**
  ```dart
  group('formatTimeToHourMinute', () {
    test('should return emptyDisplay for null value', () {
      expect(formatTimeToHourMinute(value: null, emptyDisplay: '-'), equals('-'));
    });
  });
  ```

  **2. Empty Values**
  ```dart
  test('should return emptyDisplay for empty string', () {
    expect(formatTimeToHourMinute(value: '', emptyDisplay: '-'), equals('-'));
  });

  test('should return emptyDisplay for whitespace-only string', () {
    expect(formatTimeToHourMinute(value: '   ', emptyDisplay: '-'), equals('-'));
  });
  ```

  **3. Extreme Numbers**
  ```dart
  test('should handle zero', () {
    expect(formatTimeToHourMinute(value: 0, emptyDisplay: '-'), equals('-'));
  });

  test('should handle negative numbers', () {
    expect(formatTimeToHourMinute(value: -1000), isNotNull);
  });

  test('should handle very large numbers', () {
    expect(formatTimeToHourMinute(value: 9223372036854775807), isNotNull);
  });
  ```

  **4. Invalid Input**
  ```dart
  test('should not throw on invalid input', () {
    expect(() => formatTimeToHourMinute(value: 'invalid'), returnsNormally);
  });

  test('should handle unexpected types gracefully', () {
    expect(() => formatTimeToHourMinute(value: {}), returnsNormally);
  });
  ```

  **5. Exception Handling**
  ```dart
  test('should handle and log errors gracefully', () {
    // Mock logger if needed
    final result = formatTimeToHourMinute(
      value: problematicValue,
      emptyDisplay: 'fallback',
    );

    expect(result, equals('fallback'));
    // Verify logger was called if mocked
  });
  ```

* **Test Structure Best Practices:**
  - Sử dụng `group` để group related tests
  - Sử dụng `test` với descriptive names
  - Mỗi test chỉ test một behavior
  - Sử dụng `setUp` / `tearDown` để setup/cleanup
  - Mock external dependencies (API calls, database, etc.)

* **Coverage Requirements:**
  - **Utils functions**: 100% coverage (lines, branches, functions)
  - **Business logic**: Minimum 90% coverage
  - **Widgets**: Minimum 80% coverage (sử dụng widget tests)
  - **Generated code**: Không yêu cầu coverage

* **Running Tests:**
  ```bash
  flutter test                          # Run all tests
  flutter test --coverage               # Generate coverage report
  flutter test test/path/to/test.dart   # Run specific test file
  flutter test --watch                  # Run tests in watch mode
  ```

## 4. Lập trình An toàn & Phòng thủ (Defensive Programming)

* **Xử lý Null:** Luôn kiểm tra null cẩn thận, đặc biệt với dữ liệu từ API, `Get.arguments`, hoặc dữ liệu người dùng nhập vào.
    * *Ví dụ:* `Get.arguments?['key'] ?? 0`
* **Truy cập Collection:**
    * Luôn kiểm tra kết quả `-1` khi sử dụng `indexWhere`.
    * Sử dụng các hàm an toàn như `getFirstOrNull`, `getFirstWhereOrNull` (hoặc các hàm tương tự do team định nghĩa) thay vì `first` hoặc `firstWhere` để tránh exception "No element".
* **CẤM Vòng lặp vô hạn (Infinite Loop):**
    * **Tuyệt đối không được** code có khả năng gây ra vòng lặp vô hạn
    * Luôn đảm bảo điều kiện dừng rõ ràng trong các vòng lặp `while`, `for`, `do-while`
    * Sử dụng biến đếm hoặc điều kiện break để tránh infinite loop
    * Với recursive functions: Luôn có base case rõ ràng và kiểm tra depth limit
    * *Ví dụ tốt:*
        ```dart
        // Bad: Vòng lặp có thể vô hạn
        while (true) {
          if (condition) break; // Nếu condition không bao giờ true -> infinite loop
        }

        // Good: Có giới hạn rõ ràng
        const maxRetries = 3;
        int retryCount = 0;
        while (retryCount < maxRetries) {
          if (tryOperation()) break;
          retryCount++;
        }

        // Good: Recursive với depth limit
        void traverse(Node? node, [int depth = 0]) {
          if (node == null || depth >= 10) return; // Base case + depth limit
          process(node);
          traverse(node.left, depth + 1);
        }
        ```

## 5. Quy trình & Quản lý Pull Request (PR)

* **Một PR, Một việc:** Mỗi Pull Request (PR) chỉ nên tập trung giải quyết một vấn đề duy nhất (ví dụ: một tính năng, một bugfix, hoặc một đợt refactor).
* **PR Proto độc lập:** Nếu PR có sửa đổi file `*.proto`, PR đó **chỉ** được phép chứa các thay đổi liên quan đến file `*.proto`.
* **Phụ thuộc Backend:** Nếu PR có phụ thuộc vào API mới, hãy đảm bảo code backend đã được triển khai lên môi trường (dev/staging) trước khi yêu cầu review.
* **Phụ thuộc Proto:** Nếu thay đổi có liên quan đến Proto, đảm bảo PR Proto đã được merge trước.
* **Feature Flag:** Mọi chức năng nghiệp vụ mới phải được quản lý bằng Feature Flag.
    * *Tham khảo:* [Bảng quản lý Feature Flag](https://docs.google.com/spreadsheets/d/1mbLQRI07sf8tUGC1kMPGCRxHHzmHzmKPaz13rVCOQtg/edit?gid=0#gid=0)
* **File ngoại lệ:** Các file tài liệu, cấu hình (như `*.md`, `*.yaml`, `version.*`) được phép sửa đổi chung với các PR khác mà không vi phạm nguyên tắc "Một PR, Một việc".

## 6. Quy ước Cụ thể của Dự án

* **Widget Common:** Bắt buộc sử dụng các widget đã được chuẩn hóa trong `common`.
    * *Ví dụ:* Luôn sử dụng `ButtonCommon` từ `lib/src/features/widgets/button/button_common.dart` khi tạo button mới.
* **Logic theo Quốc gia:** Khi phát triển tính năng, phải xác định rõ tính năng này áp dụng cho quốc gia (country) nào và có logic xử lý đúng đắn.

## 7. BLoC/Provider Dependency Management

### 7.1. Component Reuse với BLoC/Provider Dependency

* **Documentation bắt buộc:** Mọi component tái sử dụng có dependency vào BLoC/Provider **PHẢI** được document rõ ràng:
  ```dart
  /// Custom button widget that requires [MyBloc] to be provided in the widget tree.
  ///
  /// **Dependencies:**
  /// - Requires [BlocProvider<MyBloc>] or [BlocProvider.value] in parent widget tree
  ///
  /// **Usage:**
  /// ```dart
  /// BlocProvider(
  ///   create: (context) => MyBloc(),
  ///   child: MyCustomButton(),
  /// )
  /// ```
  class MyCustomButton extends StatelessWidget {
    // ...
  }
  ```

* **Kiểm tra Provider scope:** Trước khi tích hợp component mới vào parent widget, **PHẢI** đảm bảo:
  - Parent widget có `BlocProvider` hoặc `Provider` đúng scope
  - Component được đặt trong subtree có thể access được Provider/BLoC
  - Test component ở nhiều parent khác nhau để đảm bảo không bị lỗi "Could not find Provider/BLoC"

* **Tách logic ra khỏi UI:** Logic nghiệp vụ (business logic) **KHÔNG NÊN** nằm trong UI event handlers (như `onPressed`, `onTap`):
  ```dart
  // ❌ Bad: Logic nằm trong UI event handler, khó test và debug
  ElevatedButton(
    onPressed: () {
      final bloc = context.read<MyBloc>();
      bloc.add(SomeEvent());
      // Complex business logic here...
    },
    child: Text('Submit'),
  )

  // ✅ Good: Logic được tách ra method riêng, dễ test
  ElevatedButton(
    onPressed: () => _handleSubmit(context),
    child: Text('Submit'),
  )

  void _handleSubmit(BuildContext context) {
    final bloc = context.read<MyBloc>();
    bloc.add(SomeEvent());
    // Complex business logic here...
  }
  ```

* **Widget Tree Structure:** Khi sử dụng component có dependency, đảm bảo cấu trúc widget tree nhất quán:
  ```dart
  // ✅ Good: Provider scope rõ ràng và đúng vị trí
  BlocProvider(
    create: (context) => MyBloc(),
    child: Scaffold(
      body: Column(
        children: [
          MyCustomButton(), // Component có thể access MyBloc
        ],
      ),
    ),
  )

  // ❌ Bad: Component nằm ngoài Provider scope
  Scaffold(
    body: Column(
      children: [
        MyCustomButton(), // Lỗi: Could not find Provider/BLoC
      ],
    ),
  )
  ```

### 7.2. Checklist trước khi tích hợp Component

Trước khi tích hợp một component mới vào màn hình, **PHẢI** kiểm tra:

- [ ] Component có dependency vào BLoC/Provider không?
- [ ] Nếu có, parent widget đã được bọc bởi `BlocProvider`/`Provider` chưa?
- [ ] Đã test component ở tất cả các parent widgets sẽ sử dụng nó chưa?
- [ ] Logic nghiệp vụ đã được tách ra khỏi UI event handlers chưa?
- [ ] Component đã được document rõ ràng về dependencies chưa?

### 7.3. Testing Component với BLoC Dependency

* **Widget Test với BLoC:** Khi test component có BLoC dependency, **PHẢI** wrap component trong `BlocProvider`:
  ```dart
  testWidgets('MyCustomButton should trigger BLoC event', (tester) async {
    final bloc = MockMyBloc();
    
    await tester.pumpWidget(
      MaterialApp(
        home: BlocProvider<MyBloc>.value(
          value: bloc,
          child: MyCustomButton(),
        ),
      ),
    );

    await tester.tap(find.byType(MyCustomButton));
    await tester.pump();

    verify(() => bloc.add(any())).called(1);
  });
  ```

* **Test nhiều parent contexts:** Đảm bảo component hoạt động đúng ở nhiều widget tree structures khác nhau.

## 8. Localization (Quốc tế hóa - i18n)

* **Không Hard-code:** Tuyệt đối không hard-code tiếng Việt (hoặc bất kỳ ngôn ngữ nào) trong code.
* **Hoàn thành Localization:** Mọi text hiển thị cho người dùng phải được localize. Không để lại ghi chú `// TODO: localize`.
* **PR Localization độc lập:** Nếu PR có sửa đổi file localization (ví dụ: `.arb`), PR đó **chỉ** được phép chứa các thay đổi liên quan đến file localization.