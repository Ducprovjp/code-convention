# Tài liệu: Quy ước Lập trình (Coding Convention) React/TypeScript Frontend (Vite)

Tài liệu này tổng hợp các quy ước và tiêu chuẩn chung dành cho tất cả các dự án Frontend sử dụng React/TypeScript/Vite trong MMenu mono-repo (bao gồm mmenu-hrm web, mmenu-ai-agent web, và các dự án khác), được đúc kết từ vai trò của một Senior Developer và Technical Mentor.

**Áp dụng cho:** Tất cả projects sử dụng React 18 + TypeScript + Vite

**Triết lý cốt lõi:** "Code không chỉ chạy đúng mà còn phải sạch, hiệu quả, dễ bảo trì và dễ mở rộng."

**📋 Tài liệu liên quan:**
- **[Testing Convention](./react-test-convention.md)** - Quy ước chi tiết về Integration Testing với Vitest & React Testing Library

---

## 1. Triết lý chung & Chất lượng Code

* **Rõ ràng & Ngắn gọn:** Ưu tiên code rõ ràng, dễ hiểu. Nếu có thể viết ngắn gọn hơn mà vẫn giữ được sự rõ ràng thì hãy thực hiện.
* **Không tái phát minh bánh xe (DRY):** Luôn kiểm tra các components, hooks, utils đã có trước khi viết logic mới.
* **Tránh "Noise":** Chỉ commit những thay đổi thực sự cần thiết. Tránh các thay đổi về format, xuống dòng không liên quan đến mục tiêu chính của PR.
* **Ưu tiên Collection Lambda:** Sử dụng các hàm bậc cao của array (như `.map`, `.filter`, `.find`, `.reduce`, `.some`, `.every`) thay vì viết các vòng `for` đơn giản để code ngắn gọn và dễ đọc hơn.
* **Sử dụng Lodash:** Khi xử lý data, ưu tiên sử dụng lodash (`_`) cho các thao tác phổ biến để tránh lỗi null/undefined.

## 2. TypeScript Strict Mode

* **Luôn khai báo type đầy đủ:** Định nghĩa rõ ràng `type`, `interface` cho props, state, hooks và mọi biến hoặc giá trị trả về.
* **Tuyệt đối không dùng `any`** trừ khi đã có lý do được ghi chú rõ ràng trong comment.
* **TypeScript Strict Mode:** Project sử dụng strict mode với:
  - `noImplicitAny: true`
  - `strictNullChecks: true`
  - `strictFunctionTypes: true`
* **Generic Types:** Sử dụng generics cho reusable components và hooks.
* **Type Imports:** Sử dụng `import type` cho type-only imports để tối ưu bundle size.

## 3. Kiến trúc & Cấu trúc Code

* **Component Architecture:**
  - **Layout Components** (`components/layouts/`) - MainLayout, Header, SideNav
  - **Common Components** (`components/common/`) - Reusable UI components
  - **Page Components** (`pages/`) - Smart components (có thể kết nối với state management)
  - **Feature Components** (`pages/[feature]/components/`) - Components cụ thể cho từng feature

* **State Management Options:**

  **Option 1: Redux-Saga 3-Layer Pattern** (dùng cho mmenu-hrm web)
  ```
  redux/
  ├── apis/          # Layer 1: API client wrappers (gRPC hoặc REST)
  ├── saga/          # Layer 2: Side effects (generators)
  └── store/         # Layer 3: State management (slices)
  ```

  **Option 2: Other State Management** (dùng cho projects khác)
  - **Redux Toolkit với RTK Query:** Cho REST API projects
  - **Zustand:** Lightweight state management
  - **React Query:** Server state management
  - **Context API + useReducer:** Cho simple projects

* **Cấu trúc Thư mục:**
  ```
  src/
  ├── components/
  │   ├── layouts/          # MainLayout, Header, SideNav
  │   └── common/           # Reusable components
  ├── pages/                # Feature pages (lazy loaded)
  │   └── [feature]/
  │       ├── [Feature]Management.tsx
  │       └── components/   # Feature-specific components
  ├── redux/
  │   ├── store/            # Redux slices
  │   ├── saga/             # Redux sagas
  │   └── apis/             # gRPC wrappers
  ├── grpc-web-client-gen/  # Generated proto code
  ├── theme/                # MUI theming
  ├── utils/                # Utility functions
  └── i18n/                 # Translation files
  ```

* **Giới hạn độ dài:**
  - **File:** Một file không nên vượt quá 300 dòng
  - **Function/Component:** Không nên dài quá 50 dòng
  - Nếu vượt quá → refactor thành smaller components/functions

* **Sử dụng Early Return:** Giảm độ sâu của các khối `if-else` với guard clauses

* **Business Logic Placement:**
  - KHÔNG đặt business logic trong components
  - Logic phải nằm trong sagas, services, hoặc custom hooks
  - Components chỉ lo việc rendering và user interaction

## 4. Function Naming & Parameter Conventions

### 4.1. Private Function Naming

* **Private/Internal Functions PHẢI có prefix underscore (`_`):**
  ```typescript
  // ✅ Good: Private function với underscore prefix
  const _normalizeHourMinute = (hourPart: string, minutePart: string) =>
    `${hourPart.padStart(2, "0")}:${minutePart.padStart(2, "0")}`;

  const _formatNumberToHourMinute = ({ value, emptyDisplay }: { value: number; emptyDisplay: string }) => {
    // ...implementation
  };

  // ❌ Bad: Private function không có underscore prefix
  const normalizeHourMinute = (hourPart: string, minutePart: string) => {
    // ...
  };
  ```

* **Quy tắc:**
  - Nếu function KHÔNG được export ra ngoài → PHẢI thêm `_` prefix
  - Nếu function được export → KHÔNG thêm `_` prefix
  - Điều này giúp dễ dàng phân biệt public/private APIs

### 4.2. Object Parameters Pattern

* **Function với nhiều parameters (≥2) NÊN sử dụng object destructuring:**
  ```typescript
  // ✅ Good: Explicit object parameters
  const formatNumberToHourMinute = ({
    value,
    emptyDisplay,
  }: {
    value: number;
    emptyDisplay: string;
  }) => {
    if (value === 0) return emptyDisplay;
    const parsed = dayjs(value);
    return parsed.isValid() ? parsed.format("HH:mm") : emptyDisplay;
  };

  // Caller rõ ràng và dễ hiểu
  formatNumberToHourMinute({ value: timestamp, emptyDisplay: "-" });

  // ❌ Bad: Positional parameters không rõ ràng
  const formatNumberToHourMinute = (value: number, emptyDisplay: string) => {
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

* **Public/Exported functions NÊN có try-catch với fallback value:**
  ```typescript
  // ✅ Good: Function có try-catch fallback về emptyDisplay
  export function formatTimeToHourMinute(
    value: DatePickerFormat,
    emptyDisplay = "",
  ): string {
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

      const parsedValue = dayjs(value as Dayjs | Date);
      return parsedValue.isValid()
        ? parsedValue.format("HH:mm")
        : emptyDisplay;
    } catch (error) {
      console.error("Error formatting time to HH:mm:", error);
      return emptyDisplay;
    }
  }

  // ❌ Bad: Caller phải tự xử lý fallback
  formatTimeToHourMinute(value, "") || null  // KHÔNG CẦN THIẾT!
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

* **Tất cả public/exported functions PHẢI có JSDoc comments:**
  ```typescript
  /**
   * Formats various time value types into HH:mm format.
   *
   * @param {Object} params - The parameters object
   * @param {DatePickerFormat} params.value - The time value to format (can be Dayjs, Date, string, number, null, or undefined)
   * @param {string} [params.emptyDisplay=""] - The fallback string to return if value is invalid or cannot be formatted
   * @returns {string} Formatted time string in HH:mm format, or emptyDisplay if formatting fails
   *
   * @example
   * // Format timestamp
   * formatTimeToHourMinute({ value: 1609459200000, emptyDisplay: "-" }) // "10:00"
   *
   * @example
   * // Handle null/invalid values
   * formatTimeToHourMinute({ value: null, emptyDisplay: "-" }) // "-"
   */
  export function formatTimeToHourMinute({
    value,
    emptyDisplay = "",
  }: {
    value: DatePickerFormat;
    emptyDisplay?: string;
  }): string {
    // ...implementation
  }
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
  ```typescript
  // ❌ Bad: Comment quá chung chung, không có ví dụ
  /**
   * Format time
   */
  export function formatTimeToHourMinute(value: any): string {
    // ...
  }
  ```

* **Ví dụ GOOD - Đầy đủ thông tin:**
  ```typescript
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
  export function calculateWorkingHours({ totalMinutes, breakMinutes }: {
    totalMinutes: number;
    breakMinutes: number;
  }): number {
    return Math.round((totalMinutes - breakMinutes) / 60 * 100) / 100;
  }
  ```

### 4.5. Unit Testing Requirements

* **Tất cả utility functions PHẢI có unit tests:**
  - Test file đặt cùng thư mục với source file
  - Tên file: `[filename].test.ts` hoặc `[filename].spec.ts`
  - Coverage: **Minimum 90%** cho utility functions

* **Test PHẢI cover các boundary cases sau:**

  **1. Null/Undefined**
  ```typescript
  describe('formatTimeToHourMinute', () => {
    it('should return emptyDisplay for null value', () => {
      expect(formatTimeToHourMinute({ value: null, emptyDisplay: '-' })).toBe('-');
    });

    it('should return emptyDisplay for undefined value', () => {
      expect(formatTimeToHourMinute({ value: undefined, emptyDisplay: '-' })).toBe('-');
    });
  });
  ```

  **2. Empty Values**
  ```typescript
  it('should return emptyDisplay for empty string', () => {
    expect(formatTimeToHourMinute({ value: '', emptyDisplay: '-' })).toBe('-');
  });

  it('should return emptyDisplay for whitespace-only string', () => {
    expect(formatTimeToHourMinute({ value: '   ', emptyDisplay: '-' })).toBe('-');
  });
  ```

  **3. Extreme Numbers**
  ```typescript
  it('should handle zero', () => {
    expect(formatTimeToHourMinute({ value: 0, emptyDisplay: '-' })).toBe('-');
  });

  it('should handle negative numbers', () => {
    expect(formatTimeToHourMinute({ value: -1000 })).toBeDefined();
  });

  it('should handle very large numbers', () => {
    expect(formatTimeToHourMinute({ value: Number.MAX_SAFE_INTEGER })).toBeDefined();
  });
  ```

  **4. Invalid Input**
  ```typescript
  it('should not throw on invalid input', () => {
    expect(() => formatTimeToHourMinute({ value: 'invalid' })).not.toThrow();
  });

  it('should handle unexpected types gracefully', () => {
    expect(() => formatTimeToHourMinute({ value: {} as any })).not.toThrow();
  });
  ```

  **5. Exception Handling**
  ```typescript
  it('should handle and log errors gracefully', () => {
    const consoleErrorSpy = vi.spyOn(console, 'error').mockImplementation(() => {});

    const result = formatTimeToHourMinute({
      value: problematicValue,
      emptyDisplay: 'fallback'
    });

    expect(result).toBe('fallback');
    expect(consoleErrorSpy).toHaveBeenCalled();
    consoleErrorSpy.mockRestore();
  });
  ```

* **Test Structure Best Practices:**
  - Sử dụng `describe` để group related tests
  - Sử dụng `it` với descriptive names
  - Mỗi test chỉ test một behavior
  - Sử dụng `beforeEach` / `afterEach` để setup/cleanup
  - Mock external dependencies (API calls, localStorage, etc.)

* **Coverage Requirements:**
  - **Utils functions**: 100% coverage (lines, branches, functions)
  - **Business logic**: Minimum 90% coverage
  - **Components**: Minimum 80% coverage
  - **Generated code** (proto, etc.): Không yêu cầu coverage

* **Running Tests:**
  ```bash
  npm test              # Run all tests
  npm run test:watch    # Run tests in watch mode
  npm run test:coverage # Generate coverage report
  npm run test:ui       # Open Vitest UI
  ```

## 5. API Communication

### 5.1. gRPC-Web Communication (Cho gRPC Projects)

**Áp dụng cho:** Projects sử dụng gRPC-Web (như mmenu-hrm web)

* **Proto-First Design:**
  - Tất cả API contracts được định nghĩa trong proto files
  - Proto files được generate vào `src/grpc-web-client-gen/serving/`
  - Generated code includes:
    - Message classes trong `/models/` (e.g., `employee_pb.ts`)
    - Service clients trong `/services/` (e.g., `Employee_serviceServiceClientPb.ts`)

* **Proto Workflow:**
  1. Backend team updates proto files
  2. Run `npm run gen-proto` ở frontend để generate TypeScript code
  3. Commit generated files
  4. Update Redux actions, sagas, và slices nếu cần

* **Proto Versioning:**
  - KHÔNG đổi số thứ tự field trong proto
  - Nếu cần bỏ field cũ: đánh dấu deprecated, thêm field mới

* **gRPC Client Pattern:**
  ```typescript
  // 1. Import generated classes
  import { CreateEmployeeRequest } from '@/grpc-web-client-gen/serving/models/employee_pb';
  import { grpcEmployeeClient } from '@/redux/apis/grpc-connection';

  // 2. Create request
  const request = new CreateEmployeeRequest();
  request.setEmail('test@example.com');
  request.setFullName('Test User');

  // 3. Call via client
  const response = await grpcEmployeeClient().createEmployee(request, null);
  ```

* **Authentication Interceptors:**
  - `authUnaryInterceptor` - Inject Bearer token cho unary calls
  - `authStreamInterceptor` - Inject Bearer token cho streaming calls
  - Metadata: `authorization: Bearer ${token}`, `x-app-id: [your-app-id]`

### 5.2. REST API Communication (Cho REST Projects)

**Áp dụng cho:** Projects sử dụng REST API (như mmenu-ai-agent web)

* **HTTP Client:**
  - Sử dụng `axios` hoặc `fetch` wrapper
  - Centralized API client configuration
  - Request/response interceptors cho authentication

* **API Client Pattern:**
  ```typescript
  // api/client.ts
  import axios from 'axios';

  const apiClient = axios.create({
    baseURL: import.meta.env.VITE_API_URL,
    timeout: 10000,
  });

  // Request interceptor
  apiClient.interceptors.request.use((config) => {
    const token = localStorage.getItem('token');
    if (token) {
      config.headers.Authorization = `Bearer ${token}`;
    }
    return config;
  });

  // Response interceptor
  apiClient.interceptors.response.use(
    (response) => response,
    (error) => {
      // Handle errors globally
      return Promise.reject(error);
    }
  );

  export default apiClient;
  ```

* **Type-Safe API Calls:**
  - Define request/response types
  - Use generics cho reusable API functions
  - Consider using OpenAPI/Swagger codegen nếu có spec

## 6. Redux-Saga Pattern (Cho Redux-Saga Projects)

**Áp dụng cho:** Projects sử dụng Redux-Saga (như mmenu-hrm web)

**Note:** Nếu project sử dụng state management khác (RTK Query, React Query, Zustand), follow patterns của library đó thay vì Redux-Saga pattern này.

### Layer 1: Action (API Wrapper)
```typescript
// redux/apis/employeeAction.ts
import { grpcEmployeeClient } from './grpc-connection';
import { GetEmployeesRequest, GetEmployeesResponse } from '@/grpc-web-client-gen/serving/models/employee_pb';

export const getEmployeesApi = async (
  request: GetEmployeesRequest
): Promise<GetEmployeesResponse> => {
  return grpcEmployeeClient().getEmployees(request, null);
};

export const createEmployeeApi = async (
  request: CreateEmployeeRequest
): Promise<CreateEmployeeResponse> => {
  return grpcEmployeeClient().createEmployee(request, null);
};
```

### Layer 2: Saga (Side Effects)
```typescript
// redux/saga/employeeSaga.ts
import { call, put, takeLatest } from 'redux-saga/effects';
import { PayloadAction } from '@reduxjs/toolkit';
import { getEmployeesApi } from '@/redux/apis/employeeAction';
import {
  getAllEmployeeRequest,
  getAllEmployeeSuccess,
  createEmployeeRequest,
  createEmployeeSuccess,
} from '@/redux/store/employeeSlice';
import { toastError, toastSuccess } from '@/utils/toast';

function* getAllEmployee(action: PayloadAction<GetEmployeesRequest>) {
  try {
    const response: GetEmployeesResponse = yield call(
      getEmployeesApi,
      action.payload
    );
    yield put(getAllEmployeeSuccess(response));
  } catch (error) {
    toastError(error);
  }
}

function* createEmployee(action: PayloadAction<CreateEmployeeRequest>) {
  try {
    const response: CreateEmployeeResponse = yield call(
      createEmployeeApi,
      action.payload
    );
    yield put(createEmployeeSuccess(response));
    toastSuccess('Employee created successfully');
  } catch (error) {
    toastError(error);
  }
}

export function* employeeSaga() {
  yield takeLatest(getAllEmployeeRequest.type, getAllEmployee);
  yield takeLatest(createEmployeeRequest.type, createEmployee);
}
```

### Layer 3: Reducer (State Management)
```typescript
// redux/store/employeeSlice.ts
import { createSlice, PayloadAction } from '@reduxjs/toolkit';
import { Employee, PaginationResponse } from '@/grpc-web-client-gen/serving/models/employee_pb';

interface EmployeeState {
  isLoading: boolean;
  employees: Employee[];
  employee: Employee | null;
  paginationEmployee: PaginationResponse | null;
}

const initialState: EmployeeState = {
  isLoading: false,
  employees: [],
  employee: null,
  paginationEmployee: null,
};

const employeeSlice = createSlice({
  name: 'employee',
  initialState,
  reducers: {
    getAllEmployeeRequest: (state, action: PayloadAction<GetEmployeesRequest>) => {
      state.isLoading = true;
    },
    getAllEmployeeSuccess: (state, action: PayloadAction<GetEmployeesResponse>) => {
      state.isLoading = false;
      state.employees = action.payload.getEmployeesList();
      state.paginationEmployee = action.payload.getPagination();
    },
    createEmployeeRequest: (state, action: PayloadAction<CreateEmployeeRequest>) => {
      state.isLoading = true;
    },
    createEmployeeSuccess: (state, action: PayloadAction<CreateEmployeeResponse>) => {
      state.isLoading = false;
      state.employee = action.payload.getEmployee();
    },
  },
});

export const {
  getAllEmployeeRequest,
  getAllEmployeeSuccess,
  createEmployeeRequest,
  createEmployeeSuccess,
} = employeeSlice.actions;

export default employeeSlice.reducer;
```

### 6.1. Business Logic Separation - UI vs Saga Layer

**NGUYÊN TẮC QUAN TRỌNG:** Business logic PHẢI nằm trong Saga layer, KHÔNG ĐƯỢC để trong UI components.

#### ❌ Anti-Pattern: Business Logic trong UI Component

```typescript
// BAD: Logic xử lý overtime nằm trong component
const TimeSheetEditDialog: React.FC = () => {
  const handleToggleOvertime = (enabled: boolean) => {
    setIsOvertimeEnabled(enabled);

    if (enabled) {
      // ❌ BAD: Convert time logic trong UI
      const checkInTime = request.getNewCheckIn() || attendance.getCheckInTime();
      const checkOutTime = request.getNewCheckOut() || attendance.getCheckOutTime();

      // ❌ BAD: Dayjs manipulation trong UI
      const checkInEpoch = dayjs(
        `${attendance.getDate()} ${checkInTime}`,
        "YYYY-MM-DD HH:mm:ss"
      ).valueOf();

      const checkOutEpoch = dayjs(
        `${attendance.getDate()} ${checkOutTime}`,
        "YYYY-MM-DD HH:mm:ss"
      ).valueOf();

      // ❌ BAD: Tạo request object trong UI
      const previewRequest = new GetOverTimePreviewRequest()
        .setCompanyId(attendance.getCompanyId())
        .setEmployeeId(attendance.getEmployeeId())
        .setDate(attendance.getDate())
        .setStartTime(checkInEpoch)
        .setEndTime(checkOutEpoch)
        .setBreakTimeRecordListList(attendance.getBreakTimeRecordListList());

      dispatch(getOverTimePreviewRequest(previewRequest));
    } else {
      // ❌ BAD: Loop xóa records trong UI
      const currentRecords = attendance.getOtRecordListList();
      for (let i = currentRecords.length - 1; i >= 0; i -= 1) {
        dispatch(deleteOverTimeRecord(i));
      }
    }
  };

  return <OvertimeSection onToggleOvertime={handleToggleOvertime} />;
};
```

**Vấn đề:**
- 🚫 Business logic lộn xộn trong UI component
- 🚫 Component khó test
- 🚫 Logic bị duplicate giữa các components
- 🚫 Khó maintain khi logic thay đổi
- 🚫 Không tuân theo separation of concerns

#### ✅ Best Practice: Business Logic trong Saga Layer

**Step 1: UI Component - Chỉ dispatch action**

```typescript
// GOOD: Component chỉ lo UI và dispatch action
const TimeSheetEditDialog: React.FC = () => {
  const handleToggleOvertime = (enabled: boolean) => {
    setIsOvertimeEnabled(enabled);

    // ✅ GOOD: Chỉ dispatch action, không có business logic
    dispatch(
      toggleAttendanceOvertimeRequest({
        enabled,
        attendanceData: attendance,
        isEditDialog: true,
      })
    );
  };

  return <OvertimeSection onToggleOvertime={handleToggleOvertime} />;
};
```

**Step 2: Slice - Define action với clear typing**

```typescript
// redux/store/timesheetSlice.ts
// GOOD: Action với descriptive name và documented parameters
toggleAttendanceOvertimeRequest: (
  state,
  action: PayloadAction<{
    enabled: boolean;
    attendanceData: Attendance;
    isEditDialog?: boolean; // true: lấy time từ request với fallback, false: lấy trực tiếp từ attendance
  }>,
) => {
  state.isLoading = true;
},
```

**Step 3: Saga - Business logic được handle ở đây**

```typescript
// redux/saga/timeSheetSaga.ts
/**
 * Saga xử lý bật/tắt overtime cho attendance record
 *
 * Khi BẬT overtime:
 * - Lấy thời gian check-in/check-out từ request hoặc attendance (tùy dialog)
 * - Convert thời gian từ format "HH:mm:ss" sang epoch timestamp (milliseconds)
 * - Tạo GetOverTimePreviewRequest với thông tin attendance và break time records
 * - Gọi API preview để backend tính toán OT records tự động
 *
 * Khi TẮT overtime:
 * - Xóa tất cả OT records hiện tại (loop từ cuối về đầu để tránh index shift)
 * - Dừng loading ngay sau khi xóa xong
 */
function* toggleAttendanceOvertime(
  action: PayloadAction<{
    enabled: boolean;
    attendanceData: Attendance;
    isEditDialog?: boolean;
  }>,
) {
  try {
    const { enabled, attendanceData, isEditDialog } = action.payload;

    if (enabled) {
      // Lấy thời gian check-in/check-out tùy theo dialog nào gọi
      let checkInTime: string;
      let checkOutTime: string;

      if (isEditDialog) {
        // TimeSheetEditDialog: lấy từ requestAttendanceChangeRequest với fallback về attendance
        // Vì user có thể đã edit thời gian trong request nhưng chưa submit
        const request: RequestAttendanceChangeRequest = yield select(
          (state: RootState) => state.timesheet.requestAttendanceChangeRequest,
        );
        checkInTime = request.getNewCheckIn() || attendanceData.getCheckInTime();
        checkOutTime = request.getNewCheckOut() || attendanceData.getCheckOutTime();
      } else {
        // TimesheetUpdateRequestDialog: lấy trực tiếp từ attendanceData (đã là request object)
        checkInTime = attendanceData.getCheckInTime();
        checkOutTime = attendanceData.getCheckOutTime();
      }

      // Convert thời gian từ string "HH:mm:ss" sang epoch timestamp (milliseconds)
      // Backend cần epoch để tính toán OT dựa trên work shift rules
      const checkInEpoch = dayjs(
        `${attendanceData.getDate()} ${checkInTime}`,
        "YYYY-MM-DD HH:mm:ss",
      ).valueOf();

      const checkOutEpoch = dayjs(
        `${attendanceData.getDate()} ${checkOutTime}`,
        "YYYY-MM-DD HH:mm:ss",
      ).valueOf();

      // Tạo request preview OT với đầy đủ thông tin attendance và break times
      // Backend sẽ tự động tính OT records dựa trên work shift và company policies
      const previewRequest = new GetOTPreviewRequest()
        .setCompanyId(attendanceData.getCompanyId())
        .setEmployeeId(attendanceData.getEmployeeId())
        .setDate(attendanceData.getDate())
        .setStartTime(checkInEpoch)
        .setEndTime(checkOutEpoch)
        .setBreakTimeRecordListList(attendanceData.getBreakTimeRecordListList());

      // Gọi API preview - kết quả sẽ được xử lý bởi getOverTimePreviewSuccess reducer
      yield put(getOverTimePreviewRequest(previewRequest));
    } else {
      // Khi tắt overtime: xóa tất cả OT records hiện có
      // Loop ngược từ cuối về đầu để tránh lỗi index shift khi xóa
      const currentRecords = attendanceData.getOtRecordListList();
      for (let i = currentRecords.length - 1; i >= 0; i -= 1) {
        yield put(deleteOverTimeRecord(i));
      }
    }

    // Khi tắt OT: dừng loading ngay
    // Khi bật OT: loading sẽ được dừng bởi getOverTimePreviewSuccess
    if (!enabled) {
      yield put(cancelTimesheetLoading());
    }
  } catch (error) {
    toastError(error);
    yield put(cancelTimesheetLoading());
  }
}

// Watcher saga
export function* timesheetSaga() {
  yield takeLatest(toggleAttendanceOvertimeRequest.type, toggleAttendanceOvertime);
}
```

#### Benefits của Pattern này:

1. **✅ Separation of Concerns:**
   - UI component: Rendering + user interaction
   - Saga: Business logic + API calls
   - Reducer: State management

2. **✅ Testability:**
   - UI tests: Chỉ test rendering và event handlers
   - Saga tests: Test business logic riêng biệt
   - Không cần mock phức tạp

3. **✅ Code Reusability:**
   - Logic chỉ viết một lần trong saga
   - Multiple components có thể dispatch cùng action
   - Không bị duplicate logic

4. **✅ Maintainability:**
   - Logic thay đổi chỉ cần sửa ở saga
   - UI components không bị ảnh hưởng
   - Dễ dàng add/modify business rules

### 6.2. Naming Conventions cho Actions & Sagas

**NGUYÊN TẮC:** Tên action và saga function PHẢI cụ thể, tránh chung chung.

#### ❌ BAD - Tên chung chung:

```typescript
// ❌ BAD: "toggleOvertime" - Overtime của CÁI GÌ?
toggleOvertimeRequest: (state, action) => { ... }

// ❌ BAD: "confirmApproval" - Approval CHO CÁI GÌ?
confirmApprovalRequest: (state, action) => { ... }

// ❌ BAD: Không biết function này làm gì cho context nào
function* toggleOvertime(action) { ... }
function* confirmApproval(action) { ... }
```

**Vấn đề:**
- Không rõ context (overtime/approval của feature nào?)
- Khó search trong codebase lớn
- Dễ conflict với actions khác
- Người đọc code phải đoán ý nghĩa

#### ✅ GOOD - Tên cụ thể với context:

```typescript
// ✅ GOOD: Rõ ràng đây là toggle overtime CHO ATTENDANCE
toggleAttendanceOvertimeRequest: (state, action) => { ... }

// ✅ GOOD: Rõ ràng đây là confirm approval CHO ATTENDANCE CHANGE REQUEST
confirmAttendanceChangeApprovalRequest: (state, action) => { ... }

// ✅ GOOD: Saga function names match với action names
function* toggleAttendanceOvertime(action) { ... }
function* confirmAttendanceChangeApproval(action) { ... }
```

**Quy tắc đặt tên:**

1. **Action Names:**
   - Format: `<verb><Context><Feature>Request`
   - Examples:
     - `toggleAttendanceOvertimeRequest` - Toggle overtime cho attendance
     - `confirmAttendanceChangeApprovalRequest` - Confirm approval cho attendance change
     - `calculateEmployeePayrollRequest` - Calculate payroll cho employee

2. **Saga Function Names:**
   - Format: `<verb><Context><Feature>` (không có "Request" suffix)
   - Examples:
     - `toggleAttendanceOvertime`
     - `confirmAttendanceChangeApproval`
     - `calculateEmployeePayroll`

3. **Context là BẮT BUỘC:**
   - PHẢI có context để phân biệt giữa các features
   - Context giúp code self-documenting
   - Dễ dàng filter/search trong IDE

### 6.3. Refactoring Checklist - Moving Logic từ UI sang Saga

Khi phát hiện business logic trong UI component, follow checklist này:

**Step 1: Identify Business Logic trong UI**
- [ ] Time/date conversions (dayjs, moment)
- [ ] Object creation/manipulation (new Request(), setters)
- [ ] Loops xử lý data (for, while, forEach)
- [ ] Conditional logic phức tạp (if/else với nhiều branches)
- [ ] API request preparation

**Step 2: Create New Action trong Slice**
- [ ] Đặt tên action cụ thể với context (e.g., `toggleAttendanceOvertimeRequest`)
- [ ] Define clear PayloadAction type với documented parameters
- [ ] Add comment tiếng Việt giải thích action làm gì
- [ ] Set `state.isLoading = true` nếu cần

**Step 3: Move Logic sang Saga**
- [ ] Create saga function với tên match action (không có "Request" suffix)
- [ ] Add JSDoc tiếng Việt với flow xử lý
- [ ] Copy business logic từ UI vào saga
- [ ] Add inline comments tiếng Việt giải thích WHY
- [ ] Add try-catch với toastError
- [ ] Add watcher trong main saga với takeLatest

**Step 4: Simplify UI Component**
- [ ] Xóa business logic code
- [ ] Chỉ giữ lại dispatch action
- [ ] Add comment ngắn gọn về action được dispatch
- [ ] Xóa unused imports (dayjs, request classes, etc.)
- [ ] Keep local UI state (isOpen, selected, etc.)

**Step 5: Test & Verify**
- [ ] Run lint: `npm run lint`
- [ ] Run tests: `npm test`
- [ ] Manual test: Verify behavior giống hệt như trước
- [ ] Check console: Không có errors
- [ ] Performance: Không có regression

**Step 6: Code Review**
- [ ] Tự review diff trước khi commit
- [ ] Verify ZERO logic changes (chỉ move code)
- [ ] Naming conventions đúng
- [ ] Comments đầy đủ bằng tiếng Việt
- [ ] No duplicate code

### 6.4. Real-World Example - Complete Refactor

**Commit Reference:**
- Initial refactor: `e0a0425ca0` - Move logic từ UI sang saga
- Naming improvement: `909d6287fb` - Improve naming và comments

**Files Changed:**
1. `timesheetSlice.ts` - Add actions
2. `timeSheetSaga.ts` - Add saga handlers
3. `TimeSheetEditDialog.tsx` - Simplify UI
4. `TimesheetUpdateRequestDialog.tsx` - Simplify UI
5. `TimesheetApprovalRequestHistoryDialog.tsx` - Simplify UI

**Results:**
- ✅ 185 insertions, 92 deletions (net: +93 lines cho better structure)
- ✅ Eliminated code duplication giữa 2 dialogs
- ✅ All tests passing (44/44)
- ✅ Zero logic changes
- ✅ Better separation of concerns
- ✅ Easier to maintain and test

## 7. JSDoc & Comments Standards

**NGUYÊN TẮC:** Code PHẢI có documentation bằng tiếng Việt để team dễ hiểu và maintain.

### 7.1. JSDoc cho Saga Functions

**NGUYÊN TẮC:** Mọi saga function PHẢI có JSDoc comments đầy đủ giải thích flow xử lý.

#### ✅ GOOD - JSDoc đầy đủ với Vietnamese:

```typescript
/**
 * Saga xử lý xác nhận phê duyệt/từ chối attendance change request
 *
 * Flow xử lý:
 * 1. Nhận selectedStatus từ dropdown (APPROVED hoặc REJECTED)
 * 2. So sánh selectedStatus với ATTENDANCE_CHANGE_STATUS_APPROVED để xác định approve/reject
 * 3. Gọi approvalAttendanceChangeRequest với:
 *    - approve: true nếu APPROVED, false nếu REJECTED
 *    - rejectionReason: trống nếu approve, có giá trị nếu reject
 *    - workDays: số ngày công đã được resolve (cho employee tính lương theo ngày công)
 *    - callback: đóng dialog sau khi xử lý xong
 *
 * Được gọi từ: TimesheetApprovalRequestHistoryDialog khi user click Confirm
 */
function* confirmAttendanceChangeApproval(action: PayloadAction<...>) {
  // Implementation
}
```

**JSDoc PHẢI bao gồm:**

1. **Mô tả tổng quan** - Saga này làm GÌ?
2. **Flow xử lý** - Các bước thực hiện (numbered list)
3. **Input/Output** - Parameters và return values
4. **Context** - Được gọi từ đâu, khi nào?
5. **Side effects** - Gọi APIs nào, dispatch actions nào

### 7.2. Inline Comments - Giải thích WHY, không phải WHAT

**NGUYÊN TẮC:** Comments phải giải thích lý do (WHY) và context, không phải mô tả lại code (WHAT).

#### ✅ GOOD - Inline Comments bằng Vietnamese:

```typescript
function* toggleAttendanceOvertime(action) {
  const { enabled, attendanceData, isEditDialog } = action.payload;

  if (enabled) {
    // Lấy thời gian check-in/check-out tùy theo dialog nào gọi
    let checkInTime: string;
    let checkOutTime: string;

    if (isEditDialog) {
      // TimeSheetEditDialog: lấy từ requestAttendanceChangeRequest với fallback về attendance
      // Vì user có thể đã edit thời gian trong request nhưng chưa submit
      const request = yield select(...);
      checkInTime = request.getNewCheckIn() || attendanceData.getCheckInTime();
    } else {
      // TimesheetUpdateRequestDialog: lấy trực tiếp từ attendanceData (đã là request object)
      checkInTime = attendanceData.getCheckInTime();
    }

    // Convert thời gian từ string "HH:mm:ss" sang epoch timestamp (milliseconds)
    // Backend cần epoch để tính toán OT dựa trên work shift rules
    const checkInEpoch = dayjs(...).valueOf();

    // Tạo request preview OT với đầy đủ thông tin attendance và break times
    // Backend sẽ tự động tính OT records dựa trên work shift và company policies
    const previewRequest = new GetOTPreviewRequest()...;

    // Gọi API preview - kết quả sẽ được xử lý bởi getOverTimePreviewSuccess reducer
    yield put(getOverTimePreviewRequest(previewRequest));
  } else {
    // Khi tắt overtime: xóa tất cả OT records hiện có
    // Loop ngược từ cuối về đầu để tránh lỗi index shift khi xóa
    const currentRecords = attendanceData.getOtRecordListList();
    for (let i = currentRecords.length - 1; i >= 0; i -= 1) {
      yield put(deleteOverTimeRecord(i));
    }
  }
}
```

### 7.3. Comment Quality Rules

**Quy tắc viết comments:**

1. **Giải thích WHY, không phải WHAT:**
   - ❌ BAD: `// Loop through records` (đã thấy code rồi)
   - ✅ GOOD: `// Loop ngược từ cuối về đầu để tránh lỗi index shift khi xóa`

2. **Giải thích business context:**
   - ❌ BAD: `// Get check in time`
   - ✅ GOOD: `// Vì user có thể đã edit thời gian trong request nhưng chưa submit`

3. **Giải thích technical decisions:**
   - ❌ BAD: `// Convert to epoch`
   - ✅ GOOD: `// Backend cần epoch để tính toán OT dựa trên work shift rules`

4. **Giải thích side effects:**
   - ❌ BAD: `// Call API`
   - ✅ GOOD: `// Gọi API preview - kết quả sẽ được xử lý bởi getOverTimePreviewSuccess reducer`

5. **Giải thích edge cases:**
   - ❌ BAD: `// Check status`
   - ✅ GOOD: `// Nếu status = REJECTED thì phải có rejectionReason, nếu không frontend sẽ block submit`

### 7.4. When NOT to Comment

**KHÔNG cần comments cho:**

1. **Self-documenting code:**
   ```typescript
   // ❌ KHÔNG CẦN: code đã rõ ràng
   // Get employee name
   const name = employee.getName();

   // ✅ CẦN: giải thích business logic
   // Fallback về attendance name vì request có thể chưa có employee name
   const name = request.getName() || attendance.getEmployeeName();
   ```

2. **Obvious operations:**
   ```typescript
   // ❌ KHÔNG CẦN
   // Set loading to true
   state.isLoading = true;

   // ✅ CẦN: giải thích tại sao
   // Set loading để UI hiển thị spinner trong khi gọi API preview
   state.isLoading = true;
   ```

3. **Type definitions:**
   ```typescript
   // ❌ KHÔNG CẦN: TypeScript type đã self-documenting
   // Employee ID is a string
   employeeId: string;

   // ✅ CẦN: giải thích format hoặc constraint
   employeeId: string; // Format: "EMP-YYYYMMDD-XXX" (e.g., "EMP-20250115-001")
   ```

### 7.5. JSDoc cho Complex Types

**Khi cần document complex types hoặc interfaces:**

```typescript
/**
 * Payload cho action toggle attendance overtime
 *
 * @property {boolean} enabled - Bật (true) hoặc tắt (false) overtime
 * @property {Attendance} attendanceData - Attendance record đang được edit
 * @property {boolean} [isEditDialog] - Optional: true nếu gọi từ TimeSheetEditDialog,
 *                                       false nếu gọi từ TimesheetUpdateRequestDialog.
 *                                       Quyết định cách lấy check-in/check-out time:
 *                                       - true: lấy từ requestAttendanceChangeRequest với fallback
 *                                       - false: lấy trực tiếp từ attendanceData
 */
interface ToggleAttendanceOvertimePayload {
  enabled: boolean;
  attendanceData: Attendance;
  isEditDialog?: boolean;
}
```

## 8. Component Patterns

### Page Component Pattern
```typescript
// pages/employees/EmployeeManagement.tsx
import React, { useEffect } from 'react';
import { useAppDispatch, useAppSelector } from '@/redux/hooks';
import { getAllEmployeeRequest } from '@/redux/store/employeeSlice';
import { DashboardContent } from '@/components/layouts/DashboardContent';
import { EmployeeTable } from './components/EmployeeTable';

const EmployeeManagement: React.FC = () => {
  const dispatch = useAppDispatch();
  const { employees, isLoading } = useAppSelector((state) => state.employee);

  useEffect(() => {
    const request = new GetEmployeesRequest();
    request.setPage(1);
    request.setLimit(10);
    dispatch(getAllEmployeeRequest(request));
  }, [dispatch]);

  return (
    <DashboardContent>
      <EmployeeTable data={employees} loading={isLoading} />
    </DashboardContent>
  );
};

export default EmployeeManagement;
```

### Dialog Pattern
```typescript
const [open, setOpen] = useState(false);
const popupState = { open, setOpen };

<DialogCommon popupState={popupState} title="Create Employee">
  <EmployeeForm onSubmit={handleSubmit} />
</DialogCommon>
```

### Common Components Usage
- `DatePickerCommon` - Date selection
- `TimePickerCommon` - Time selection
- `DateRangerPicker` - Date range
- `Input` - Text input wrapper
- `SwitchCommon` - Toggle
- `ColorPickerDialog` - Color selection
- `DialogCommon` - Generic dialog

## 8. Component Refactoring Guidelines

### **QUAN TRỌNG: Luôn Tránh Code Trùng Lặp**

Khi viết components, đặc biệt là UI components với patterns tương tự, **LUÔN LUÔN** tạo reusable components thay vì duplicate code.

### ❌ Anti-Pattern: Long Repetitive Components
```typescript
// BAD: 1600+ lines với code lặp đi lặp lại
const SideNav = () => {
  return (
    <>
      <StyledListItemButton sx={{ /* 50 lines of styles */ }}>...</StyledListItemButton>
      <StyledListItemButton sx={{ /* same 50 lines */ }}>...</StyledListItemButton>
      <StyledListItemButton sx={{ /* same 50 lines */ }}>...</StyledListItemButton>
      // ... lặp lại 20 lần
    </>
  );
};
```

### ✅ Best Practice: Extract Reusable Components

#### 1. Tách Styled Components
```typescript
// components/layouts/NavMenuStyles.tsx
export const StyledListItemButton = styled(ListItemButton)<{ open?: boolean }>(
  ({ theme, open }) => ({
    minHeight: 48,
    justifyContent: open ? 'initial' : 'center',
    px: 2.5,
    // ... shared styles
  })
);

export const StyledListItemText = styled(ListItemText)(({ theme }) => ({
  // ... shared styles
}));
```

#### 2. Tạo Reusable Building Blocks
```typescript
// components/layouts/NavMenuItems.tsx
interface NavMenuItemProps {
  icon: React.ReactNode;
  label: string;
  path: string;
  open: boolean;
  isActive: boolean;
  onClick: () => void;
}

export const NavMenuItem: React.FC<NavMenuItemProps> = ({
  icon,
  label,
  path,
  open,
  isActive,
  onClick,
}) => {
  return (
    <ListItem disablePadding>
      <StyledListItemButton open={open} selected={isActive} onClick={onClick}>
        <StyledListItemIcon open={open}>{icon}</StyledListItemIcon>
        {open && <StyledListItemText primary={label} />}
      </StyledListItemButton>
    </ListItem>
  );
};
```

#### 3. Sử dụng Composition cho Complex Patterns
```typescript
// Cho menu items có submenus
export const NavMenuWithSubmenu: React.FC<NavMenuWithSubmenuProps> = ({
  icon,
  label,
  menuKey,
  open,
  isExpanded,
  children,
  ...props
}) => {
  return (
    <>
      <ListItem disablePadding>
        <StyledListItemButton {...props}>
          <StyledListItemIcon open={open}>{icon}</StyledListItemIcon>
          {open && (
            <>
              <StyledListItemText primary={label} />
              <ExpandIcon isExpanded={isExpanded} />
            </>
          )}
        </StyledListItemButton>
      </ListItem>
      <Collapse in={isExpanded}>
        <List>{children}</List>
      </Collapse>
    </>
  );
};
```

#### 4. Clean Main Component
```typescript
// components/layouts/SideNav.tsx (từ 1600 lines → 370 lines)
const SideNav: React.FC<SideNavProps> = (props) => {
  return (
    <List>
      <NavMenuItem
        icon={<PeopleIcon />}
        label={t("employeeManagement")}
        path="/"
        open={open}
        isActive={isPathActive("/")}
        onClick={() => onNavigation("/")}
      />

      <NavMenuWithSubmenu
        icon={<EventIcon />}
        label={t("timesheet")}
        menuKey="timesheet"
        open={open}
        isExpanded={expandedSubmenu === "timesheet"}
        onToggle={() => onSubmenuToggle("timesheet")}
      >
        <NavSubmenuItem
          label={t("timesheetList")}
          abbreviation="TSL"
          path="/timesheet/timesheetList"
          open={open}
          isActive={isPathActive("/timesheet/timesheetList")}
          onClick={() => onNavigation("/timesheet/timesheetList")}
        />
      </NavMenuWithSubmenu>
    </List>
  );
};
```

### Refactoring Checklist

1. ✅ **Identify patterns**: Tìm repeated JSX structures hoặc styling
2. ✅ **Extract styled components**: Tách common styles ra separate files
3. ✅ **Create component building blocks**: Tạo small, focused components
4. ✅ **Use composition**: Kết hợp small components cho complex patterns
5. ✅ **Add TypeScript interfaces**: Define clear prop types
6. ✅ **Test thoroughly**: Đảm bảo refactored code behaves identically
7. ✅ **Document patterns**: Add comments cho complex compositions

### Benefits
- 📉 **Reduced code size**: 70-80% reduction in lines of code
- 🔧 **Easier maintenance**: Change once, apply everywhere
- 🚀 **Faster development**: Add new items in seconds
- 🐛 **Fewer bugs**: Single source of truth
- 📖 **Better readability**: Declarative, self-documenting code
- ♻️ **Reusability**: Components có thể dùng ở nhiều nơi

## 9. UI Library Integration

### 9.1. Material-UI (MUI) Integration

**Áp dụng cho:** Projects sử dụng Material-UI (như mmenu-hrm web)

* **MUI v5 với CSS Variables**
* **Custom Theme Provider** với light/dark mode support

* **Theme Configuration:**
  - `theme/core/palette.ts` - Color definitions
  - `theme/core/typography.ts` - Font styles
  - `theme/core/components.tsx` - Component overrides

* **Best Practices:**
  - Sử dụng MUI components thay vì tự build từ đầu
  - Custom components wrap MUI để add app-specific logic
  - Use theme spacing: `theme.spacing(2)` thay vì hardcoded pixels
  - Responsive design với `useMediaQuery` hook

### 9.2. Other UI Libraries

**Áp dụng cho:** Projects sử dụng UI libraries khác

* **Common Options:**
  - **Ant Design:** Enterprise-level UI library
  - **Chakra UI:** Simple, modular component library
  - **Tailwind CSS + Headless UI:** Utility-first CSS
  - **Custom Design System:** Project-specific components

* **General Principles:**
  - Consistent component usage throughout the app
  - Theme configuration cho branding
  - Responsive design support
  - Accessibility compliance (WCAG 2.1)

* **Theme Example:**
  ```typescript
  import { createTheme, ThemeProvider } from '@mui/material/styles';

  const theme = createTheme({
    palette: {
      mode: 'light',
      primary: {
        main: '#1976d2',
      },
      secondary: {
        main: '#dc004e',
      },
    },
    typography: {
      fontFamily: '"Roboto", "Helvetica", "Arial", sans-serif',
    },
  });

  <ThemeProvider theme={theme}>
    <App />
  </ThemeProvider>
  ```

## 10. Internationalization (i18n)

* **Supported Languages:** English (en), Vietnamese (vi), Japanese (ja)

* **Translation Files:** `i18n/[lang]/common.json`

* **Usage Pattern:**
  ```typescript
  import { useTranslation } from 'react-i18next';

  const MyComponent: React.FC = () => {
    const { t } = useTranslation();

    return (
      <>
        <Typography>{t("employeeManagement")}</Typography>
        <Button>{t("common.save")}</Button>
      </>
    );
  };
  ```

* **Best Practices:**
  - KHÔNG hard-code text đa ngôn ngữ trong components
  - Mọi user-facing text phải đi qua i18n system
  - Sử dụng nested keys cho organization: `employee.errors.not_found`
  - Complete localization - không để lại `// TODO: localize`

## 11. State Management Best Practices

* **Redux Hooks:**
  - Use `useAppSelector` và `useAppDispatch` (typed hooks)
  - KHÔNG dùng plain Redux `useSelector` và `useDispatch`

* **Dispatch Actions:**
  ```typescript
  const dispatch = useAppDispatch();

  useEffect(() => {
    const request = new GetEmployeesRequest();
    dispatch(getAllEmployeeRequest(request));
  }, [dispatch]);
  ```

* **Loading States:**
  - Manage trong từng slice với `isLoading` flag
  - Display loading indicators trong components

* **Error Handling:**
  - Handle errors trong sagas với `try-catch`
  - Use `toastError()` utility để display errors
  - Translate error messages qua i18n

* **State Reset:**
  - On logout: Reset entire state via custom `rootReducer` wrapper
  - Theme và language preferences được preserved

## 12. Performance Optimization

* **Code Splitting:**
  - Lazy load ALL page components:
    ```typescript
    const EmployeeManagement = React.lazy(() =>
      import('./pages/employees/EmployeeManagement')
    );
    ```
  - Wrap với `<Suspense>` boundary trong `App.tsx`

* **Memoization:**
  - `useMemo` cho expensive computations
  - `useCallback` cho callback functions
  - `React.memo()` cho pure components

* **Cache Optimization:**
  - Implement caching cho expensive operations
  - **Example:** `fCurrency()` caches company data for 5 seconds
  - Avoid repeated localStorage reads trong render loops

* **Bundle Optimization:**
  - Vite manual chunking cho vendors
  - MUI tree-shaking
  - Dynamic imports cho features

* **Avoid Unnecessary Re-renders:**
  - Optimize Redux selectors
  - Use `React.memo()` appropriately
  - Memoize callbacks passed as props

## 13. Routing & Navigation

* **React Router DOM v6**

* **Protected Routes:**
  ```typescript
  <ProtectedRoute>
    <EmployeeManagement />
  </ProtectedRoute>
  ```
  - Checks auth state from Redux
  - Redirects to `/login` if not authenticated
  - Verifies localStorage token

* **Navigation:**
  - Declarative: `<Link to="/employees" />`
  - Programmatic: `navigate('/employees')`
  - Side navigation menu trong `SideNav` component

## 14. Permission System

* **Permission-Based UI Rendering**

* **Custom Hooks:**
  - `useAuth()` - Authentication state
  - `usePermissions()` - Permission checks

* **Pattern:**
  ```typescript
  const permissions = useAppSelector(state => state.auth.permissions);
  const canCreate = permissions.includes(Permission.CREATE_EMPLOYEES);

  {canCreate && <Button>Create Employee</Button>}
  ```

* **Permission Enum:** Từ generated proto code

## 15. Error Handling & Notifications

* **Toast Notifications (react-toastify):**
  ```typescript
  import { toastSuccess, toastError, toastWarning } from '@/utils/toast';

  toastSuccess('Employee created successfully');
  toastError(error);  // Auto-formats gRPC errors
  toastWarning('Please review the data');
  ```

* **Global Error Pattern trong Saga:**
  ```typescript
  function* featureSaga(action) {
    try {
      const response = yield call(apiCall, request);
      yield put(successAction(response));
      toastSuccess('Operation successful');
    } catch (error) {
      toastError(error);  // Display user-friendly error
    }
  }
  ```

* **Error Messages:**
  - Được i18n-ized
  - gRPC errors được format và display user-friendly

## 16. Async Operations & Promises

* **KHÔNG sử dụng `Promise.all()` trong client code:**
  - Lý do: Một promise fail sẽ làm tất cả fail
  - Nếu cần concurrency: giải thích rõ ràng giải pháp thay thế hoặc cách xử lý lỗi
  - Alternative: Sequential async/await trong sagas

* **CẤM Vòng lặp vô hạn (Infinite Loop):**
  - **Tuyệt đối không được** code có khả năng gây ra vòng lặp vô hạn
  - Luôn đảm bảo điều kiện dừng rõ ràng trong các vòng lặp `while`, `for`, `do-while`
  - Sử dụng biến đếm hoặc điều kiện break
  - Với recursive functions: Luôn có base case rõ ràng và kiểm tra depth limit

* **Examples:**
  ```typescript
  // ❌ Bad: Vòng lặp có thể vô hạn
  while (true) {
    if (condition) break; // Nếu condition không bao giờ true -> infinite loop
  }

  // ✅ Good: Có giới hạn rõ ràng
  const MAX_RETRIES = 3;
  let retryCount = 0;
  while (retryCount < MAX_RETRIES) {
    if (tryOperation()) break;
    retryCount++;
  }

  // ✅ Good: Recursive với depth limit
  const traverse = (node: Node | null, depth = 0) => {
    const MAX_DEPTH = 10;
    if (!node || depth >= MAX_DEPTH) return; // Base case + depth limit
    process(node);
    traverse(node.left, depth + 1);
  };
  ```

## 17. Testing

* **Test Setup:**
  - Vite test environment
  - React Testing Library (nếu có)

* **Integration Tests:**
  - Test critical user flows
  - Test protected routes
  - Test authentication flows

* **Component Tests:**
  - Test rendering với different props
  - Test user interactions
  - Test error states

## 18. Code Quality

* **ESLint:**
  - TypeScript ESLint plugin
  - React hooks rules
  - Custom project rules

* **Prettier:**
  - Code formatting consistency
  - Configured trong `.prettierrc`

* **Standards:**
  - No `any` types unless documented
  - Type checking strict mode
  - No implicit any
  - Commit hooks cho pre-commit checks

## 19. Quy trình & Quản lý Pull Request (PR)

* **Một PR, Một việc:** Mỗi Pull Request chỉ tập trung giải quyết một vấn đề duy nhất:
  - Feature mới
  - Bug fix
  - Refactor
  - KHÔNG được mix logic với refactor trong cùng một PR

* **PR Proto độc lập:** Nếu PR có sửa đổi file proto-related, phải đảm bảo backend PR Proto đã được merge trước

* **PR Requirements:**
  - Mô tả chi tiết UI/UX changes
  - Screenshots/videos cho visual changes
  - Link đến design/ticket
  - Browser testing results (Chrome, Firefox, Safari)

* **UI Testing:**
  - Test lại UI trên các viewport (desktop, tablet, mobile)
  - Đảm bảo không có console errors trong production build
  - Check responsive design

* **Feature Flag:** Mọi chức năng nghiệp vụ mới phải được quản lý bằng Feature Flag

## 20. Security Best Practices

* **Data Storage:**
  - KHÔNG lưu sensitive data trong localStorage (chỉ JWT token)
  - Clear auth data on logout

* **Input Validation:**
  - Validate user input trước khi submit
  - Sanitize data display để prevent XSS

* **CSRF Protection:**
  - Implement CSRF protection nếu cần
  - Use secure cookies

* **Rate Limiting:**
  - Rate limiting cho sensitive operations
  - Display appropriate error messages

## 21. Common Utilities

* **Formatting:**
  - `utils/formatNumber.ts` - Number/currency formatting (với caching)
  - `utils/formatTime.ts` - Date/time formatting
  - `utils/dateUtils.ts` - Date manipulation

* **Data Processing:**
  - `utils/excel.ts` - Excel export utilities
  - `utils/permissionAdapter.ts` - Permission helpers

* **Constants:**
  - `utils/constants.ts` - App-wide constants
  - `utils/enums/enum_utils.ts` - Enum conversions

* **Storage:**
  - `services/localStorage.tsx` - localStorage utilities
  - Stores: auth token, company, permissions, theme, language

## 22. Build & Development

### Commands
```bash
# Development
npm run dev            # Start dev server (port 3000)

# Build
npm run build          # Production build
npm run gen-proto      # Generate proto files

# Linting
npm run lint           # ESLint
npm run format         # Prettier
```

### Environment Variables
```env
VITE_API_URL=http://localhost:9900  # gRPC-Web endpoint
```

## 23. Code Review Checklist

Trước khi submit PR, tự review theo checklist sau:

- [ ] PR description rõ ràng với screenshots/videos
- [ ] Link issue/design trong PR
- [ ] Code follows React/Redux-Saga patterns
- [ ] Đã chạy `npm run gen-proto` nếu có proto changes
- [ ] Components < 300 dòng, functions < 50 dòng
- [ ] Không có business logic trong components
- [ ] Business logic trong sagas/services/hooks
- [ ] Type definitions đầy đủ, không dùng `any`
- [ ] Kiểm tra null/undefined với Lodash
- [ ] Sử dụng array methods (map, filter) thay vì for loops
- [ ] Sử dụng early return pattern
- [ ] **KHÔNG sử dụng Promise.all() trong client code**
- [ ] **KHÔNG có rủi ro vòng lặp vô hạn** - tất cả loops có điều kiện dừng
- [ ] Recursive functions có base case và depth limit
- [ ] Lazy loading cho page components
- [ ] Memoization cho expensive computations
- [ ] i18n cho tất cả user-facing text
- [ ] Toast notifications cho user feedback
- [ ] Error handling trong sagas
- [ ] Permission checks cho sensitive features
- [ ] Responsive design tested (desktop, tablet, mobile)
- [ ] Không có console errors trong production build
- [ ] MUI components used properly với theme
- [ ] Redux state structure clean và organized
- [ ] No code duplication - reusable components created

## 24. Common Development Tasks

### Adding a New Feature Page

1. Create page component: `pages/[feature]/[Feature]Management.tsx`
2. Create Redux slice: `redux/store/[feature]Slice.ts`
3. Create saga: `redux/saga/[feature]Saga.ts`
4. Create API actions: `redux/apis/[feature]Action.ts`
5. Add route to `App.tsx` với lazy loading
6. Add navigation item to `SideNav`
7. Create feature-specific components: `pages/[feature]/components/`
8. Add i18n translations
9. Test UI trên multiple viewports

### Modifying Proto

1. Backend team updates proto files
2. Run `npm run gen-proto`
3. Update types trong Redux slices nếu needed
4. Update API action functions
5. Update sagas nếu có changes
6. Test gRPC calls
7. Commit generated files

### Adding a Permission Check

1. Import Permission enum từ proto
2. Use trong conditional rendering:
   ```typescript
   const hasPermission = permissions.includes(Permission.XXX);
   {hasPermission && <Button>Action</Button>}
   ```
3. Test với different user roles

---

**Lưu ý:** Tài liệu này là living document và sẽ được cập nhật theo thời gian dựa trên feedback và best practices mới.
