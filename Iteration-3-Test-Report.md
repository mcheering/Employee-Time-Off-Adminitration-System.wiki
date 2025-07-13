# Controller Tests
### Administrator Controller

- **Dashboard assigns employees array of hashes**  
  Verifies that the `dashboard` action responds successfully and assigns `@employees` as an array of hashes containing the administrator and the three sample employees (by their IDs).

- **Dashboard assigns fiscal years as hash list**  
  Ensures the `dashboard` action assigns `@fiscal_years` as an ordered array of hashes, each with the expected keys (`id`, `start_date`, `end_date`, `is_open`, `caption`) matching the persisted records.

- **Dashboard assigns fiscal_year_employees array of hashes**  
  Checks that `@fiscal_year_employees` is an array of hashes including entries for each employee fixture, and that each hash includes the correct `employee_id`, `employee_name`, and `fiscal_year_id`.