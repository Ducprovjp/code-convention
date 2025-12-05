# Tài liệu: Quy ước Testing cho NestJS/TypeScript Projects (Jest)

Quy ước testing cho các dự án NestJS/TypeScript sử dụng Jest.

**Áp dụng cho:** Tất cả NestJS backend projects trong MMenu mono-repo

**Triết lý:** "Test behavior and business logic, not implementation details"

---

## 1. Triết lý Testing

### Core Principles

- **Test hành vi (behavior)**, không phải implementation
- **Test real services**, không phải mocks
- **Ưu tiên integration tests** hơn unit tests
- **Mỗi test độc lập**, không phụ thuộc thứ tự chạy
- **Test phải readable**, dễ hiểu như documentation

### Why Integration Testing?

Integration tests mang lại giá trị cao hơn vì:
- Phát hiện bugs thực tế trong business workflows
- Verify services hoạt động đúng khi kết hợp
- Ít brittle (không break khi refactor)
- Confidence cao về code quality
- Test database operations và external dependencies

---

## 2. Cấu trúc Test Files

```
tests/
├── fixtures/              # Mock data JSON files
│   ├── employees.json
│   ├── companies.json
│   └── attendances.json
├── utils/
│   ├── testUtils.ts      # Test utilities
│   ├── mockData.ts       # Data loaders & converters
│   └── setup.util.ts     # Global test setup
├── unit-tests/           # Unit tests
│   └── [module]/
│       └── [service].service.spec.ts
└── integration-tests/    # Integration tests
    └── [feature].integration.spec.ts
```

### Naming Conventions

- Unit test files: `[ServiceName].service.spec.ts`
- Integration test files: `[feature].integration.spec.ts`
- Mock data: `[entity].json` (lowercase, plural)

---

## 3. Test Utilities

### testUtils.ts - Testing Module Setup

```typescript
import { Test, TestingModule } from '@nestjs/testing';
import { getModelToken } from '@nestjs/mongoose';

export const createTestingModule = async (providers: any[]) => {
  const module: TestingModule = await Test.createTestingModule({
    providers,
  }).compile();

  return module;
};

export const getMockModel = <T>(modelName: string) => {
  return {
    provide: getModelToken(modelName),
    useValue: {
      find: jest.fn(),
      findOne: jest.fn(),
      findById: jest.fn(),
      create: jest.fn(),
      save: jest.fn(),
      updateOne: jest.fn(),
      deleteOne: jest.fn(),
      countDocuments: jest.fn(),
      // Add more as needed
    },
  };
};
```

---

## 4. Mock Data Strategy

### Triết lý: Mock data PHẢI load từ JSON files

#### JSON Fixtures Structure

**`tests/fixtures/employees.json`:**
```json
{
  "employees": [
    {
      "id": "emp-1",
      "fullName": "John Doe",
      "employeeCode": "EMP001",
      "email": "john@example.com",
      "departmentId": "dept-1",
      "role": "employee",
      "status": "active"
    },
    {
      "id": "emp-2",
      "fullName": "Jane Smith",
      "employeeCode": "EMP002",
      "email": "jane@example.com",
      "departmentId": "dept-1",
      "role": "admin",
      "status": "active"
    }
  ],
  "singleEmployee": { "id": "emp-single", "fullName": "Test User", ... },
  "adminEmployee": { "id": "emp-admin", "fullName": "Admin", "role": "admin", ... }
}
```

**Best Practices:**
- Mỗi entity type có file riêng
- Include diverse scenarios (admin, inactive, edge cases)
- Use realistic data
- Có cả lists và single objects
- Match với database schema

#### Data Loaders - mockData.ts

```typescript
import employeesData from '../fixtures/employees.json';
import companiesData from '../fixtures/companies.json';

// Loaders - Load từ JSON
export const loadEmployeeData = (employeeId?: string) => {
  if (employeeId) return employeesData.employees.find(e => e.id === employeeId);
  return employeesData.singleEmployee;
};

export const loadEmployeesData = () => employeesData.employees;

export const loadCompanyData = (companyId?: string) => {
  if (companyId) return companiesData.companies.find(c => c.id === companyId);
  return companiesData.singleCompany;
};

// Converters - Convert JSON to domain objects
export const createEmployeeFromData = (data) => {
  if (!data) throw new Error('Employee data not found');

  // Option 1: Return raw (REST/gRPC DTOs)
  return data;

  // Option 2: Convert to Mongoose model
  // return new Employee(data);
};

// Quick helpers - Pre-converted
export const mockEmployee = createEmployeeFromData(loadEmployeeData());
export const mockEmployees = loadEmployeesData().map(createEmployeeFromData);
export const mockAdminEmployee = createEmployeeFromData(employeesData.adminEmployee);

// Custom builders - For customization
export const createCustomEmployee = (baseId, overrides) => {
  const baseData = loadEmployeeData(baseId);
  if (!baseData) throw new Error(`Employee ${baseId} not found`);
  return createEmployeeFromData({ ...baseData, ...overrides });
};
```

#### Usage Examples

```typescript
import { mockEmployees, createCustomEmployee } from '../../utils/mockData';

// ✅ Simple: Use pre-built
const mockData = mockEmployees;

// ✅ Custom: Modify from JSON
const admin = createCustomEmployee('emp-1', { role: 'admin' });

// ✅ Filter: Load and transform
const activeEmployees = loadEmployeesData()
  .filter(e => e.status === 'active')
  .map(createEmployeeFromData);
```

#### When to Hard-code

**✅ OK để hard-code:**
```typescript
// Simple objects < 5 fields
const pagination = { page: 1, limit: 25 };
const dateFilter = { startDate: '2024-01-01', endDate: '2024-01-31' };
```

**❌ PHẢI load từ JSON:**
- Object > 5 fields
- Cần reuse ở nhiều tests
- Data phức tạp (nested, arrays)
- Entity models (Employee, Company, Attendance, etc.)

---

## 5. Mocking Strategy

### Core Principle: "ONLY Mock External Dependencies"

**Golden Rule:** Chỉ mock **external dependencies** (external APIs, third-party services). **KHÔNG BAO GIỜ** mock Mongoose models - phải dùng MongoDB memory database thật.

### ⚠️ CRITICAL: NEVER Mock Mongoose Models

**❌ WRONG - Đừng bao giờ làm thế này:**
```typescript
// ❌ KHÔNG BAO GIỜ mock Mongoose models
const mockEmployeeModel = {
  find: jest.fn().mockReturnValue({
    exec: jest.fn().mockResolvedValue(mockEmployees),
  }),
  findById: jest.fn().mockReturnValue({
    exec: jest.fn().mockResolvedValue(mockEmployee),
  }),
  create: jest.fn().mockResolvedValue(mockEmployee),
};

const module: TestingModule = await Test.createTestingModule({
  providers: [
    EmployeeService,
    {
      provide: getModelToken(Employee.name),
      useValue: mockEmployeeModel,  // ❌ WRONG!
    },
  ],
}).compile();
```

**✅ CORRECT - Dùng MongoDB Memory Server:**
```typescript
import { MongooseModule } from '@nestjs/mongoose';
import { MongoMemoryServer } from 'mongodb-memory-server';
import { Employee, EmployeeSchema } from '@/database/schemas/employee.schema';
import * as employeeFixtures from '../fixtures/employees.json';

describe('EmployeeService - Unit Tests', () => {
  let mongoServer: MongoMemoryServer;
  let module: TestingModule;
  let service: EmployeeService;
  let employeeModel: Model<Employee>;

  beforeAll(async () => {
    // Start in-memory MongoDB
    mongoServer = await MongoMemoryServer.create();
    const mongoUri = mongoServer.getUri();

    module = await Test.createTestingModule({
      imports: [
        MongooseModule.forRoot(mongoUri),
        MongooseModule.forFeature([
          { name: Employee.name, schema: EmployeeSchema },
        ]),
      ],
      providers: [EmployeeService],
    }).compile();

    service = module.get<EmployeeService>(EmployeeService);
    employeeModel = module.get<Model<Employee>>(getModelToken(Employee.name));
  });

  afterAll(async () => {
    await module.close();
    await mongoServer.stop();
  });

  beforeEach(async () => {
    // Clear database before each test
    await employeeModel.deleteMany({});
  });

  it('should create and retrieve employee', async () => {
    // Insert real data into in-memory DB
    const inserted = await employeeModel.create(employeeFixtures.singleEmployee);

    // Call service method - it will query real MongoDB
    const result = await service.getEmployee({ employeeId: inserted.id });

    // Assert
    expect(result.id).toBe(inserted.id);
    expect(result.fullName).toBe(employeeFixtures.singleEmployee.fullName);
  });

  it('should update employee', async () => {
    // Insert fixture data
    const employee = await employeeModel.create(employeeFixtures.singleEmployee);

    // Update through service
    await service.updateEmployee({
      employeeId: employee.id,
      fullName: 'Updated Name',
    });

    // Verify in database
    const updated = await employeeModel.findById(employee.id);
    expect(updated.fullName).toBe('Updated Name');
  });
});
```

### Why NEVER Mock Mongoose Models?

1. **❌ Mocking = Testing Implementation, Not Behavior**
   - Bạn đang test mocks, không phải code thật
   - Không phát hiện database query bugs
   - Không verify indexes, validations, middleware

2. **❌ Brittle Tests**
   - Mỗi khi refactor query → phải update mocks
   - Tests break khi change từ `.find()` sang `.aggregate()`

3. **❌ False Confidence**
   - Tests pass nhưng code fail trong production với real MongoDB
   - Không test được Mongoose features (virtuals, middleware, validators)

4. **✅ MongoDB Memory Server = Best Practice**
   - Test với real database operations
   - Fast (in-memory)
   - Isolated (mỗi test suite có DB riêng)
   - Phát hiện real bugs (indexes, queries, validations)

### ✅ PHẢI Mock (External Dependencies)

**1. External Services - Mock gRPC/REST Clients**
```typescript
const mockExternalService = {
  callExternalAPI: jest.fn().mockResolvedValue({ success: true }),
  fetchData: jest.fn().mockResolvedValue(mockData),
};

providers: [
  YourService,
  {
    provide: ExternalService,
    useValue: mockExternalService,
  },
]
```

**3. File System & External APIs**
```typescript
// Mock file operations
jest.mock('fs/promises', () => ({
  readFile: jest.fn().mockResolvedValue('file content'),
  writeFile: jest.fn().mockResolvedValue(undefined),
}));

// Mock external HTTP calls
jest.mock('axios', () => ({
  get: jest.fn().mockResolvedValue({ data: mockData }),
  post: jest.fn().mockResolvedValue({ data: { success: true } }),
}));
```

**4. Date/Time**
```typescript
// Mock current time for consistent tests
jest.useFakeTimers();
jest.setSystemTime(new Date('2024-01-15T10:00:00Z'));

// Or use libraries like MockDate
import MockDate from 'mockdate';
MockDate.set('2024-01-15');
```

### ❌ TUYỆT ĐỐI KHÔNG Mock (Internal Services)

**CRITICAL: KHÔNG BAO GIỜ mock internal services đang được test**

```typescript
// ❌ NEVER MOCK - Services Being Tested
jest.mock('@/employee/employee.service');
jest.mock('@/attendance/attendance.service');
jest.mock('@/company/company.service');

// ❌ NEVER MOCK - Helper Services (unless external dependency)
jest.mock('@/attendance/attendance-calculator.service');
jest.mock('@/attendance/attendance-crud.service');

// ❌ NEVER MOCK - Utils (unless external)
jest.mock('@/core/common/utils/datetime.utils');
jest.mock('@/attendance/utils/format-attendance.util');
```

### Tại Sao KHÔNG Mock Internal Services?

1. **Mất ý nghĩa của test**
   - Test mock thay vì real service
   - Không verify business logic hoạt động đúng

2. **Không phát hiện bugs**
   - Integration bugs không bị catch
   - Service interaction issues bị bỏ qua

3. **False confidence**
   - Tests pass nhưng services có thể broken
   - Mock behavior khác với real service

4. **Không test real scenarios**
   - Database queries không được test
   - Transaction logic không được verify
   - Error handling không được test

### Thay Vì Mock Services → Use Real Services with MongoDB Memory Server

```typescript
// ❌ BAD: Mock both service and database
const mockEmployeeService = {
  getEmployee: jest.fn().mockResolvedValue(mockEmployee),
};

const module: TestingModule = await Test.createTestingModule({
  providers: [
    AttendanceService,
    {
      provide: EmployeeService,
      useValue: mockEmployeeService, // ❌ WRONG!
    },
  ],
}).compile();

// ✅ GOOD: Use real services with real in-memory database
let mongoServer: MongoMemoryServer;

beforeAll(async () => {
  mongoServer = await MongoMemoryServer.create();
  const mongoUri = mongoServer.getUri();

  const module: TestingModule = await Test.createTestingModule({
    imports: [
      MongooseModule.forRoot(mongoUri),
      MongooseModule.forFeature([
        { name: Employee.name, schema: EmployeeSchema },
        { name: Attendance.name, schema: AttendanceSchema },
      ]),
    ],
    providers: [
      AttendanceService,    // Real service
      EmployeeService,      // Real service - NOT MOCKED!
      CompanyService,       // Real service - NOT MOCKED!
      // All internal services use real implementations
    ],
  }).compile();
});

afterAll(async () => {
  await module.close();
  await mongoServer.stop();
});

// Test với real services và real database operations
const service = module.get<AttendanceService>(AttendanceService);
// Now test real service integration
```

---

## 6. MongoDB Memory Server Setup

### Installation

```bash
npm install --save-dev mongodb-memory-server
```

### Global Test Setup (Recommended)

**`tests/utils/setup.util.ts`:**
```typescript
import { MongooseModule } from '@nestjs/mongoose';
import { MongoMemoryServer } from 'mongodb-memory-server';

let mongoServer: MongoMemoryServer;

export const setupMongoMemoryServer = async () => {
  mongoServer = await MongoMemoryServer.create();
  return mongoServer.getUri();
};

export const closeMongoMemoryServer = async () => {
  if (mongoServer) {
    await mongoServer.stop();
  }
};

export const getMongooseTestModule = (mongoUri: string) => {
  return MongooseModule.forRoot(mongoUri, {
    // Optional: Add test-specific configurations
  });
};
```

### Per-Test-Suite Setup

```typescript
import { MongoMemoryServer } from 'mongodb-memory-server';
import { MongooseModule } from '@nestjs/mongoose';
import { Test, TestingModule } from '@nestjs/testing';
import { Model } from 'mongoose';
import { getModelToken } from '@nestjs/mongoose';

describe('EmployeeService - Unit Tests', () => {
  let mongoServer: MongoMemoryServer;
  let module: TestingModule;
  let service: EmployeeService;
  let employeeModel: Model<Employee>;

  beforeAll(async () => {
    // 1. Start MongoDB Memory Server
    mongoServer = await MongoMemoryServer.create();
    const mongoUri = mongoServer.getUri();

    // 2. Create Testing Module with real Mongoose connection
    module = await Test.createTestingModule({
      imports: [
        MongooseModule.forRoot(mongoUri),
        MongooseModule.forFeature([
          { name: Employee.name, schema: EmployeeSchema },
          { name: Department.name, schema: DepartmentSchema },
          // Add all schemas used by the service
        ]),
      ],
      providers: [
        EmployeeService,
        // Add all services needed (NO MOCKS!)
      ],
    }).compile();

    // 3. Get service and model instances
    service = module.get<EmployeeService>(EmployeeService);
    employeeModel = module.get<Model<Employee>>(getModelToken(Employee.name));
  });

  afterAll(async () => {
    // Cleanup
    await module.close();
    await mongoServer.stop();
  });

  beforeEach(async () => {
    // Clear database before each test for isolation
    await employeeModel.deleteMany({});
  });

  // Tests...
});
```

### Performance Optimization

**Reuse MongoDB Server Across Tests:**

```typescript
// tests/utils/mongoMemoryServer.ts
import { MongoMemoryServer } from 'mongodb-memory-server';

let mongoServer: MongoMemoryServer | null = null;

export const getMongoServer = async (): Promise<MongoMemoryServer> => {
  if (!mongoServer) {
    mongoServer = await MongoMemoryServer.create();
  }
  return mongoServer;
};

export const closeMongoServer = async () => {
  if (mongoServer) {
    await mongoServer.stop();
    mongoServer = null;
  }
};

// Usage in tests
import { getMongoServer } from '../../utils/mongoMemoryServer';

beforeAll(async () => {
  const mongoServer = await getMongoServer(); // Reuses existing instance
  const mongoUri = mongoServer.getUri();
  // ...
});
```

---

## 7. Writing Tests

### Unit Test Structure (với MongoDB Memory Server)

```typescript
import { Test, TestingModule } from '@nestjs/testing';
import { MongooseModule } from '@nestjs/mongoose';
import { MongoMemoryServer } from 'mongodb-memory-server';
import { Model } from 'mongoose';
import { getModelToken } from '@nestjs/mongoose';
import { EmployeeService } from './employee.service';
import { Employee, EmployeeSchema } from '@/database/schemas/employee.schema';
import * as employeeFixtures from '../fixtures/employees.json';

describe('EmployeeService', () => {
  let mongoServer: MongoMemoryServer;
  let module: TestingModule;
  let service: EmployeeService;
  let employeeModel: Model<Employee>;

  beforeAll(async () => {
    mongoServer = await MongoMemoryServer.create();
    const mongoUri = mongoServer.getUri();

    module = await Test.createTestingModule({
      imports: [
        MongooseModule.forRoot(mongoUri),
        MongooseModule.forFeature([
          { name: Employee.name, schema: EmployeeSchema },
        ]),
      ],
      providers: [EmployeeService],
    }).compile();

    service = module.get<EmployeeService>(EmployeeService);
    employeeModel = module.get<Model<Employee>>(getModelToken(Employee.name));
  });

  afterAll(async () => {
    await module.close();
    await mongoServer.stop();
  });

  beforeEach(async () => {
    // Clear DB before each test for isolation
    await employeeModel.deleteMany({});
  });

  it('should be defined', () => {
    expect(service).toBeDefined();
  });

  it('should get all employees', async () => {
    // Insert fixture data into real MongoDB
    await employeeModel.insertMany(employeeFixtures.employees);

    // Call service - it queries real database
    const result = await service.getEmployees({ companyId: 'company-1' });

    // Assert results from real database query
    expect(result.employees).toHaveLength(employeeFixtures.employees.length);
    expect(result.employees[0].fullName).toBe(employeeFixtures.employees[0].fullName);
  });

  it('should get employee by id', async () => {
    // Insert one employee
    const inserted = await employeeModel.create(employeeFixtures.singleEmployee);

    // Query through service
    const result = await service.getEmployee({ employeeId: inserted.id });

    // Verify
    expect(result.id).toBe(inserted.id);
    expect(result.fullName).toBe(employeeFixtures.singleEmployee.fullName);
  });

  it('should create employee', async () => {
    const createDto = employeeFixtures.newEmployee;

    // Create through service
    const result = await service.createEmployee(createDto);

    // Verify in database
    const found = await employeeModel.findById(result.id);
    expect(found).toBeDefined();
    expect(found.fullName).toBe(createDto.fullName);
  });

  it('should update employee', async () => {
    // Insert employee
    const employee = await employeeModel.create(employeeFixtures.singleEmployee);

    // Update through service
    await service.updateEmployee({
      employeeId: employee.id,
      fullName: 'Updated Name',
    });

    // Verify update in real database
    const updated = await employeeModel.findById(employee.id);
    expect(updated.fullName).toBe('Updated Name');
  });

  it('should delete employee', async () => {
    // Insert employee
    const employee = await employeeModel.create(employeeFixtures.singleEmployee);

    // Delete through service
    await service.deleteEmployee({ employeeId: employee.id });

    // Verify deletion in real database
    const found = await employeeModel.findById(employee.id);
    expect(found).toBeNull();
  });
});
```

### Integration Test Structure

```typescript
import { setupTestDatabase, cleanupTestDatabase } from '../utils/setup.util';
import { EmployeeClient } from '../client/employee.client';
import { AttendanceClient } from '../client/attendance.client';
import { mockEmployee } from '../utils/mockData';

describe('Attendance Integration Tests', () => {
  let employeeClient: EmployeeClient;
  let attendanceClient: AttendanceClient;

  beforeAll(async () => {
    await setupTestDatabase();
  });

  afterAll(async () => {
    await cleanupTestDatabase();
  });

  beforeEach(async () => {
    employeeClient = new EmployeeClient();
    attendanceClient = new AttendanceClient();
  });

  afterEach(async () => {
    // Clean database after each test
    await cleanupTestData();
  });

  it('should create attendance for employee', async () => {
    // Arrange
    const employee = await employeeClient.createEmployee(mockEmployee);

    // Act
    const attendance = await attendanceClient.createAttendance({
      employeeId: employee.id,
      companyId: 'company-1',
      date: '2024-01-15',
      checkInTime: '08:00',
      checkOutTime: '17:00',
    });

    // Assert
    expect(attendance).toBeDefined();
    expect(attendance.employeeId).toBe(employee.id);
    expect(attendance.status).toBe('PRESENT');
  });
});
```

### Common Patterns

**Async Operations:**
```typescript
it('should handle async operation', async () => {
  const result = await service.asyncMethod();
  expect(result).toBeDefined();
});
```

**Error Handling:**
```typescript
it('should throw error when employee not found', async () => {
  employeeModel.findById.mockResolvedValue(null);

  await expect(
    service.getEmployee({ employeeId: 'invalid' })
  ).rejects.toThrow('Employee not found');
});
```

**Query Chaining:**
```typescript
it('should apply filters and pagination', async () => {
  const request = {
    companyId: 'company-1',
    searchQuery: 'John',
    pagination: { page: 1, limit: 10 },
  };

  await service.getEmployees(request);

  expect(employeeModel.find).toHaveBeenCalledWith(
    expect.objectContaining({ companyId: 'company-1' })
  );
});
```

**Multiple Mock Returns:**
```typescript
it('should handle multiple calls', async () => {
  employeeModel.findById
    .mockResolvedValueOnce(mockEmployee)
    .mockResolvedValueOnce(null);

  const first = await service.getEmployee({ employeeId: 'emp-1' });
  const second = await service.getEmployee({ employeeId: 'emp-2' });

  expect(first).toEqual(mockEmployee);
  expect(second).toBeNull();
});
```

---

## 7. Test Coverage

### Requirements

- Statements: 80%
- Branches: 75%
- Functions: 80%
- Lines: 80%

```bash
npm run test
npm run test:coverage
```

### Configuration (jest.config.js or package.json)

```json
{
  "jest": {
    "coverageThreshold": {
      "global": {
        "statements": 80,
        "branches": 75,
        "functions": 80,
        "lines": 80
      }
    }
  }
}
```

---

## 8. Running Tests

```bash
npm run test                              # All tests
npm run test -- path/to/file.spec.ts     # Specific file
npm run test:watch                        # Watch mode
npm run test:coverage                     # With coverage
npm run test:debug                        # Debug mode
```

---

## 9. Best Practices

### ✅ DO

```typescript
// Clear test names
it('should return employee when valid id is provided', () => {});

// Arrange-Act-Assert
it('should create attendance', async () => {
  const employee = mockEmployee; // Arrange
  const result = await service.createAttendance({...}); // Act
  expect(result.employeeId).toBe(employee.id); // Assert
});

// Test business logic
it('should calculate overtime correctly', async () => {
  const overtime = await service.calculateOvertime({
    checkInTime: '08:00',
    checkOutTime: '20:00',
    workShiftEnd: '17:00',
  });

  expect(overtime.hours).toBe(3);
  expect(overtime.amount).toBe(300000);
});

// Group related tests
describe('EmployeeService', () => {
  describe('getEmployees', () => {
    it('should return all employees when no filter', () => {});
    it('should filter by department', () => {});
    it('should apply pagination', () => {});
  });
});

// Use mock data from JSON
const employees = mockEmployees;

// Clean up
beforeEach(() => jest.clearAllMocks());
afterEach(() => jest.clearAllMocks());
```

### ❌ DON'T

```typescript
// ❌ Vague names
it('should work', () => {});
it('test1', () => {});

// ❌ Test implementation details
it('should call private method', () => {
  // Testing private methods is anti-pattern
});

// ❌ Test framework code
it('should inject dependencies', () => {
  expect(service.employeeModel).toBeDefined();
  // NestJS DI is tested by framework
});

// ❌ Hard-code complex data
const employee = {
  id: 'emp-1',
  fullName: 'John Doe',
  email: 'john@example.com',
  /* 20+ fields */
};

// ❌ Mock internal services
jest.mock('@/employee/employee.service');
```

---

## 10. Debugging

```typescript
// Print values
console.log('Result:', result);
console.log('Mock calls:', mockFunction.mock.calls);

// Check mock state
console.log(employeeModel.find.mock.calls);
console.log(employeeModel.find.mock.results);

// Use debugger
it('should debug', async () => {
  debugger; // Node debugger will stop here
  const result = await service.method();
});
```

---

## 11. Test Quality Checklist

Before commit:

- [ ] No internal service mocks
- [ ] Use real services with mocked database
- [ ] Mock data from JSON fixtures
- [ ] Clear test names describing behavior
- [ ] Independent tests
- [ ] beforeEach()/afterEach() with jest.clearAllMocks()
- [ ] Test business logic, not implementation
- [ ] All tests pass: `npm run test`
- [ ] No lint errors: `npm run lint`
- [ ] Coverage maintained: `npm run test:coverage`

---

## 12. Quick Reference

### Jest Matchers

```typescript
expect(value).toBe(expected);
expect(value).toEqual(expected);
expect(value).toBeDefined();
expect(value).toBeNull();
expect(value).toBeTruthy();
expect(value).toBeFalsy();
expect(array).toContain(item);
expect(array).toHaveLength(3);
expect(fn).toHaveBeenCalled();
expect(fn).toHaveBeenCalledWith(arg);
expect(fn).toHaveBeenCalledTimes(2);
expect(async).rejects.toThrow();
expect(async).resolves.toBe(value);
```

### Mock Functions

```typescript
// Create mock
const mockFn = jest.fn();
const mockFn = jest.fn().mockReturnValue(42);
const mockFn = jest.fn().mockResolvedValue(data);
const mockFn = jest.fn().mockRejectedValue(error);

// Multiple returns
mockFn
  .mockReturnValueOnce(1)
  .mockReturnValueOnce(2)
  .mockReturnValue(3);

// Check calls
expect(mockFn).toHaveBeenCalled();
expect(mockFn).toHaveBeenCalledWith(arg1, arg2);
expect(mockFn.mock.calls).toHaveLength(2);
expect(mockFn.mock.calls[0][0]).toBe(arg);
```

### NestJS Testing Utilities

```typescript
import { Test, TestingModule } from '@nestjs/testing';
import { getModelToken } from '@nestjs/mongoose';

// Create testing module
const module = await Test.createTestingModule({
  providers: [Service, ...],
}).compile();

// Get service instance
const service = module.get<Service>(Service);

// Get model token
provide: getModelToken(Model.name)
```

---

## Resources

- [NestJS Testing](https://docs.nestjs.com/fundamentals/testing)
- [Jest Documentation](https://jestjs.io/)
- [Testing Best Practices](https://github.com/goldbergyoni/javascript-testing-best-practices)
- [MongoDB Memory Server](https://github.com/nodkz/mongodb-memory-server)
