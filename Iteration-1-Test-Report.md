# Model Tests
**Performed by:** Terry Thompson
## Company

## Employees

## Fiscal Years

## Fiscal Year Employees

# Controller Tests

# View Tests
**Performed by:** Matthew Heering
## Jest Unit Test Report
### Goal of these tests is to verify components are rendering correctly. End-to-end (e2e) testing was the goal with this testing framework; however, e2e testing with Jest on React + Ruby on Rails tech stack proved to be impossible. The issue a React front poses for a Ruby on Rails application has to d owith page re-renders. Testing workflows in Jest would fail every time the window pointed to a new route. Jest, in this tech stack, works best as a component tester, verifying the functionality of the component by itself, examining its rendering, and any conditional logic that affects the view based on the data sent from the model. Shared below is a report showing all tests created for each component that currently pass.  
**Environment Info:**

- **Test Runner:** Jest  
- **Total Test Suites:** 10  
- **Total Tests:** 27  
- **Snapshots:** 0  
- **Time:** 2.507 seconds

---

## 🧪 Unit Test Results by Component

### `NewEmployeeForm.test.jsx`

| Status | Result |
|--------|--------|
| ✅     | Passed |

---

### `EmployeeTable.test.jsx`

| Status | Result |
|--------|--------|
| ✅     | Passed |

---

### `FiscalYearsTable.test.jsx`

| Status | Result |
|--------|--------|
| ✅     | Passed |

---

### `FiscalYearEmployeesTable.test.jsx`

| Status | Result |
|--------|--------|
| ✅     | Passed |

---

### `FiscalYearForm.test.jsx`

| Status | Result |
|--------|--------|
| ✅     | Passed |

---

### `AdminDashboard.test.jsx`

| Status | Result |
|--------|--------|
| ✅     | Passed |

---

### `AppHeader.test.jsx`

| Status | Result |
|--------|--------|
| ✅     | Passed |

---

### `EmployeeShow.test.jsx`

| Status | Result |
|--------|--------|
| ✅     | Passed |

---

### `SupervisorsTable.test.jsx`

| Status | Result |
|--------|--------|
| ✅     | Passed |

---

### `AdministratorsTable.test.jsx`

| Status | Result |
|--------|--------|
| ✅     | Passed |

---

### 📊 Summary

| Metric        | Value     |
|---------------|-----------|
| Test Suites   | 10 passed |
| Total Tests   | 27 passed |
| Snapshots     | 0         |
| Time Elapsed  | 2.507 s   |
| 🧪 Result     | ✅ All Tests Passed |

## Cypress E2E Test Report
### Cypress is a tool that allows e2e testing with our tech stack.  It operates by spinning up a server for your application to run on, and by specifying elements in the view and actions to those elements, you can simulate a user interacting with the application to see if users can complete each workflow without breaking the application. In these tests' current iteration, the tests are fairly straightforward; however, further development of these tests is needed.  While some tests are conducted when the user misuses the application, we can be more creative.  Specifically, by conducting a test for each form that allows users to enter invalid data, ensure the form handles these errors in a user-friendly manner. Shared below is a report showing all tests created for each workflow currently passes.  
**Environment Info:**

- **Cypress Version:** 14.5.0  
- **Browser:** Electron 130 (headless)  
- **Node Version:** v24.1.0  
- **Specs Found:** 4  
- **Searched Pattern:** `cypress/e2e/**/*.cy.{js,jsx,ts,tsx}`

---

## 🛠️ Admin Workflow - Edit Employee Supervisor

**Description:**  
Validates that an admin can navigate to the employee edit screen, successfully make changes, and cancel changes if needed.

| Test Description                                                    | Status | Duration |
|---------------------------------------------------------------------|--------|----------|
| Navigates from dashboard, edits supervisor, and submits             | ✅     | 2543ms   |
| Navigates from dashboard, starts editing, and cancels               | ✅     | 401ms    |

**Summary:**

- ✅ 2 Passing  
- ❌ 0 Failing  
- 🕒 Duration: 5 seconds  
- 📄 Spec: `edit_employee.cy.js`

---

## 🧾 Create New Employee

**Description:**  
Ensures new employees can be created through the form, and handles email duplication gracefully.

| Test Description                                                    | Status | Duration |
|---------------------------------------------------------------------|--------|----------|
| Successfully creates a new employee                                 | ✅     | 3198ms   |
| Shows error if employee email already exists                        | ✅     | 2934ms   |

**Summary:**

- ✅ 2 Passing  
- ❌ 0 Failing  
- 🕒 Duration: 6 seconds  
- 📄 Spec: `employee_form.cy.js`

---

## 📋 Admin Workflow - Fiscal Year Employees Filter

**Description:**  
Verifies that filtering employees by fiscal year updates the table correctly and allows navigation to employee detail pages. This test will go through every year i the table, and verify only employees for that fiscal year are shown. 

| Test Description                                                                 | Status | Duration |
|----------------------------------------------------------------------------------|--------|----------|
| Filters employees by each fiscal year and validates table results and navigation | ✅     | 5171ms   |

**Summary:**

- ✅ 1 Passing  
- ❌ 0 Failing  
- 🕒 Duration: 5 seconds  
- 📄 Spec: `manage_fiscal_year_employees.cy.js`

---

## 📆 Admin Workflow - Manage Fiscal Years

**Description:**  
Confirms that new fiscal years can be added from the admin panel successfully.

| Test Description                  | Status | Duration |
|-----------------------------------|--------|----------|
| Adds a new fiscal year successfully | ✅     | 949ms    |

**Summary:**

- ✅ 1 Passing  
- ❌ 0 Failing  
- 🕒 Duration: 1 second  
- 📄 Spec: `manage_fiscal_years.cy.js`

---

## 📊 Final Workflow Summary

| Spec File                             | Duration | Tests | ✅ Passing | ❌ Failing | ⏳ Pending | ⏭️ Skipped |
|--------------------------------------|----------|--------|-------------|-------------|-------------|--------------|
| `edit_employee.cy.js`                | 00:05    | 2      | 2           | 0           | 0           | 0            |
| `employee_form.cy.js`                | 00:06    | 2      | 2           | 0           | 0           | 0            |
| `manage_fiscal_year_employees.cy.js`| 00:05    | 1      | 1           | 0           | 0           | 0            |
| `manage_fiscal_years.cy.js`          | 00:01    | 1      | 1           | 0           | 0           | 0            |

**✅ All specs passed!**  
⏱️ **Total Duration:** 00:19  
🧪 **Total Tests:** 6  
🎉 **All Passed:** Yes
