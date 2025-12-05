# Tài liệu: Quy ước Lập trình (Coding Convention) NestJS/TypeScript Backend

Tài liệu này tổng hợp các quy ước và tiêu chuẩn chung dành cho tất cả các dự án Backend sử dụng NestJS/TypeScript trong MMenu mono-repo (bao gồm mmenu-hrm, mmenu-ai-agent, và các dự án khác), được đúc kết từ vai trò của một Senior Developer và Technical Mentor.

**Áp dụng cho:** Tất cả projects sử dụng NestJS + TypeScript + gRPC/REST API

**Triết lý cốt lõi:** "Code không chỉ chạy đúng mà còn phải sạch, hiệu quả, dễ bảo trì và dễ mở rộng."

---

## 1. Triết lý chung & Chất lượng Code

* **Rõ ràng & Ngắn gọn:** Ưu tiên code rõ ràng, dễ hiểu. Nếu có thể viết ngắn gọn hơn mà vẫn giữ được sự rõ ràng thì hãy thực hiện.
* **Không tái phát minh bánh xe (DRY):** Luôn kiểm tra các hàm `common`, `utils` hoặc thư viện đã có trước khi viết logic mới.
* **Tránh "Noise":** Chỉ commit những thay đổi thực sự cần thiết. Tránh các thay đổi về format, xuống dòng không liên quan đến mục tiêu chính của PR.
* **Ưu tiên Collection Methods:** Sử dụng các hàm bậc cao của array (như `.map`, `.filter`, `.forEach`, `.reduce`, `.some`, `.every`) thay vì viết các vòng `for` đơn giản (1-2 dòng) để code ngắn gọn và dễ đọc hơn.
* **Sử dụng Lodash:** Khi xử lý data, ưu tiên sử dụng lodash (`_`) cho các thao tác phổ biến để tránh lỗi null/undefined.

## 2. TypeScript Strict Mode

* **Luôn khai báo type đầy đủ:** Định nghĩa rõ ràng `type`, `interface` hoặc `enum` cho mọi biến, tham số và giá trị trả về.
* **Tuyệt đối không dùng `any`/`unknown`** khi có thể định nghĩa type cụ thể. Nếu bắt buộc phải dùng, phải có comment giải thích lý do.
* **TypeScript Strict Mode:** Project sử dụng strict mode, phải tuân thủ:
  - `noImplicitAny: true`
  - `strictNullChecks: true`
  - `strictFunctionTypes: true`
  - `strictPropertyInitialization: true`
* **Generic Types:** Sử dụng generics để tái sử dụng code và đảm bảo type safety.

## 3. Kiến trúc & Cấu trúc Code (NestJS Module Pattern)

* **Tuân thủ NestJS Architecture:**
  - **Modules:** Tổ chức code theo features, mỗi feature là một module độc lập
  - **Controllers:** Xử lý HTTP endpoints (REST) hoặc gRPC endpoints với `@GrpcMethod` decorator
  - **Services:** Chứa business logic
  - **Converters:** Chuyển đổi giữa Proto và DTO (cho gRPC projects) hoặc DTO transformations (cho REST projects)
  - **DTOs:** Data transfer objects với class-validator
  - **Guards:** Authentication và authorization
  - **Interceptors:** Cross-cutting concerns (logging, transformation)

  **Note:** Tùy thuộc vào project, bạn có thể sử dụng:
  - **gRPC** (mmenu-hrm): Controllers với `@GrpcMethod`, Proto-first design
  - **REST API** (mmenu-ai-agent): Controllers với `@Get`, `@Post`, etc.

* **Cấu trúc Module:**
  ```
  src/
  ├── [feature]/
  │   ├── [feature].module.ts       # Module definition
  │   ├── [feature].controller.ts   # gRPC endpoints
  │   ├── [feature].service.ts      # Business logic
  │   ├── [feature].converter.ts    # Proto ↔ DTO conversion
  │   └── [feature].dto.ts          # DTOs with validation
  ├── core/
  │   ├── common/
  │   │   ├── guards/               # Auth guards
  │   │   ├── interceptors/         # Logging, etc.
  │   │   └── utils/                # Shared utilities
  │   └── grpc-app/                 # gRPC initialization
  ├── database/
  │   └── schemas/                  # Mongoose schemas
  └── main.ts                       # Application entry
  ```

* **Giới hạn độ dài:**
  - **File:** Một file không nên vượt quá 300 dòng
  - **Hàm/Function:** Một hàm không nên dài quá 50 dòng
  - Nếu vượt quá giới hạn, đó là dấu hiệu cho thấy file/hàm đang làm quá nhiều việc và cần được chia nhỏ (refactor)

* **⚠️ QUAN TRỌNG - Khi Refactor Code:**
  - **PHẢI tuân theo tiêu chuẩn trong file:** `code-convention-refactor.md`
  - **Pure Refactor Only:** Chỉ copy-paste code, KHÔNG được sửa logic khi refactor
  - **Proof Required:** Sau khi tạo PR, PHẢI review và comment proof chứng minh pure refactor
  - **Small PRs:** Một PR chỉ refactor một method/function hoặc một nhóm methods liên quan
  - **Quality Checks:** Phải chạy `npm run lint`, `npm run test`, `npm run build` trước khi commit
  - Xem chi tiết: `/code-convention/code-convention-refactor.md`

* **Sử dụng Early Return:** Ưu tiên sử dụng "early return" (guard clauses) để giảm độ sâu của các khối `if-else` và làm logic code sáng sủa hơn

* **Business Logic Placement:** Business logic phải nằm trong service layer, không đặt trong controller

* **Dependency Injection:** Sử dụng NestJS DI system để inject services, repositories và dependencies

### 3.1. Constructor Inheritance với Dependency Injection

**⚠️ QUAN TRỌNG:** Khi kế thừa class có dependency injection, KHÔNG khai báo lại access modifiers (`protected`/`private`/`public`) ở constructor của subclass.

**Vấn đề:**
- Khi khai báo tham số constructor với access modifier (như `protected readonly`) trong subclass, TypeScript sẽ tạo property mới trong subclass
- Property mới này sẽ **shadow** (che khuất) property của base class
- Khi NestJS inject dependencies, có thể xảy ra trường hợp property bị `undefined` ở base class hoặc subclass
- Điều này gây lỗi runtime khó debug vì TypeScript compile thành công nhưng DI không hoạt động đúng

**✅ Cách làm ĐÚNG:**

```typescript
// Base class - Khai báo protected readonly ở đây
@Injectable()
export class BaseExcelExporter {
  constructor(
    protected readonly attendanceService: AttendanceService,    // ✅ Khai báo ở base
    protected readonly employeeService: EmployeeService,        // ✅ Khai báo ở base
    protected readonly i18n: I18nService,                       // ✅ Khai báo ở base
  ) {}

  protected async getEmployeeData(employeeId: string) {
    // Base class có thể sử dụng this.employeeService
    return this.employeeService.findById(employeeId);
  }
}

// Subclass - CHỈ forward parameters, KHÔNG khai báo lại
@Injectable()
export class CompanyPayrollReportExporter extends BaseExcelExporter {
  constructor(
    attendanceService: AttendanceService,      // ✅ Không có protected readonly
    employeeService: EmployeeService,          // ✅ Chỉ là parameter
    i18n: I18nService,                         // ✅ Forward lên base class
  ) {
    super(attendanceService, employeeService, i18n);
  }

  async export() {
    // Subclass có thể sử dụng this.employeeService từ base class
    const data = await this.getEmployeeData('123');
    return data;
  }
}
```

**❌ Cách làm SAI (Gây lỗi):**

```typescript
// ❌ SAI: Khai báo lại protected readonly trong subclass
@Injectable()
export class CompanyPayrollReportExporter extends BaseExcelExporter {
  constructor(
    protected readonly attendanceService: AttendanceService,  // ❌ Tạo property mới
    protected readonly employeeService: EmployeeService,      // ❌ Shadow base class
    protected readonly i18n: I18nService,                     // ❌ Gây undefined
  ) {
    super(attendanceService, employeeService, i18n);
  }
  // Kết quả: this.employeeService có thể undefined ở base class!
}
```

**Giải thích kỹ thuật:**

1. TypeScript transform constructor parameters với access modifiers thành class properties
2. Khi subclass khai báo lại, nó tạo property mới che khuất property của base
3. NestJS DI inject vào subclass constructor, nhưng base class property có thể không được khởi tạo đúng
4. Kết quả: `this.service` undefined khi gọi từ base class methods

**Tham khảo:**
- Issue fix: PR #10682 - Fix constructor exporter after refactor
- Version: mmenu-hrm/backend v1.0.405

## 4. Function Naming & Parameter Conventions

### 4.1. Private Function Naming

* **Private/Internal Functions PHẢI có prefix underscore (`_`):**
  ```typescript
  // ✅ Good: Private function với underscore prefix
  private _normalizeHourMinute(hourPart: string, minutePart: string): string {
    return `${hourPart.padStart(2, "0")}:${minutePart.padStart(2, "0")}`;
  }

  private _formatNumberToHourMinute({ value, emptyDisplay }: { value: number; emptyDisplay: string }): string {
    // ...implementation
  }

  // ❌ Bad: Private function không có underscore prefix
  private normalizeHourMinute(hourPart: string, minutePart: string): string {
    // ...
  }
  ```

* **Quy tắc:**
  - Nếu function KHÔNG được export ra ngoài (private/helper) → PHẢI thêm `_` prefix
  - Nếu function được export hoặc là public method → KHÔNG thêm `_` prefix
  - Điều này giúp dễ dàng phân biệt public/private APIs

### 4.2. Object Parameters Pattern

* **Function với nhiều parameters (≥2) NÊN sử dụng object destructuring:**
  ```typescript
  // ✅ Good: Explicit object parameters
  private _formatNumberToHourMinute({
    value,
    emptyDisplay,
  }: {
    value: number;
    emptyDisplay: string;
  }): string {
    if (value === 0) return emptyDisplay;
    const parsed = dayjs(value);
    return parsed.isValid() ? parsed.format("HH:mm") : emptyDisplay;
  }

  // Caller rõ ràng và dễ hiểu
  this._formatNumberToHourMinute({ value: timestamp, emptyDisplay: "-" });

  // ❌ Bad: Positional parameters không rõ ràng
  private formatNumberToHourMinute(value: number, emptyDisplay: string): string {
    // ...
  }

  // Caller khó đọc và dễ nhầm lẫn thứ tự
  this.formatNumberToHourMinute(timestamp, "-");
  ```

* **Lý do:**
  - Caller explicitly hiểu rõ ý nghĩa của từng parameter
  - Dễ dàng thêm/xóa parameters mà không ảnh hưởng đến thứ tự
  - Self-documenting code

* **Exceptions:** Function với 1 parameter hoặc parameters rõ ràng (e.g., `Array.map(callback)`) có thể giữ positional parameters

### 4.3. Error Handling với Try-Catch

* **Public/Exported methods NÊN có try-catch với fallback value:**
  ```typescript
  // ✅ Good: Method có try-catch fallback về emptyDisplay
  public formatTimeToHourMinute(
    value: DatePickerFormat,
    emptyDisplay = "",
  ): string {
    try {
      if (value === null || value === undefined) {
        return emptyDisplay;
      }

      if (typeof value === "number") {
        return this._formatNumberToHourMinute({ value, emptyDisplay });
      }

      if (typeof value === "string") {
        return this._formatStringToHourMinute({ value, emptyDisplay });
      }

      const parsedValue = dayjs(value as Dayjs | Date);
      return parsedValue.isValid()
        ? parsedValue.format("HH:mm")
        : emptyDisplay;
    } catch (error) {
      this.logger.error("Error formatting time to HH:mm:", error);
      return emptyDisplay;
    }
  }

  // ❌ Bad: Caller phải tự xử lý fallback
  const time = this.formatTimeToHourMinute(value, "") || null;  // KHÔNG CẦN THIẾT!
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

### 4.4. JSDoc Comments (Tiếng Việt)

* **YÊU CẦU BẮT BUỘC: Tất cả methods (public và private) PHẢI có JSDoc comments bằng TIẾNG VIỆT:**
  - Comment phải viết TRƯỚC function signature
  - Sử dụng JSDoc format chuẩn
  - Giải thích rõ ràng, dễ hiểu bằng tiếng Việt
  - Mỗi khi tạo mới hoặc sửa đổi function, AI agent PHẢI cập nhật comment

* **Format chuẩn cho Vietnamese JSDoc:**
  ```typescript
  /**
   * Lấy danh sách attendance với filter và phân quyền
   *
   * Chức năng:
   * - Lọc theo ngày, tên nhân viên, phòng ban, trạng thái
   * - Kiểm tra quyền: user có VIEW_ATTENDANCES xem tất cả, không thì chỉ xem của mình
   * - Hỗ trợ sắp xếp và phân trang
   * - Format dữ liệu với thông tin department, employee
   *
   * @param data - Request data
   * @param data.companyId - ID công ty (required)
   * @param data.dateFilter - Lọc theo khoảng thời gian
   * @param data.searchFilter - Tìm kiếm theo tên (regex)
   * @param data.pagination - Thông tin phân trang (page, limit)
   * @param user - Thông tin user login (optional, để check quyền)
   *
   * @returns Object chứa:
   * - attendances: Danh sách attendance đã format
   * - pagination: Thông tin phân trang nếu có request
   *
   * @example
   * const result = await service.getTimesheet({
   *   companyId: 'abc',
   *   dateFilter: { startDate: '2024-01-01', endDate: '2024-01-31' },
   *   pagination: { page: 1, limit: 20 }
   * }, user);
   */
  async getTimesheet(data: GetTimesheetDto, user?: UserDto) {
    // Implementation
  }
  ```

* **Cấu trúc comment bắt buộc:**
  1. **Mô tả tổng quan** - 1 câu ngắn gọn giải thích hàm làm gì
  2. **Chức năng** - Liệt kê 3-5 chức năng chính (nếu phức tạp)
  3. **@param** - Mô tả TẤT CẢ parameters với type và ý nghĩa
     - Với object param: Liệt kê các field quan trọng
     - Ghi rõ optional/required
  4. **@returns** - Mô tả cấu trúc return value
     - Liệt kê các field trong object return
  5. **@example** - Ít nhất 1 ví dụ sử dụng thực tế

* **Private methods:**
  - PHẢI có JSDoc comment (giống như public methods)
  - Có thể ngắn gọn hơn nếu logic đơn giản
  - Nếu logic phức tạp → Comment chi tiết với đầy đủ @param, @returns, @example

* **Khi nào cần update comment:**
  - ✅ Khi thêm/sửa/xóa parameters
  - ✅ Khi thay đổi return type
  - ✅ Khi thay đổi business logic quan trọng
  - ✅ Khi refactor function (ngay cả khi logic không đổi)
  - ❌ KHÔNG update nếu chỉ sửa implementation detail bên trong

### 4.5. Unit Testing Requirements

* **Tất cả utility functions và service methods PHẢI có unit tests:**
  - Test file đặt cùng thư mục với source file
  - Tên file: `[filename].spec.ts`
  - Coverage: **Minimum 90%** cho utility functions

* **Test PHẢI cover các boundary cases sau:**

  **1. Null/Undefined**
  ```typescript
  describe('formatTimeToHourMinute', () => {
    it('should return emptyDisplay for null value', () => {
      expect(service.formatTimeToHourMinute({ value: null, emptyDisplay: '-' })).toBe('-');
    });

    it('should return emptyDisplay for undefined value', () => {
      expect(service.formatTimeToHourMinute({ value: undefined, emptyDisplay: '-' })).toBe('-');
    });
  });
  ```

  **2. Empty Values**
  ```typescript
  it('should return emptyDisplay for empty string', () => {
    expect(service.formatTimeToHourMinute({ value: '', emptyDisplay: '-' })).toBe('-');
  });

  it('should return emptyDisplay for whitespace-only string', () => {
    expect(service.formatTimeToHourMinute({ value: '   ', emptyDisplay: '-' })).toBe('-');
  });
  ```

  **3. Extreme Numbers**
  ```typescript
  it('should handle zero', () => {
    expect(service.formatTimeToHourMinute({ value: 0, emptyDisplay: '-' })).toBe('-');
  });

  it('should handle negative numbers', () => {
    expect(service.formatTimeToHourMinute({ value: -1000 })).toBeDefined();
  });

  it('should handle very large numbers', () => {
    expect(service.formatTimeToHourMinute({ value: Number.MAX_SAFE_INTEGER })).toBeDefined();
  });
  ```

  **4. Invalid Input**
  ```typescript
  it('should not throw on invalid input', () => {
    expect(() => service.formatTimeToHourMinute({ value: 'invalid' })).not.toThrow();
  });

  it('should handle unexpected types gracefully', () => {
    expect(() => service.formatTimeToHourMinute({ value: {} as any })).not.toThrow();
  });
  ```

  **5. Exception Handling**
  ```typescript
  it('should handle and log errors gracefully', () => {
    const loggerSpy = jest.spyOn(service['logger'], 'error').mockImplementation();

    const result = service.formatTimeToHourMinute({
      value: problematicValue,
      emptyDisplay: 'fallback'
    });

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
  - **Generated code** (proto, etc.): Không yêu cầu coverage

* **Running Tests:**
  ```bash
  npm test                    # Run all tests
  npm run test:watch          # Run tests in watch mode
  npm run test:cov            # Generate coverage report
  npm run test -- <file>      # Run specific test file
  ```

## 5. API Design (gRPC hoặc REST)

### 5.1. Proto-First Design (Cho gRPC Projects)

**Áp dụng cho:** Projects sử dụng gRPC (như mmenu-hrm)

* **Tất cả schema phải từ Proto:** Request/response, storage models đều được generate từ proto files trong `/proto/`.

* **Proto Organization:**
  - `/proto/serving/models/` - Message definitions
  - `/proto/serving/services/` - Service definitions

* **Proto Workflow:**
  1. Update proto files khi cần thay đổi API contract
  2. Run `npm run build:proto` để generate TypeScript code
  3. Commit cả proto files và generated code
  4. Update DTOs và converters tương ứng

* **Proto Versioning Rules:**
  - **KHÔNG BAO GIỜ** đổi số thứ tự của field proto
  - Nếu cần bỏ field cũ: đánh dấu `deprecated`, thêm field mới với số mới
  - Maintain backward compatibility

### 5.2. REST API Design (Cho REST Projects)

**Áp dụng cho:** Projects sử dụng REST API (như mmenu-ai-agent)

* **RESTful Principles:**
  - Sử dụng HTTP verbs đúng nghĩa: GET, POST, PUT, PATCH, DELETE
  - Resource-based URLs: `/api/users/:id` thay vì `/api/getUser`
  - Proper HTTP status codes: 200, 201, 400, 401, 403, 404, 500

* **API Versioning:**
  - URL versioning: `/api/v1/users`, `/api/v2/users`
  - Maintain backward compatibility giữa các versions

* **Request/Response Format:**
  - Sử dụng DTOs với class-validator decorators
  - Consistent response structure
  - Proper error response format

## 6. gRPC Architecture (Cho gRPC Projects)

**Áp dụng cho:** Projects sử dụng gRPC (như mmenu-hrm)

* **Dual Server Setup (Optional):**
  - **gRPC Server** (e.g., port 50051) - Primary API cho internal communication
  - **REST Proxy Server** (e.g., port 3001) - HTTP proxy wrapping gRPC (nếu cần expose qua HTTP)

* **gRPC Controller Pattern:**
  ```typescript
  @Controller()
  export class EmployeeController {
    constructor(
      private readonly employeeService: EmployeeService,
      private readonly employeeConverter: EmployeeConverter,
    ) {}

    @GrpcMethod('EmployeeService', 'CreateEmployee')
    async createEmployee(
      data: CreateEmployeeRequest
    ): Promise<CreateEmployeeResponse> {
      const result = await this.employeeService.createEmployee(data);
      return this.employeeConverter.convertCreateEmployeeResponse(result);
    }
  }
  ```

* **gRPC Initialization:**
  - gRPC server được khởi tạo trong `src/core/grpc-app/grpc_app.init.ts`
  - Dynamic proto loading
  - Global interceptors (logging, error handling)

## 7. Authentication & Authorization

* **3-Layer Guard System:**
  1. **ClsGuard** - Request context isolation (nestjs-cls)
  2. **GrpcAuthenticationGuard** - JWT validation và employee lookup
  3. **GrpcAuthorizationGuard** - Permission-based access control

* **Authentication Decorators:**
  - `@RequirePermissions(Permission.XXX)` - Yêu cầu permission cụ thể
  - `@SkipAuth()` - Bypass authentication cho public endpoints
  - `@SelfService()` - Cho phép user truy cập data của chính họ

* **JWT Strategy:**
  - JWT token được validate qua Passport-JWT strategy
  - Token expiration và refresh logic
  - Secure secret management via environment variables

* **Context Management:**
  - Employee info và companyId được lưu trong `ClsService` context
  - Accessible qua `ClsService.get('employeeId')`, `ClsService.get('companyId')`
  - Thread-safe cho async operations

## 8. Database & Mongoose

* **Mongoose Schemas:**
  - Định nghĩa trong `src/database/schemas/`
  - Mỗi schema phải có type definitions rõ ràng
  - Indexes cho performance (especially cho fields thường query)
  - Timestamps (`createdAt`, `updatedAt`) khi cần

* **Query Optimization:**
  - Sử dụng `.lean()` cho read-only queries (không cần Mongoose document methods)
  - Select only needed fields với `.select()`
  - Avoid N+1 queries - sử dụng aggregation pipeline
  - Use pagination cho list queries

* **Transactions:**
  - Sử dụng MongoDB transactions cho operations cần atomicity
  - Always commit or rollback explicitly
  - Handle transaction errors properly

* **Schema Example:**
  ```typescript
  import { Schema, SchemaFactory } from '@nestjs/mongoose';
  import { Document } from 'mongoose';

  @Schema({ timestamps: true })
  export class Employee extends Document {
    @Prop({ required: true })
    fullName: string;

    @Prop({ required: true, unique: true, index: true })
    email: string;

    @Prop({ type: String, enum: EmployeeStatus })
    status: EmployeeStatus;
  }

  export const EmployeeSchema = SchemaFactory.createForClass(Employee);
  ```

## 9. DTO Validation Pattern

* **Class-Validator Decorators:** Sử dụng class-validator để validate request data

* **Namespace Pattern cho DTOs:**
  ```typescript
  import { IsMongoId, IsEnum, IsOptional, IsString } from 'class-validator';

  export namespace AttendanceDto {
    export class CreateAttendanceRequestDto {
      @IsMongoId()
      employeeId: string;

      @IsEnum(AttendanceStatus)
      status: AttendanceStatus;

      @IsOptional()
      @IsString()
      note?: string;
    }

    export class UpdateAttendanceRequestDto {
      @IsMongoId()
      attendanceId: string;

      @IsOptional()
      @IsEnum(AttendanceStatus)
      status?: AttendanceStatus;
    }
  }
  ```

* **Global Validation Pipe:** Applied trong gRPC bootstrap với options:
  - `whitelist: true` - Strip unknown properties
  - `forbidNonWhitelisted: true` - Throw error nếu có unknown properties
  - `transform: true` - Auto-transform payloads

## 10. Error Handling

* **GrpcError Utility:**
  ```typescript
  import { throwGrpcError } from '@/core/common/utils/error.util';
  import { status as grpc } from '@grpc/grpc-js';

  throwGrpcError(
    !employee,
    grpc.NOT_FOUND,
    'employee.not_found'  // i18n key
  );

  throwGrpcError(
    email && await this.isEmailTaken(email),
    grpc.ALREADY_EXISTS,
    'employee.email_already_exists'
  );
  ```

* **GrpcExceptionFilter:**
  - Catches tất cả exceptions globally
  - Formats errors thành gRPC status codes
  - Auto-translates error messages via i18n
  - Logs errors với Winston

* **Slack Notifications:**
  - Critical errors được gửi đến Slack channel
  - Include stack trace, request context, employee info
  - Configurable error levels

* **Error Handling Best Practices:**
  - Luôn wrap async operations trong try-catch
  - Throw specific gRPC status codes
  - Provide meaningful i18n error messages
  - KHÔNG nuốt lỗi im lặng - luôn throw hoặc log rõ ràng
  - Log context information cho debugging

## 11. Async/Await & Promises

* **Async/Await:** Luôn sử dụng async/await thay vì Promise chains

* **CẤM `Promise.all()`:**
  - Không sử dụng `Promise.all()` trừ khi có kiểm soát lỗi RÕ RÀNG
  - Lý do: Một promise fail sẽ làm tất cả fail, khó debug và control flow
  - Thay vào đó: Sử dụng `Promise.allSettled()` hoặc xử lý tuần tự

* **CẤM Vòng lặp vô hạn (Infinite Loop):**
  - **Tuyệt đối không được** code có khả năng gây ra vòng lặp vô hạn
  - Luôn đảm bảo điều kiện dừng rõ ràng trong các vòng lặp `while`, `for`, `do-while`
  - Sử dụng biến đếm hoặc điều kiện break để tránh infinite loop
  - Với recursive functions: Luôn có base case rõ ràng và kiểm tra depth limit

* **Good vs Bad Examples:**
  ```typescript
  // ❌ Bad: Promise.all() without error control
  const [user, orders, products] = await Promise.all([
    this.userService.getUser(userId),
    this.orderService.getOrders(userId),
    this.productService.getProducts(),
  ]);

  // ✅ Good: Sequential with error handling
  const user = await this.userService.getUser(userId);
  const orders = await this.orderService.getOrders(userId);
  const products = await this.productService.getProducts();

  // ✅ Good: Promise.allSettled() when you need concurrency
  const results = await Promise.allSettled([
    this.userService.getUser(userId),
    this.orderService.getOrders(userId),
  ]);
  results.forEach((result, index) => {
    if (result.status === 'rejected') {
      this.logger.error(`Operation ${index} failed: ${result.reason}`);
    }
  });

  // ❌ Bad: Infinite loop risk - no exit condition
  while (true) {
    const data = await this.fetchData();
    if (data) this.process(data);
    // Nguy hiểm: có thể chạy mãi nếu data luôn có giá trị
  }

  // ✅ Good: Có giới hạn và điều kiện dừng rõ ràng
  const MAX_RETRIES = 3;
  let retryCount = 0;
  while (retryCount < MAX_RETRIES) {
    try {
      const data = await this.fetchData();
      if (data) {
        this.process(data);
        break; // Thoát loop khi thành công
      }
    } catch (error) {
      retryCount++;
      if (retryCount >= MAX_RETRIES) {
        throw new Error('Max retries exceeded');
      }
    }
  }

  // ✅ Good: Recursive với base case và depth limit
  async processHierarchy(node: Node, depth = 0): Promise<void> {
    const MAX_DEPTH = 10;
    if (!node || depth >= MAX_DEPTH) return; // Base case + depth limit

    await this.processNode(node);

    if (node.children) {
      for (const child of node.children) {
        await this.processHierarchy(child, depth + 1);
      }
    }
  }
  ```

## 12. Internationalization (i18n)

* **Supported Languages:** English (en), Vietnamese (vi), Japanese (ja)

* **Translation Files:** `src/i18n/[lang]/`

* **Usage Pattern:**
  ```typescript
  import { I18nService } from 'nestjs-i18n';

  constructor(private readonly i18n: I18nService) {}

  async someMethod() {
    const message = await this.i18n.t('employee.created_successfully');
    // Use in error messages
    throwGrpcError(
      condition,
      grpc.status.INVALID_ARGUMENT,
      'employee.invalid_email'
    );
  }
  ```

* **Best Practices:**
  - Mọi user-facing message phải đi qua i18n system
  - Không hard-code tiếng Việt hoặc bất kỳ ngôn ngữ nào
  - Sử dụng nested keys cho organization: `employee.errors.not_found`
  - Complete localization - không để lại `// TODO: localize`

## 13. Testing Strategy

* **Testing Framework:** Jest với mongodb-memory-server

* **Integration Tests:**
  - Test files trong `/tests/integration-tests/`
  - Test pattern: setup → execute → assert → cleanup
  - Mỗi test phải độc lập và có thể chạy parallel
  - Test timeout: 30 giây mặc định

* **Test Client Pattern:**
  ```typescript
  export class EmployeeTestClient extends BaseClient {
    async createEmployee(request: CreateEmployeeRequest) {
      return this.employeeClient.createEmployee(request, this.metadata);
    }

    async getEmployee(request: GetEmployeeRequest) {
      return this.employeeClient.getEmployee(request, this.metadata);
    }
  }
  ```

* **Test Structure:**
  ```typescript
  describe('EmployeeService', () => {
    let employeeClient: EmployeeTestClient;
    let authClient: AuthTestClient;

    beforeAll(async () => {
      employeeClient = new EmployeeTestClient();
      authClient = new AuthTestClient();
    });

    beforeEach(async () => {
      // Setup test data
    });

    afterAll(async () => {
      // Cleanup
    });

    it('should create employee successfully', async () => {
      const request = new CreateEmployeeRequest();
      request.setEmail('test@example.com');

      const response = await employeeClient.createEmployee(request);

      expect(response.getEmployee()).toBeDefined();
      expect(response.getEmployee()?.getEmail()).toBe('test@example.com');
    });
  });
  ```

### **QUAN TRỌNG: Automated Testing Workflow**

**SAU MỖI LẦN CODE, AI AGENT PHẢI:**

1. **Chạy tests:** `npm run test` hoặc `npm run test -- <test-file-path>`
2. **Nếu có test fail:**
   - Đọc error message và stack trace CẨN THẬN
   - Fix code cho đến khi ALL tests pass
   - KHÔNG BAO GIỜ commit code khi có test fail
3. **Khi thêm feature hoặc fix bug mới:**
   - PHẢI viết integration test để chứng minh bug đã được fix
   - Test case phải cover cả happy path và edge cases
   - Test phải độc lập, không phụ thuộc vào test khác

**Important testing notes:**
- Database được clear sau mỗi test case (`afterEach` trong `setup.util.ts`)
- Mỗi test case cần tạo employee/company mới hoặc reuse từ beforeAll
- gRPC client errors được resolve thành `{code, message}` thay vì throw exception
- Sử dụng type assertion khi cần: `(response as unknown as {code: number})`

**Example test workflow:**
```typescript
it('should validate deadline correctly', async () => {
  // 1. Setup: Register and login
  await authClient.register({...});
  const loginRes = await authClient.login({...});

  // 2. Configure settings
  await overtimeClient.updateSettings({...});

  // 3. Test the validation
  const response = await overtimeClient.createOvertime({...});

  // 4. Assert error response (not exception!)
  expect((response as unknown as {code: number}).code)
    .toBe(grpc.status.FAILED_PRECONDITION);
});
```

### **QUAN TRỌNG: Lint Workflow**

**SAU MỖI LẦN CODE, AI AGENT PHẢI:**

1. **Chạy lint:** `npm run lint`
2. **Nếu có lint errors:**
   - ESLint sẽ tự động fix phần lớn errors với flag `--fix` (đã config sẵn)
   - Đọc remaining errors và fix manually
   - Chạy lại `npm run lint` để verify
   - KHÔNG BAO GIỜ commit code khi có lint errors

3. **Common lint errors và cách fix:**
   - `@typescript-eslint/no-explicit-any`: Thay `any` bằng type cụ thể
   - `@typescript-eslint/no-unused-vars`: Xóa hoặc prefix với `_` nếu intentionally unused
   - Formatting issues: Chạy `npm run format` để auto-fix với Prettier

**Workflow hoàn chỉnh cho mỗi code change:**
```bash
1. npm run lint     # Check và auto-fix lint errors
2. npm run test     # Run all tests
# Hoặc run specific test file:
# npm run test -- tests/integration-tests/[feature].integration.spec.ts
```

## 14. Logging

* **Winston Logger:** Configured trong `src/core/logger/`

* **Log Levels:**
  - `debug` - Detailed debug information (chỉ dev)
  - `info` - General informational messages
  - `warn` - Warning messages
  - `error` - Error messages cần attention

* **Structured Logging:**
  ```typescript
  this.logger.info('Employee created', {
    employeeId: employee._id,
    companyId: employee.companyId,
    requestId: context.requestId,
  });

  this.logger.error('Failed to create employee', {
    error: error.message,
    stack: error.stack,
    input: request,
  });
  ```

* **GrpcLoggingInterceptor:**
  - Auto-logs all gRPC requests/responses
  - Includes request ID, method name, duration
  - Configurable log level per environment

## 15. Code Quality Standards

* **ESLint:**
  - TypeScript ESLint plugin
  - Configured trong `.eslintrc.js`
  - Custom rules cho project standards

* **Prettier:**
  - Code formatting (semi: true, singleQuote: false, tabWidth: 2)
  - Configured trong `.prettierrc`
  - Run `npm run format` để auto-format

* **Pre-commit Hooks:**
  - Lint staged files
  - Run tests cho affected files
  - Format code automatically

* **Standards:**
  - No `any` types unless documented
  - No warnings hoặc errors khi commit
  - Files < 300 lines, functions < 50 lines
  - Comprehensive error handling

* **Comments Best Practices:**
  - **QUY TẮC VÀNG:** Comments phải giải thích **WHY** (tại sao), không phải **WHAT** (cái gì)
  - ❌ BAD: `// Get employee by ID` - Chỉ mô tả code làm gì
  - ✅ GOOD: `// Query database instead of cache to ensure latest status after payroll calculation` - Giải thích WHY
  - Comments cần thiết khi:
    - Business logic phức tạp (WHY we chose this approach)
    - Workarounds hoặc hacks (WHY we need this temporary solution)
    - Non-obvious decisions (WHY not use simpler approach)
    - Integration quirks (WHY we handle API response this way)
  - Comments KHÔNG cần thiết khi:
    - Code đã self-explanatory
    - Function/variable names rõ ràng
    - Standard patterns (validation, error handling)

## 16. Quy trình & Quản lý Pull Request (PR)

* **Một PR, Một việc:** Mỗi Pull Request (PR) chỉ nên tập trung giải quyết một vấn đề duy nhất:
  - Logic mới
  - Bug fix
  - Refactor
  - KHÔNG được mix logic với refactor trong cùng một PR

* **PR Proto độc lập:** Nếu PR có sửa đổi file `*.proto`, PR đó **chỉ** được phép chứa các thay đổi liên quan đến file `*.proto`

* **PR Requirements:**
  - Clear description của changes
  - Link đến issue/ticket
  - Country/environment áp dụng (nếu có)
  - Test results (all tests passing)
  - No lint errors

* **Dependencies:**
  - Đã có proto? Nếu chưa có proto → KHÔNG CODE
  - Nếu có phụ thuộc proto, đảm bảo PR Proto đã được merge trước

* **Feature Flag:** Mọi chức năng nghiệp vụ mới phải được quản lý bằng Feature Flag

## 17. Performance Best Practices

* **Database Optimization:**
  - Use indexes cho frequently queried fields
  - Implement pagination cho list queries
  - Avoid N+1 queries - use aggregation pipeline
  - Use `.lean()` cho read-only queries
  - Select only needed fields

* **Caching Strategy:**
  - Cache frequently accessed data (Redis hoặc in-memory)
  - Implement cache invalidation strategy
  - TTL cho cached data

* **Query Monitoring:**
  - Monitor slow queries
  - Optimize bottleneck queries
  - Use MongoDB profiler khi cần

* **Resource Management:**
  - Close database connections properly
  - Implement connection pooling
  - Handle memory leaks

## 18. Security Best Practices

* **Input Validation:**
  - Validate ALL input data với class-validator
  - Sanitize user input để prevent injection attacks
  - Use DTO validation pipes

* **Authentication & Authorization:**
  - Verify JWT token cho protected endpoints
  - Check permissions với permission system
  - Rate limiting cho sensitive endpoints

* **Sensitive Data:**
  - Không log sensitive data (password, token, personal info)
  - Use environment variables cho secrets (`.env` file)
  - KHÔNG commit `.env` file vào git
  - Encrypt sensitive data in database

* **Audit Logging:**
  - Log critical operations (payroll calculation, data export)
  - Include user context (employeeId, companyId)
  - Retain logs for compliance

## 19. Environment & Configuration

* **Environment Variables:**
  ```env
  MONGODB_URI=mongodb+srv://...
  GRPC_HOST=0.0.0.0
  GRPC_PORT=50051
  REST_API_HOST=0.0.0.0
  REST_API_PORT=3001
  JWT_SECRET=...
  LOG_LEVEL=debug
  AWS_S3_REGION=...
  AWS_S3_BUCKET=...
  SLACK_ALERT_BOT_TOKEN=...
  ```

* **ConfigService:**
  - Use NestJS ConfigService để access config
  - Validate environment variables on startup
  - Không hardcode config values

## 20. Code Review Checklist

Trước khi submit PR, tự review theo checklist sau:

- [ ] PR description rõ ràng với link issue
- [ ] Code follows NestJS architecture và module pattern
- [ ] Đã chạy `npm run build:proto` nếu có proto changes
- [ ] Đã chạy `npm run lint` và fix tất cả errors
- [ ] Đã chạy `npm run test` và ALL tests pass
- [ ] Viết integration tests cho logic mới
- [ ] Xử lý lỗi với try-catch đầy đủ
- [ ] Error messages đi qua i18n system
- [ ] Log critical errors ra Slack khi cần
- [ ] Không có function nào > 50 dòng (hoặc có giải thích hợp lý)
- [ ] Không có file nào > 300 dòng
- [ ] PR chỉ làm một việc (logic hoặc refactor, không mix)
- [ ] Type definitions đầy đủ, không dùng `any`
- [ ] Kiểm tra null/undefined với Lodash
- [ ] Sử dụng array methods (map, filter) thay vì for loops
- [ ] Sử dụng early return pattern
- [ ] **KHÔNG sử dụng Promise.all() nếu không có error control rõ ràng**
- [ ] **KHÔNG có rủi ro vòng lặp vô hạn** - tất cả loops có điều kiện dừng rõ ràng
- [ ] Recursive functions có base case và depth limit
- [ ] DTOs có validation decorators đầy đủ
- [ ] Controllers chỉ handle request/response, logic nằm trong services
- [ ] Database queries được optimize (indexes, lean, select)
- [ ] Sensitive data không bị log hoặc expose

## 20. Common Development Tasks

### Adding a New Feature Module

1. Create module directory: `src/[feature]/`
2. Define proto: `/proto/serving/models/[feature].proto` và `/proto/serving/services/[feature]_service.proto`
3. Run `npm run build:proto`
4. Create module: `[feature].module.ts`
5. Create DTOs: `[feature].dto.ts` với class-validator decorators
6. Create service: `[feature].service.ts` với business logic
7. Create controller: `[feature].controller.ts` với `@GrpcMethod` decorators
8. Create converter: `[feature].converter.ts` cho proto ↔ DTO transformation
9. Register module trong `app.module.ts`
10. Write integration tests
11. Run `npm run lint` và `npm run test`

### Modifying Proto Files

1. Update proto definition trong `/proto/serving/`
2. Run `npm run build:proto`
3. Update DTOs nếu cần
4. Update converters nếu cần
5. Update services nếu có breaking changes
6. Update tests
7. Commit both proto và generated files

### Adding Permissions

1. Add to `Permission` enum trong proto
2. Run `npm run build:proto`
3. Add to `@RequirePermissions()` decorator trong controller
4. Update permission seeding nếu cần
5. Test permission checks

## 21. Best Practices Examples

### Service Pattern
```typescript
@Injectable()
export class EmployeeService {
  constructor(
    @InjectModel(Employee.name)
    private readonly employeeModel: Model<Employee>,
    private readonly clsService: ClsService,
    private readonly logger: Logger,
  ) {}

  async createEmployee(dto: CreateEmployeeDto): Promise<Employee> {
    const companyId = this.clsService.get('companyId');

    // Validation
    throwGrpcError(
      await this.isEmailTaken(dto.email, companyId),
      grpc.status.ALREADY_EXISTS,
      'employee.email_already_exists'
    );

    try {
      const employee = await this.employeeModel.create({
        ...dto,
        companyId,
      });

      this.logger.info('Employee created', {
        employeeId: employee._id,
        companyId,
      });

      return employee;
    } catch (error) {
      this.logger.error('Failed to create employee', {
        error: error.message,
        dto,
      });
      throw error;
    }
  }

  private async isEmailTaken(
    email: string,
    companyId: string
  ): Promise<boolean> {
    const count = await this.employeeModel
      .countDocuments({ email, companyId })
      .lean();
    return count > 0;
  }
}
```

### Controller Pattern
```typescript
@Controller()
export class EmployeeController {
  constructor(
    private readonly employeeService: EmployeeService,
    private readonly employeeConverter: EmployeeConverter,
  ) {}

  @GrpcMethod('EmployeeService', 'CreateEmployee')
  @RequirePermissions(Permission.CREATE_EMPLOYEE)
  async createEmployee(
    data: CreateEmployeeRequest
  ): Promise<CreateEmployeeResponse> {
    const dto = this.employeeConverter.convertCreateEmployeeRequest(data);
    const result = await this.employeeService.createEmployee(dto);
    return this.employeeConverter.convertCreateEmployeeResponse(result);
  }

  @GrpcMethod('EmployeeService', 'GetEmployee')
  @RequirePermissions(Permission.VIEW_EMPLOYEE)
  async getEmployee(
    data: GetEmployeeRequest
  ): Promise<GetEmployeeResponse> {
    const employee = await this.employeeService.getEmployee(
      data.getEmployeeId()
    );
    return this.employeeConverter.convertGetEmployeeResponse(employee);
  }
}
```

### Converter Pattern
```typescript
@Injectable()
export class EmployeeConverter {
  convertCreateEmployeeRequest(
    request: CreateEmployeeRequest
  ): CreateEmployeeDto {
    return {
      fullName: request.getFullName(),
      email: request.getEmail(),
      phone: request.getPhone(),
      departmentId: request.getDepartmentId(),
    };
  }

  convertCreateEmployeeResponse(
    employee: Employee
  ): CreateEmployeeResponse {
    const response = new CreateEmployeeResponse();
    const employeeProto = new EmployeeProto();

    employeeProto.setId(employee._id.toString());
    employeeProto.setFullName(employee.fullName);
    employeeProto.setEmail(employee.email);

    response.setEmployee(employeeProto);
    return response;
  }
}
```

---

**Lưu ý:** Tài liệu này là living document và sẽ được cập nhật theo thời gian dựa trên feedback và best practices mới.
