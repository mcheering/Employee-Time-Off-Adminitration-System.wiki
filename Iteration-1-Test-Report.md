# Model Tests
**Performed by:** Terry Thompson

MiniTest and SimpleCov were used to conduct unit tests.  MiniTest is a popular Ruby testing framework that Ruby on Rails automatically installs.  SimpleCov is a code coverage framework that identifies which lines of code are "hit" or not.  Unit tests covered 100% model code.  The following describes the tests conducted.  You can view test coverage results [here](https://tt00193.github.io/cs6920-iteration1-tests/#_AllFiles).

## Company
**Test:** "should create company with valid attributes"
Confirms that an error is generated when validating a company model with a nil name attribute.

## Administrator
The administrator class uses the employee table to supply its data, which is read only.  The tests conducted did not attempt to validate whether values for attributes where presence since these were already validated in the employee model.

**Test:** "name returns full name of administrator"
Confirms the name method returns the administrator.ßs full name in the format <first_name> <last_name>.

**Test:** "all_administrators returns all administrators"
Confirms method all_administrators returns employees from the employees table with an is_adminstrator field equal to true.

## Employees
**Test:** "should create employee with valid attributes"
Confirms that errors are generated when required attributes first_name, last_name, hire_date, email, and password are individually nil.

**Test** "hire date before termination date should create error"
Confirms that a terminate date is invalid if it occurs after the employee's hire date.

**Test** "termination_date equals hire_date does not cause an error"
Confirms that an employee can be hired and terminated on the same day.

**Test:** "name should return <first_name> <last_name>" 
Confirms the name method returns the employee's full name in the format <first_name> <last_name>.

**Test** "supervisor_name should return supervisor's name when supervisor_id is not nil"
Confirms the name of the employee's supervisor is returned.

**Test** "supervisor_name should return 'none' when supervisor_id is nil"
Confirms "none" is returned for an employee not assigned to a supervisor.  This might occur is the employee is the company CEO or has not yet been assigned to a supervisor.

**Test** "email should be unique" 
Confirms that the email address can be assigned to only one employee.

**Test** "email must contain '@'"
Confirms that an employee's email address must contain "@".

**Test** "email must have a domain"
Confirms that a valid employee email address must contain a domain (e.g, "gmail.com")

**Test** "is_supervisor should default to false"
Confirms that new employee models default to false for is_supervisor.

**Test** "is_administrator should default to false"
Confirms that new employee models default to false for is_administrator.

## Fiscal Years
**Test:** "test should create fiscal year with valid attributes"
Confirms that a valid fiscal year must have values assigned to its start and end date attributes.

**Test:**  "start_date does is not in the middle of an existing fiscal year"
Confirms that a fiscal year's start date does not fall in an existing fiscal year.

**Test:** "end_date does is not in the middle of an existing fiscal year"
Confirms that a fiscal year's end date does not fall in an existing fiscal year.

**Test:** "start date before end date"
Confirms that a fiscal year's start date must be before its end date.


## Fiscal Year Employees

**Test:** "fiscal year employee should be valid with all required attributes"
Confirms the model as assigned values for its fiscal_year and employee fields.

**Test:** "fiscal year employee name should match employee name"
Confirms that FiscalYearEmployee.name = FiscalYearEmployee.employee.name

**Test:** "fiscal year caption should match fiscal year caption"
Confirms FiscalYearEmployee.fiscal_year_caption = FiscalYearEmployee.fiscal_year.caption

**Test:** "fiscal year employee hire date should match employee hire date"
Confirms FiscalYearEmployee.hire_date = FiscalYearEmployee.employee.hire_date

**Test:** "fiscal year employee termination date should match employee termination date"
Confirms FiscalYearEmployee.termination_date = FiscalYearEmployee.employee.termination_date

Most of the tests for Fiscal Year Employees were for derived attributes, as there are only two concrete attributes in the class.  Numerous edge case tests were conducted to verify calculated values for the following attributes:

**Tests:**
* **years_of_service()**
   *  "years of service should equal 0 for employee 
    hired during fiscal year"
    * "years of service should equal 0 for employee hired six months before the fiscal year start"
    * "years of service should equal 1 for employee hired more than six months before the fiscal year start"
    * "years of service should equal 5 for employee hired five years six months before fiscal year start date"
    * "years of service should equal 6 for employee hired more than six years six months before fiscal year start date"
* earned_vacation
    * "earned vacation days should equal 0 for employee with 0 years of service"
    * "earned vacation days for 1 year of service"
    * "earned vacation days for 5 years of service"
    * "earned vacation days for 6 years of service"
    * "earned vacation days for 15 years of service" 
    * "earned vacation days for 16 years of service"
    * "earned vacation days for 20 years of service"
* allotted PTO
    _**(Fiscal Year = Calendar Year)**_
    * "allotted PTO equals 9 for employee hired before fiscal year start date"
    * "allotted PTO equals 8.5 for employee hired on January 31"
    * "allotted PTO equals 0 for employee hired on December 31"
    * "allotted PTO equals 4.5 for employee hired during sixth month of the the fiscal year"
    _**(Fiscal Year spans two calendar years)**_
    * "allotted PTO equals 9 for employee hired during seventh month of the fiscal year for multi-year fiscal year"
    * "allotted PTO equals 8.0 for employee hired during first month of the fiscal year for multi-year fiscal year"
    * "allotted PTO equals 0 for employee hired during last month of the fiscal year for multi-year fiscal year"


## Supervisors
The supervisor class uses the employee table to supply its data, which is read only.  The tests conducted did not attempt to validate whether values for attributes where presence since these were already validated in the employee model.

**Test:** "name returns full name of supervisor"
Confirms the name method returns the supervisor's full name in the format <first_name> <last_name>.

**Test:** "all_supervisors returns all supervisors"
Confirms method all_supervisors returns employees from the employees table with an is_supervisor field equal to true.

# Controller Tests
**Performed by:** William Pevytoe

You can view test coverage results [here](https://tt00193.github.io/cs6920-iteration1-tests/#_AllFiles).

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
