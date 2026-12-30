# Test Strategy — Database SQL Testing Project

> **Project:** P5 — Database SQL Testing  
> **Author:** Patibandla Yugala — ETL Test Engineer  
> **Date:** November 2026  
> **Version:** 1.0  
> **Status:** Final

---

## Table of Contents

1. [Introduction](#1-introduction)
   - [1.1 Purpose](#11-purpose)
   - [1.2 Scope](#12-scope)
2. [Test Approach](#2-test-approach)
   - [2.1 Testing Methodology](#21-testing-methodology)
   - [2.2 Bug Hunting Strategy](#22-bug-hunting-strategy)
3. [Test Environment](#3-test-environment)
   - [3.1 Technology Stack](#31-technology-stack)
   - [3.2 Database Information](#32-database-information)
   - [3.3 Test Data](#33-test-data)
4. [Test Coverage](#4-test-coverage)
   - [4.1 Test Blocks Overview](#41-test-blocks-overview)
   - [4.2 Detailed Test Coverage](#42-detailed-test-coverage)
5. [Entry and Exit Criteria](#5-entry-and-exit-criteria)
6. [Defect Management](#6-defect-management)
7. [Test Execution Process](#7-test-execution-process)
8. [Risks and Mitigation](#8-risks-and-mitigation)
9. [Deliverables](#9-deliverables)
10. [Success Criteria](#10-success-criteria)
11. [Test Execution Breakdown](#11-test-execution-breakdown)
12. [References](#12-references)

---

## 1. Introduction

### 1.1 Purpose

This document defines the testing strategy for manual database testing of the MySQL Sakila sample database. The primary objective is to validate database integrity, data consistency, and SQL functionality, and to identify potential data-quality issues through systematic manual testing.

### 1.2 Scope

#### In Scope

- Data validation and integrity checks
- SQL query functionality, including `SELECT`, `JOIN`, aggregate functions, and subqueries
- Database relationships and foreign key constraints
- Stored procedure testing
- Data format validation
- Business logic validation through data analysis

#### Out of Scope

- Automated testing scripts
- Performance and load testing
- Security penetration testing
- Database optimization
- Schema design changes

---

## 2. Test Approach

### 2.1 Testing Methodology

Manual testing combines exploratory techniques with predefined, structured test cases. The testing activities cover:

1. **Basic Data Validation** — Verify core data integrity and data formats.
2. **Relationship Testing** — Validate joins and foreign key relationships.
3. **Constraint Testing** — Test database constraints, including foreign key, `NOT NULL`, `UNIQUE`, and `CHECK` constraints where applicable.
4. **Aggregate Functions** — Verify SQL aggregate operations.
5. **Stored Procedures** — Test pre-built database procedures.
6. **Advanced Queries** — Validate complex SQL involving subqueries and multiple joins.

### 2.2 Bug Hunting Strategy

Rather than attempting exhaustive testing, this project uses a risk-focused bug-hunting approach:

- Identify high-risk areas, particularly relationships and data integrity.
- Use `LEFT JOIN` queries to identify orphaned records.
- Validate business logic through data analysis.
- Document findings with supporting visual evidence.

---

## 3. Test Environment

### 3.1 Technology Stack

| Component | Technology / Tool | Purpose |
|---|---|---|
| Database | MySQL 8.0.45 | Core database system |
| Database tool | MySQL Workbench 8.0.40 | Query execution and testing |
| Test database | Sakila | Sample DVD rental database |
| Documentation | Markdown | Test case and project documentation |
| Bug tracking | Jira (P5SQL project) | Defect management |

### 3.2 Database Information

**Database:** Sakila

- **Type:** Sample DVD rental store database
- **Tables:** Testing focuses on core transactional tables such as `actor`, `film`, `customer`, `rental`, `payment`, `inventory`, `store`, and `staff`.
- **Records:** 16,044 rentals, 1,000 films, and 599 customers.
- **Relationships:** Multiple one-to-many and many-to-many relationships.
- **Features:** Stored procedures, triggers, and views.

### 3.3 Test Data

The project uses the production-like sample data supplied with the Sakila database. The dataset provides:

- Real-world relational complexity
- Multiple table relationships
- Sufficient data volume for meaningful testing
- Pre-configured constraints and stored procedures

---

## 4. Test Coverage

### 4.1 Test Blocks Overview

The project contains **20 test cases** across six testing blocks.

| Block | Testing Area | Test Cases | Risk Level |
|---|---|---:|---|
| 1 | Basic Data Validation | 5 | Low |
| 2 | JOINs & Relationships | 5 | High |
| 3 | Constraints & Integrity | 4 | Medium |
| 4 | Aggregate Functions | 3 | Low |
| 5 | Stored Procedures | 2 | Medium |
| 6 | Advanced Queries | 1 | Medium |
| **Total** | | **20** | |

### 4.2 Detailed Test Coverage

#### Block 1 — Basic Data Validation

**Number of test cases:** 5  
**Focus:** Ensure basic data integrity and proper formatting.

| Test Case ID | Test Case |
|---|---|
| TC-001 | Actor table data retrieval |
| TC-002 | Film count validation |
| TC-003 | Date format verification |
| TC-004 | Payment amount validation |
| TC-005 | Email format validation |

#### Block 2 — JOINs & Relationships

**Number of test cases:** 5  
**Focus:** Validate foreign key relationships and identify orphaned records.

| Test Case ID | Test Case |
|---|---|
| TC-006 | Actor–Film many-to-many relationship |
| TC-007 | Customer–Rental aggregation |
| TC-008 | Payment–Rental orphan check |
| TC-009 | Film–Inventory relationship |
| TC-010 | Store–Manager relationship |

#### Block 3 — Constraints & Integrity

**Number of test cases:** 4  
**Focus:** Verify database constraint enforcement and identify gaps between schema constraints and business rules.

| Test Case ID | Test Case |
|---|---|
| TC-011 | Foreign key constraint testing |
| TC-012 | `NOT NULL` constraint verification |
| TC-013 | `UNIQUE` constraint validation |
| TC-014 | `CHECK` constraint testing |

#### Block 4 — Aggregate Functions

**Number of test cases:** 3  
**Focus:** Test SQL aggregate functions and grouping.

| Test Case ID | Test Case |
|---|---|
| TC-015 | `COUNT()` with `GROUP BY` |
| TC-016 | `SUM()` and `AVG()` calculations |
| TC-017 | `MIN()` and `MAX()` range analysis |

#### Block 5 — Stored Procedures

**Number of test cases:** 2  
**Focus:** Validate pre-built stored procedure functionality.

| Test Case ID | Test Case |
|---|---|
| TC-018 | `film_in_stock` procedure |
| TC-019 | `film_not_in_stock` procedure |

#### Block 6 — Advanced Queries

**Number of test cases:** 1  
**Focus:** Test advanced SQL capabilities and complex logic.

| Test Case ID | Test Case |
|---|---|
| TC-020 | Complex subquery with filtering |

---

## 5. Entry and Exit Criteria

### 5.1 Entry Criteria

Testing can begin when the following conditions are met:

- MySQL 8.0 or later is installed and configured.
- MySQL Workbench is installed.
- The Sakila database is imported successfully.
- Test case documentation is prepared.
- A Jira project is created for defect tracking.

### 5.2 Exit Criteria

Testing is considered complete when:

- All 20 test cases have been executed.
- Test results are documented with screenshots.
- Identified bugs are documented in Jira.
- The test execution summary is completed.
- The final test report is prepared.

---

## 6. Defect Management

### 6.1 Defect Classification

#### Severity Levels

| Severity | Description |
|---|---|
| Critical | Data loss, database corruption, or system crash |
| High | Major functionality is broken and no workaround is available |
| Medium | Functionality is impaired, but a workaround is available |
| Low | Minor issues or cosmetic problems |

#### Priority Levels

| Priority | Description |
|---|---|
| High | Fix immediately |
| Medium | Fix in the current cycle |
| Low | Fix when time permits |

### 6.2 Defect Workflow

1. **Discovery:** Identify an issue during test execution.
2. **Documentation:** Capture a screenshot and record a detailed description.
3. **Classification:** Assign severity and priority.
4. **Logging:** Create a Jira ticket with supporting evidence.
5. **Verification:** Retest after the fix is implemented (future activity).

### 6.3 Bug Reporting Template

Each defect report includes the following information:

| Field | Required Information |
|---|---|
| Summary | Clear, concise description of the defect |
| Test Case ID | Related test case reference, such as `TC-XXX` |
| Environment | MySQL version and database details |
| Steps to Reproduce | SQL query and steps used to reproduce the issue |
| Expected Result | Expected system or query behavior |
| Actual Result | Observed behavior |
| Evidence | Screenshot attachment |
| Severity / Priority | Assigned defect classification |
| Recommendations | Suggested corrective actions |

---

## 7. Test Execution Process

### 7.1 Execution Workflow

1. Open MySQL Workbench.
2. Connect to the Sakila database.
3. Execute the SQL query for the selected test case.
4. Review the Result Grid.
5. Compare the actual result with the expected result.
6. Capture a screenshot showing the **PASS** or **FAIL** result.
7. Save the screenshot using the `TC-XXX` naming convention.
8. Document the test result.
9. If the test fails, create a defect report.
10. Proceed to the next test case.

### 7.2 Screenshot Guidelines

- **Capture:** Include the full Result Grid and column headers.
- **Naming:** Use `TC-XXX_description_STATUS.jpg`.
- **Content:** Keep the executed query visible and results clear.
- **Quality:** Use high-resolution screenshots with readable text.
- **Storage:** Save screenshots in the `test-results/screenshots/` directory.

### 7.3 Documentation Standards

| Artifact | File / Location |
|---|---|
| Test cases | `Database-Test-Cases.md` |
| SQL queries | `SQL-Test-Queries.sql` |
| Bug reports | `Bug-Reports.md` and Jira |
| Execution summary | `Test-Execution-Summary.md` |
| Screenshots | `test-results/screenshots/` |

---

## 8. Risks and Mitigation

### 8.1 Identified Risks

| Risk | Impact | Probability | Mitigation |
|---|---|---|---|
| Data inconsistency in Sakila | Medium | Low | Use the official MySQL Sakila download. |
| Query syntax errors | Low | Medium | Test queries incrementally. |
| Missing database constraints | High | Medium | Identify missing constraints through testing and document recommendations for production environments. |
| Incomplete test coverage | Medium | Low | Follow the structured test plan. |

### 8.2 Assumptions

- The Sakila database is properly installed and configured.
- MySQL Workbench functions correctly.
- The sample data represents realistic scenarios.
- Database constraints may not fully enforce all business rules in the Sakila sample database.

---

## 9. Deliverables

### 9.1 Test Artifacts

The project deliverables include:

- Test Strategy document — this document
- Test Cases documentation — `Database-Test-Cases.md`
- SQL query repository — `SQL-Test-Queries.sql`
- Test execution screenshots — 20 total
- Bug reports — `Bug-Reports.md` and Jira records
- Test execution summary — `Test-Execution-Summary.md`
- Database schema overview — `Database-Schema-Overview.md`
- Project README — `README.md`

### 9.2 Final Report Contents

The final report contains:

- Test execution metrics, including pass and fail rates
- Bug summary and severity breakdown
- Test coverage analysis
- Recommendations
- Lessons learned

---

## 10. Success Criteria

### 10.1 Project Success Metrics

| Metric | Success Criteria |
|---|---|
| Coverage | All 20 test cases executed |
| Documentation | Complete test documentation |
| Evidence | Screenshots available for all test cases |
| Defect tracking | Bugs properly documented |
| Quality | Professional, portfolio-ready deliverables |

### 10.2 Skills Demonstrated

- Manual database testing methodology
- SQL proficiency, including `SELECT`, `JOIN`, aggregate functions, and subqueries
- Data integrity validation
- Database constraint testing
- Stored procedure testing
- Bug identification and documentation
- Professional QA documentation
- Jira defect tracking

---

## 11. Test Execution Breakdown

| Activity | Estimated Time |
|---|---:|
| Test execution | 2–3 hours |
| Documentation | 1–2 hours |
| Bug investigation and reporting | Approximately 60 minutes |

---

## 12. References

- [MySQL 8.0 Documentation](https://dev.mysql.com/doc/)
- [Sakila Database Documentation](https://dev.mysql.com/doc/sakila/en/)
- SQL best practices — Industry standards for manual database testing

---

**Document prepared by:** Patibandla Yugala — ETL Test Engineer  
**Last Updated:** November 2026  
**Status:** Final — All testing completed
