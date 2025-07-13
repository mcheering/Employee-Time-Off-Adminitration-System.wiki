# Controller Tests
### Administrator Controller

- **Dashboard assigns employees array of hashes**  
  Verifies that the `dashboard` action responds successfully and assigns `@employees` as an array of hashes containing the administrator and the three sample employees (by their IDs).

- **Dashboard assigns fiscal years as hash list**  
  Ensures the `dashboard` action assigns `@fiscal_years` as an ordered array of hashes, each with the expected keys (`id`, `start_date`, `end_date`, `is_open`, `caption`) matching the persisted records.

- **Dashboard assigns fiscal_year_employees array of hashes**  
  Checks that `@fiscal_year_employees` is an array of hashes including entries for each employee fixture, and that each hash includes the correct `employee_id`, `employee_name`, and `fiscal_year_id`.

### Employee Controller

- **Index renders HTML with React table placeholder**  
  Verifies that the HTML `index` action responds successfully and includes the `#employees-react-table` element for client-side rendering.

- **Index returns JSON array of employees**  
  Ensures the JSON `index` action responds with an array of employee objects, each containing `"id"`, `"first_name"`, `"last_name"`, and `"email"` keys.

- **New action loads successfully with supervisors list**  
  Checks that the `new` action responds with success and assigns a non-empty `@supervisors` collection for the form.

- **Create employee via HTML increases count and redirects**  
  Confirms posting valid employee params creates a new record and redirects to the show page for the newly created employee.

- **Invalid HTML create renders form with errors**  
  Verifies that posting invalid employee data does not change the record count, returns `422 Unprocessable Entity`, and re-renders the `#new-employee-form`.

- **Create employee JSON success returns created status**  
  Asserts that a valid JSON POST returns `201 Created` and the response body contains the new employee’s first name.

- **Create employee JSON failure returns error details**  
  Ensures that an invalid JSON POST returns `422 Unprocessable Entity` and a non-empty error object in the response body.

- **Show employee HTML assigns payload, summary, and years**  
  Tests that the `show` HTML action responds successfully and assigns `@time_off_payload`, `@summary`, and `@fiscal_years`.

- **Show employee JSON includes time_off_payload and summary**  
  Checks the JSON `show` action returns those keys in the response body for a valid employee.

- **Show nonexistent HTML redirects with alert**  
  Verifies that requesting a missing employee ID redirects to the index and sets `flash[:alert]` to “Employee not found.”

- **Show nonexistent JSON redirects to index**  
  Ensures the JSON `show` on a missing ID returns a `302 Found` redirect to the employees list.

- **Edit action loads successfully with supervisors list**  
  Confirms the `edit` action for an existing employee responds with success and assigns a non-empty `@supervisors`.

- **Edit nonexistent redirects with alert**  
  Tests that editing a missing employee ID redirects to the index and sets the not-found alert.

- **Update employee HTML persists valid changes**  
  Asserts that patching a valid attribute updates the record, redirects to the show page, and reflects the new value after reload.

- **Invalid HTML update re-renders form without changes**  
  Verifies that patching with invalid data returns `422 Unprocessable Entity` and does not modify the employee.

- **Update employee JSON success returns OK and updated data**  
  Checks that a valid JSON patch returns `200 OK` and the updated attribute in the response body.

- **Update employee JSON failure returns validation errors**  
  Ensures an invalid JSON patch returns `422 Unprocessable Entity` and includes error details.

- **Destroy employee HTML decreases count and redirects**  
  Confirms that deleting an existing employee removes one record and redirects to the index.

- **Destroy nonexistent HTML does nothing and redirects with alert**  
  Verifies that deleting a missing ID does not alter the count, redirects to the index, and sets the not-found alert.

- **Destroy employee JSON returns no content**  
  Asserts that deleting via JSON for an existing employee returns `204 No Content` and removes the record.

- **Show summary empty when no FiscalYearEmployee exists**  
  Tests that when an employee has no associated FiscalYearEmployee, the HTML `show` assigns an empty summary hash.

- **Show summary numeric when FiscalYearEmployee exists**  
  Ensures that for an employee with a FiscalYearEmployee, the HTML `show` summary contains the expected numeric keys.

- **Show JSON returns numeric summary keys**  
  Checks the JSON `show` response includes the same numeric summary fields for an employee with a FiscalYearEmployee.

- **Destroy nonexistent employee JSON returns redirect**  
  Verifies that deleting a non-existent employee via JSON responds with a redirect to the index.

- **Show JSON empty summary when no FiscalYearEmployee exists**  
  Ensures the JSON `show` returns an empty `"summary"` object if the employee has no FiscalYearEmployee.

- **Populate attention_requests excludes pending requests without info**  
  Confirms that when a pending TimeOffRequest exists for information, the HTML `show` action assigns an empty `@attention_requests` array.  

### Fiscal Year Controller

- **Successful creation of a new fiscal year**  
  Verifies that posting valid `start_date` and `end_date` via JSON increases the `FiscalYear` count by one, responds with `201 Created`, and returns the correct `"caption": "2026"`.

- **Prevention of overlapping fiscal years**  
  Ensures that attempting to create a fiscal year with dates that overlap an existing record does not change the count, returns `422 Unprocessable Entity`, and includes an overlap validation error on `"start_date"`.

- **Updating an existing fiscal year**  
  Confirms that patching an existing fiscal year’s `end_date` via JSON returns `200 OK`, updates the record’s `end_date`, and updates the `"caption"` to match the new year.

- **Reject invalid date order on update**  
  Checks that setting the `start_date` after the `end_date` via JSON returns `422 Unprocessable Entity` and includes a validation error stating the `start_date` must be before the `end_date`.  

### Fiscal Year Employee

- **Valid fixture records**  
  Confirms that the loaded `fiscal_year_employee(:one)` fixture is valid according to model validations.

- **Delegates `employee_name` to the employee’s `name`**  
  Verifies that calling `employee_name` on the `FiscalYearEmployee` returns the associated `Employee`’s `name`.

- **Delegates `fiscal_year_caption` to the fiscal year’s `caption`**  
  Ensures that `fiscal_year_caption` on the `FiscalYearEmployee` mirrors the associated `FiscalYear`’s `caption`.

- **Calculates `years_of_service` for a fixture hire date**  
  Tests that a newly hired fixture yields `0` years of service.

- **Determines `earned_vacation_days` at tier thresholds**  
  Checks that the base-level fixture has the correct earned vacation days (0 for the initial tier).

- **Computes `allotted_pto_days` for a mid-year hire**  
  Asserts that a mid-year hire fixture returns a numeric value for prorated PTO allotment.  
