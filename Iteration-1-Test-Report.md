# Model Tests
**Performed by:** Terry Thompson
## Company

## Employees

## Fiscal Years

## Fiscal Year Employees

# Controller Tests
**Performed by:** William Pevytoe
### Employee
#### Test for Index Page: Verifies that the index page for employees loads successfully
#### Test for New Employee Page: The new employee form page is rendered successfully.
#### Test for Employee Creation: Ensures that a new employee can be successfully created with valid attributes and that the count of employees increases by 1 after the creation.
#### Test for Employee Show Page: Checks that the show page for the employee is rendered correctly.
#### Test for Edit Employee Page: Verifies that the edit employee form is displayed correctly for an existing employee.
#### Test for Employee Update: An employee's details can be updated successfully, and the changes are properly reflected.
#### Test for Employee Deletion: Ensures that an employee can be deleted and that the employee count decreases by 1 after the deletion
### Fiscal Year Employee
#### Test for Fixture Validity: Verifies that the FiscalYearEmployee fixture record is valid
#### Test for Employee Name Delegation: Ensures that the employee_name attribute of FiscalYearEmployee correctly delegates to the name attribute of the associated Employee model
#### Test for Fiscal Year Caption Delegation: Confirms that the fiscal_year_caption attribute of FiscalYearEmployee correctly delegates to the caption attribute of the associated FiscalYear model.
#### Test for Years of Service Calculation: Verifies that the years_of_service method correctly returns 0 for an employee who was hired in the current fiscal year.
#### Test for Earned Vacation Days Calculation: Ensures that the earned_vacation_days method correctly returns 0 for a fixture FiscalYearEmployee.
#### Test for Allotted PTO Days: Confirms that the allotted_pto_days method works correctly for a mid-year hire and returns a numeric value.
### Fiscal Year
#### Test for Creating a Brand-New Fiscal Year: Verifies that a new fiscal year can be successfully created with valid start and end dates.
#### Test for Preventing Overlapping Fiscal Year Creation: Ensures that a new fiscal year cannot be created if its start and end dates overlap with an existing fiscal year, and checks for the correct error message.
#### Test for Updating an Existing Fiscal Year: Confirms that an existing fiscal year can be updated successfully, including verifying that the end_date is updated and the response contains the correct fiscal year caption.
#### Test for Preventing Invalid Date Order: Verifies that an update to a fiscal year is rejected if the start_date is after the end_date, ensuring the correct error message is returned.
### Supervisors
#### Test for Index Loading Only Supervisors: Verifies that the index action correctly loads only supervisors by checking that the supervisor is included in the list of supervisors, while a non-supervisor is excluded.
### Administrators
#### Test for Dashboard Action Assignments: Verifies that the dashboard action successfully assigns the correct data for @employees, @fiscal_years, and @fiscal_year_employees. It checks that the admin and employees are included in the list of employees, that all fiscal years are correctly assigned, and that the fiscal year employee data is an array with the correct records for employees.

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
