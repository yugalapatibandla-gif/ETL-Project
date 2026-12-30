# ETL Project – Database SQL Testing

![Database Testing](https://img.shields.io/badge/Testing-Database%20SQL-blue)
![MySQL](https://img.shields.io/badge/Database-MySQL%208.0-orange)
![GitHub Actions](https://img.shields.io/badge/CI-GitHub%20Actions-green)
![Project](https://img.shields.io/badge/Project-Portfolio-success)

## Project Overview

This project demonstrates hands-on experience in **Database Testing, SQL Testing, and ETL Data Validation** using the MySQL Sakila sample database.

The primary objective is to validate database integrity, data accuracy, completeness, consistency, and relationships between database tables using SQL queries.

The project includes test strategy preparation, test case design, SQL query execution, defect identification, test execution reporting, and CI pipeline configuration using GitHub Actions.

## Project Objectives

- Validate database tables and their relationships.
- Verify primary key and foreign key constraints.
- Perform data completeness and accuracy checks.
- Identify duplicate and NULL records.
- Validate joins and aggregate calculations.
- Verify referential integrity and orphan records.
- Execute SQL-based functional testing.
- Document defects and testing results.
- Validate project documentation and configuration through GitHub Actions.

## Technology Stack

| Category | Tools / Technologies |
|---|---|
| Database | MySQL 8.0.45 |
| Database Tool | MySQL Workbench 8.0.40 |
| Query Language | SQL |
| Version Control | Git and GitHub |
| CI/CD | GitHub Actions |
| Documentation | Markdown |
| Configuration Validation | Python, PyYAML |
| Sample Database | Sakila |

## Database Information

**Database name:** `sakila`

The Sakila database is a sample DVD rental database containing information about films, actors, customers, stores, rentals, payments, and inventory.

### Key Database Tables

| Table | Description |
|---|---|
| `actor` | Stores actor information |
| `film` | Stores film details |
| `category` | Stores film categories |
| `customer` | Stores customer information |
| `rental` | Stores rental transactions |
| `payment` | Stores payment details |
| `inventory` | Stores film inventory |
| `store` | Stores store details |
| `staff` | Stores staff details |
| `film_actor` | Maps films and actors |
| `film_category` | Maps films and categories |

## Testing Scope

### 1. Schema Validation

- Table structure validation.
- Column data type and length validation.
- Constraint validation.
- Primary key validation.
- Foreign key validation.

### 2. Data Validation

- Record count validation.
- NULL value validation.
- Duplicate record validation.
- Data completeness checks.
- Data accuracy checks.

### 3. Referential Integrity Testing

- Primary key and foreign key relationship validation.
- Orphan record identification.
- Parent-child relationship validation.

### 4. SQL Functional Testing

- `SELECT` queries.
- `INNER JOIN` and `LEFT JOIN`.
- `GROUP BY` and `HAVING`.
- Aggregate functions.
- Subqueries.
- Sorting and filtering.

### 5. Data Quality Testing

- Duplicate data identification.
- Missing data validation.
- Data consistency checks.
- Business rule validation.

## Test Execution Summary

| Metric | Result |
|---|---:|
| Total test cases | 20 |
| Passed | 19 |
| Failed | 1 |
| Pass percentage | 95% |
| Open defects | 1 |

### Test Execution Finding

**BUG-001: Films Without Inventory Records**

- **Test case:** TC-009
- **Severity:** Medium
- **Priority:** Medium
- **Status:** Open
- **Observation:** 42 films do not have corresponding inventory copies.

This finding was documented for further investigation. The failed test should remain visible in the report until the issue is investigated and the test is rerun.

## SQL Testing Examples

The following examples demonstrate common SQL validation techniques used in database testing.

### 1. Record Count Validation

```sql
SELECT COUNT(*) AS total_films
FROM film;
```

### 2. Duplicate Record Validation

```sql
SELECT film_id, COUNT(*) AS duplicate_count
FROM film
GROUP BY film_id
HAVING COUNT(*) > 1;
```

### 3. NULL Value Validation

```sql
SELECT *
FROM film
WHERE title IS NULL;
```

### 4. Referential Integrity Validation

This query checks for inventory records whose film reference does not exist in the film table.

```sql
SELECT i.film_id
FROM inventory i
LEFT JOIN film f
    ON i.film_id = f.film_id
WHERE f.film_id IS NULL;
```

### 5. Films Without Inventory

This query identifies films that do not have matching inventory records.

```sql
SELECT f.film_id, f.title
FROM film f
LEFT JOIN inventory i
    ON f.film_id = i.film_id
WHERE i.film_id IS NULL;
```

## Repository Structure

```text
ETL-Project/
│
├── .github/
│   └── workflows/
│       └── ci.yml
│
├── bugs/
├── documentation/
├── images/
├── test-cases/
├── test-results/
│   └── Screenshots/
│
└── README.md
```

The folders above represent the intended repository organization. Add or adjust individual files as the project grows.

## CI/CD Pipeline – GitHub Actions

This project includes a GitHub Actions workflow to perform automated repository checks.

**Workflow file:** `.github/workflows/ci.yml`

### Pipeline Activities

1. Check out the GitHub repository.
2. Validate the expected project folder structure.
3. Set up the Python environment.
4. Install the YAML validation dependency.
5. Validate YAML configuration syntax.
6. Validate that Markdown files are present and non-empty.
7. Check SQL files for non-empty content, if present.
8. Display the repository file listing.
9. Generate a pipeline execution summary.

The workflow is configured to run on pushes and pull requests targeting the configured `main` or `master` branch, and can also be started manually.

**Note:** These checks validate repository files and configuration. They do not execute SQL test cases against a live MySQL database.

## Skills Demonstrated

- Database Testing
- ETL Testing Fundamentals
- SQL Query Writing
- Data Validation
- Data Integrity Testing
- Referential Integrity
- Schema Validation
- Functional Testing
- Defect Reporting
- Test Case Design
- Test Execution and Reporting
- Git and GitHub
- GitHub Actions
- CI/CD Fundamentals
- Python-based YAML Validation

## Project Deliverables

- Test Strategy Document
- Database Test Cases
- SQL Test Queries
- Bug Reports
- Test Execution Summary
- CI Pipeline Configuration
- Testing Evidence and Screenshots

## Author

**Patibandla Yugala**

ETL Test Engineer | SQL | Database Testing | Data Validation

GitHub: [yugalapatibandla-gif](https://github.com/yugalapatibandla-gif)

---

*This project is created for practical learning and portfolio demonstration of database testing and SQL validation techniques.*
