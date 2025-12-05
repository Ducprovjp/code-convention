# Code Refactoring Convention

## Mục đích
Quy ước này định nghĩa các nguyên tắc bắt buộc khi refactor code để đảm bảo:
- Code được tổ chức tốt, dễ maintain
- Refactor an toàn, không làm thay đổi logic
- Có proof chứng minh refactor thuần túy (pure refactor)

---

## 1. Quy tắc kích thước Code

### 1.1. Giới hạn kích thước file
- **1 file không được quá 300 dòng**
- Nếu file vượt quá 300 dòng → PHẢI refactor chia nhỏ
- Ưu tiên chia theo chức năng/domain logic

### 1.2. Giới hạn kích thước hàm
- **1 hàm không được quá 50 dòng**
- Nếu hàm vượt quá 50 dòng → PHẢI extract thành các hàm nhỏ hơn
- Mỗi hàm chỉ nên làm 1 việc (Single Responsibility)

---

## 2. Nguyên tắc Pure Refactor

### 2.1. Chỉ copy-paste, KHÔNG sửa logic

**YÊU CẦU TUYỆT ĐỐI:**
- ✅ **ĐƯỢC:** Copy-paste code từ file cũ sang file mới
- ❌ **KHÔNG ĐƯỢC:** Sửa đổi bất kỳ logic nào khi refactor
- ❌ **KHÔNG ĐƯỢC:** "Cải thiện" code trong khi refactor
- ❌ **KHÔNG ĐƯỢC:** Fix bugs trong khi refactor
- ❌ **KHÔNG ĐƯỢC:** Thêm features trong khi refactor

**LÝ DO:**
- Refactor và thay đổi logic PHẢI tách biệt
- Dễ review và verify
- Dễ rollback nếu có vấn đề
- Giảm thiểu risk khi deploy

### 2.2. Các thay đổi được phép

**CHỈ ĐƯỢC phép thay đổi:**
- ✅ Tên file (khi tạo file mới)
- ✅ Import statements (thêm/xóa imports khi di chuyển code)
- ✅ Export statements (để expose functions/classes)
- ✅ Dependency injection (khi tách services)
- ✅ Xóa unused code sau khi di chuyển

**VÍ DỤ ĐÚNG - Pure Refactor:**
```typescript
// TRƯỚC: attendance.service.ts (450 lines)
async getTimesheet(data, user?) {
  const { companyId, dateFilter } = data;
  const company = await this.companyService.getCompany({ companyId });
  // ... 150 lines of logic ...
  return { attendances, pagination };
}

// SAU: attendance-timesheet.service.ts (NEW FILE)
async getTimesheet(data, user?) {
  const { companyId, dateFilter } = data;
  const company = await this.companyService.getCompany({ companyId });
  // ... SAME 150 lines of logic ... ← Copy-paste EXACT
  return { attendances, pagination };
}

// SAU: attendance.service.ts (giảm xuống 300 lines)
async getTimesheet(data, user?) {
  return this.attendanceTimesheetService.getTimesheet(data, user); // Delegation
}
```

**VÍ DỤ SAI - Vừa refactor vừa sửa logic:**
```typescript
// ❌ SAI - Vừa refactor vừa "cải thiện" code
async getTimesheet(data, user?) {
  const { companyId, dateFilter } = data;

  // ❌ Thêm validation mới (KHÔNG ĐƯỢC khi refactor)
  if (!companyId) throw new Error('Company ID required');

  // ❌ Đổi cách gọi API (KHÔNG ĐƯỢC khi refactor)
  const company = await this.companyService.findById(companyId); // Khác với trước

  // ❌ Tối ưu query (KHÔNG ĐƯỢC khi refactor)
  const attendances = await this.attendanceModel.find(filter).lean(); // Thêm .lean()

  return { attendances, pagination };
}
```

---

## 3. Workflow Refactor

### 3.1. Quy trình bắt buộc

**Bước 1: Phân tích và lập kế hoạch**
- Đọc file cần refactor
- Xác định các phần cần tách (theo chức năng/domain)
- Lập danh sách các hàm/methods sẽ di chuyển
- **QUY TẮC:** 1 PR chỉ refactor 1 method chính hoặc 1 nhóm methods liên quan

**Bước 2: Tạo file mới (nếu cần)**
- Tạo file mới với tên rõ ràng theo chức năng
- Ví dụ: `attendance-timesheet.service.ts`, `payroll-calculation.service.ts`
- Đặt trong folder phù hợp (ví dụ: `/services/` cho services)

**Bước 3: Copy-paste code**
- Copy EXACT code từ file cũ sang file mới
- Không sửa logic, chỉ adjust imports/exports
- Thêm dependencies cần thiết vào constructor

**Bước 4: Update file gốc**
- Xóa code đã di chuyển
- Thêm delegation (nếu là service)
- Hoặc import từ file mới (nếu là utils)
- Xóa unused imports

**Bước 5: Chạy checks**
```bash
npm run lint    # Fix all lint errors
npm run test    # Ensure all tests pass
npm run build   # Ensure build succeeds
```

**Bước 6: Commit và tạo PR**
```bash
git add .
git commit -m "refactor: move getTimesheet to AttendanceTimesheetService"
git push origin refactor/move-getTimesheet-to-service
gh pr create --title "..." --body "..."
```

**Bước 7: Review và proof pure refactor**
- Review lại PR bằng `gh pr diff`
- Comment proof chứng minh pure refactor (xem mục 4)

### 3.2. Một PR chỉ refactor một phần

**QUY TẮC:**
- ❌ **KHÔNG** gom nhiều refactors vào 1 PR lớn
- ✅ **PHẢI** chia nhỏ thành nhiều PRs, mỗi PR refactor 1 method/function chính

**LÝ DO:**
- Dễ review
- Dễ verify pure refactor
- Dễ rollback nếu có vấn đề
- Có thể merge từng phần

**VÍ DỤ chia PR:**
```
Issue: Refactor attendance.service.ts (450 lines)

PR #1: refactor: move getTimesheet() to AttendanceTimesheetService (182 lines)
PR #2: refactor: move getBreakTimeTimesheet() to AttendanceTimesheetService (80 lines)
PR #3: refactor: move getOverTimePreview() to AttendanceOvertimeService (66 lines)
```

---

## 4. Pure Refactor Proof (Bắt buộc)

### 4.1. Yêu cầu bắt buộc

**SAU KHI tạo PR, PHẢI review lại PR và comment proof:**
- Sử dụng `gh pr view <PR_NUMBER>` để xem PR
- Sử dụng `gh pr diff <PR_NUMBER>` để xem changes
- Comment vào PR với format như mục 4.2

**QUAN TRỌNG:**
- ❌ KHÔNG bỏ qua bước này
- ❌ KHÔNG tạo PR rồi để đó không proof
- ✅ PHẢI proof ngay sau khi tạo PR

### 4.2. Format comment proof

**TEMPLATE COMMENT (Tiếng Việt):**

```markdown
## Pure Refactor - So sánh chi tiết

### 1. Dependencies Comparison

**TRƯỚC (FileA - lines X-Y):**
```typescript
constructor(
  private readonly dependency1: Type1,
  private readonly dependency2: Type2,
  // ... 10+ dependencies
)
```

**SAU (FileB - lines A-B):**
```typescript
constructor(
  private readonly dependency1: Type1,  // ✅ Cần thiết
  private readonly dependency3: Type3,  // ✅ Cần thiết
  // Chỉ 2-3 dependencies thực sự cần
)
```

**Kết luận:** Service mới chỉ inject đúng dependencies cần thiết

---

### 2. Logic Comparison - Step by Step

**Bước 1: [Mô tả bước]**
```typescript
// TRƯỚC & SAU - GIỐNG HỆT
const { param1, param2 } = data;
const result = await this.service.method(param1);
// ... exact same code ...
```

**Bước 2: [Mô tả bước]**
```typescript
// TRƯỚC & SAU - GIỐNG HỆT
if (condition) {
  // ... exact same logic ...
}
```

[Lặp lại cho TẤT CẢ các bước logic]

---

### 3. Helper Functions Comparison

| Helper Function | TRƯỚC | SAU | Note |
|----------------|-------|-----|------|
| `helper1()` | ✅ | ✅ | Dùng giống hệt |
| `helper2()` | ✅ | ✅ | Dùng giống hệt |

---

### 4. Method Calling Pattern

**TRƯỚC (FileA):**
```typescript
async methodName(params) {
  // 100 lines of implementation
}
```

**SAU (FileA - delegation):**
```typescript
async methodName(params) {
  return this.newService.methodName(params);
}
```

**SAU (FileB - implementation):**
```typescript
async methodName(params) {
  // SAME 100 lines of implementation
}
```

---

### 5. Summary Table

| Aspect | TRƯỚC | SAU | Changed? |
|--------|-------|-----|----------|
| Logic (N bước) | X lines | X lines | ❌ NO |
| Parameters | `(a, b)` | `(a, b)` | ❌ NO |
| Return type | `Type` | `Type` | ❌ NO |
| Dependencies | 10+ deps | 3 deps | ✅ YES (tối ưu) |
| Helper functions | 5 functions | 5 functions | ❌ NO |
| Algorithm | Algorithm X | Algorithm X | ❌ NO |

---

### 6. Verification Checklist

- ✅ Lint pass (`npm run lint`)
- ✅ Test pass (`npm run test`)
- ✅ Build pass (`npm run build`)
- ✅ Logic hoàn toàn giống hệt (copy-paste exact)
- ✅ Parameters không thay đổi
- ✅ Return type không thay đổi
- ✅ Helper functions không thay đổi
- ✅ Chỉ tối ưu dependencies injection
```

### 4.3. Ignore test files

**QUAN TRỌNG:**
- Khi so sánh logic, **IGNORE các file test** (*.spec.ts, *.test.ts)
- Chỉ focus vào source code files
- Test files có thể có changes để test refactored code

**VÍ DỤ:**
```
Files changed:
✅ src/attendance/attendance.service.ts          - Review và proof
✅ src/attendance/services/new-service.ts        - Review và proof
⏭️  tests/attendance/attendance.service.spec.ts  - IGNORE, không cần proof
```

---

## 5. Commands hữu ích

### 5.1. Review PR

```bash
# Xem thông tin PR
gh pr view <PR_NUMBER>

# Xem diff của PR
gh pr diff <PR_NUMBER>

# Xem diff của PR, chỉ source files (ignore tests)
gh pr diff <PR_NUMBER> | grep -v "\.spec\.ts" | grep -v "\.test\.ts"

# Comment vào PR
gh pr comment <PR_NUMBER> --body "..."
```

### 5.2. Workflow complete

```bash
# 1. Tạo branch
git checkout internal
git checkout -b refactor/move-method-to-service

# 2. Refactor code (copy-paste)
# ... edit files ...

# 3. Run checks
npm run lint
npm run test
npm run build

# 4. Commit và push
git add .
git commit -m "refactor: move methodName to NewService"
git push origin refactor/move-method-to-service

# 5. Tạo PR
gh pr create --title "refactor: move methodName to NewService" --body "..."

# 6. Review và comment proof (BƯỚC BẮT BUỘC)
gh pr view <PR_NUMBER>
gh pr diff <PR_NUMBER>
gh pr comment <PR_NUMBER> --body "$(cat <<'EOF'
## Pure Refactor - So sánh chi tiết
[... proof content ...]
EOF
)"
```

---

## 6. Anti-patterns (Tránh)

### 6.1. Vừa refactor vừa sửa logic
❌ **SAI:**
```typescript
// PR title: "refactor: move getTimesheet"
// Nhưng trong PR lại:
- Thêm validation
- Fix bug
- Optimize query
- Refactor logic
```

✅ **ĐÚNG:** Tách thành 2 PRs riêng:
- PR #1: "refactor: move getTimesheet" - Chỉ di chuyển code
- PR #2: "feat: add validation for getTimesheet" - Sửa logic

### 6.2. PR quá lớn
❌ **SAI:**
```
PR: "refactor: split attendance.service.ts"
Files changed: 10 files, +500 -300 lines
```

✅ **ĐÚNG:**
```
PR #1: "refactor: move getTimesheet" - 2 files, +100 -100
PR #2: "refactor: move getAttendances" - 2 files, +80 -80
PR #3: "refactor: move updateAttendance" - 2 files, +60 -60
```

### 6.3. Không proof pure refactor
❌ **SAI:** Tạo PR xong để đó, không review lại, không comment proof

✅ **ĐÚNG:** Ngay sau khi tạo PR:
1. `gh pr diff <PR_NUMBER>` - Review lại changes
2. `gh pr comment <PR_NUMBER>` - Comment proof chi tiết

---

## 7. Checklist tổng hợp

Trước khi tạo PR, kiểm tra:
- [ ] File mới < 300 lines
- [ ] Mỗi hàm < 50 lines
- [ ] Logic KHÔNG thay đổi (pure copy-paste)
- [ ] Lint pass
- [ ] Test pass
- [ ] Build pass
- [ ] 1 PR chỉ refactor 1 method/group methods
- [ ] Đã commit với message rõ ràng

Sau khi tạo PR, PHẢI làm:
- [ ] Review PR bằng `gh pr diff`
- [ ] Comment proof pure refactor (theo template mục 4.2)
- [ ] Verify lại tất cả logic steps giống hệt
- [ ] Ignore test files khi proof

---

## 8. Tham khảo

### Ví dụ PRs refactor tốt:
- PR #11229: refactor getTimesheet() to AttendanceTimesheetService
- PR #11233: refactor getBreakTimeTimesheet() to AttendanceTimesheetService
- PR #11234: refactor getOverTimePreview() to AttendanceOvertimeService

### Các file convention liên quan:
- `/code-convention/mmenu-nestjs-convention.md` - NestJS coding standards
- `/code-convention/mmenu-vibe-convention.md` - React/TypeScript standards
- `/mmenu-hrm/backend/CLAUDE.md` - Backend project guidelines
