# Test Execution Summary — P5 Database SQL Testing

> **Project:** P5 — Database SQL Testing  
> **Author:** Patibandla Yugala — ETL Test Engineer  
> **Database:** MySQL 8.0.45 — `sakila`  
> **Test duration:** 2–3 hours  
> **Execution date:** November 2026  
> **Status:** Final — Testing Complete

---

## Table of Contents

1. [Executive Summary](#1-executive-summary)
2. [Test Results Overview](#2-test-results-overview)
3. [Test Execution by Block](#3-test-execution-by-block)
4. [Bug Summary](#4-bug-summary)
5. [Test Coverage Analysis](#5-test-coverage-analysis)
6. [Environment Details](#6-environment-details)
7. [Test Execution Metrics](#7-test-execution-metrics)
8. [Quality Assessment](#8-quality-assessment)
9. [Recommendations](#9-recommendations)
10. [Lessons Learned](#10-lessons-learned)
11. [Skills Demonstrated](#11-skills-demonstrated)
12. [Conclusion](#12-conclusion)

---

## 1. Executive Summary

This document summarizes the test execution results for the P5 Database SQL Testing project. Manual testing was performed on the MySQL Sakila sample database using MySQL Workbench to validate data integrity, SQL query functionality, relationships, constraints, and stored procedures.

The project executed 20 test cases and achieved a **95% pass rate**. One medium-severity data integrity issue was identified: 42 films exist in the film catalog without corresponding inventory copies.

## 2. Test Results Overview

| Metric | Result |
|---|---:|
| Total test cases executed | 20 |
| Passed | 19 |
| Failed | 1 |
| Pass rate | **95%** |
| Bugs found | 1 |
| Bug severity | Medium |

---

## 3. Test Execution by Block

### Block 1 — Basic Data Validation

| Metric | Result |
|---|---:|
| Test cases | 5 |
| Passed | 5 |
| Failed | 0 |
| Pass rate | **100%** |

All basic data validation tests passed successfully. Database tables returned data correctly, counts were accurate, date formats were valid, payment amounts were positive, and email formats were consistent.

### Block 2 — JOINs & Relationships

| Metric | Result |
|---|---:|
| Test cases | 5 |
| Passed | 4 |
| Failed | 1 |
| Pass rate | **80%** |

Most relationship tests passed, validating many-to-many relationships, aggregations, and orphan-record checks. One data integrity issue was discovered: 42 films exist without inventory copies.

**Failed test:**

- **TC-009:** Film–Inventory relationship — films without inventory copies found.
- **Bug reference:** BUG-001.

### Block 3 — Constraints & Integrity

| Metric | Result |
|---|---:|
| Test cases | 4 |
| Passed | 4 |
| Failed | 0 |
| Pass rate | **100%** |

All constraint tests passed. Foreign key constraints are properly enforced. `NOT NULL`, `UNIQUE`, and `CHECK` constraints were tested and validated against the Sakila schema design; some constraints are intentionally not enforced in the sample database.

### Block 4 — Aggregate Functions

| Metric | Result |
|---|---:|
| Test cases | 3 |
| Passed | 3 |
| Failed | 0 |
| Pass rate | **100%** |

All aggregate function tests passed successfully. `COUNT()`, `SUM()`, `AVG()`, `MIN()`, and `MAX()` functions worked correctly with `GROUP BY` clauses.

### Block 5 — Stored Procedures

| Metric | Result |
|---|---:|
| Test cases | 2 |
| Passed | 2 |
| Failed | 0 |
| Pass rate | **100%** |

Both stored procedures tested — `film_in_stock` and `film_not_in_stock` — executed successfully and returned the expected results.

### Block 6 — Advanced Queries

| Metric | Result |
|---|---:|
| Test cases | 1 |
| Passed | 1 |
| Failed | 0 |
| Pass rate | **100%** |

The complex subquery test passed. Advanced SQL using nested subqueries and filtering worked correctly.

---

## 4. Bug Summary

**Total bugs found:** 1

### BUG-001 — Films Exist Without Inventory Copies

| Field | Details |
|---|---|
| Severity | Medium |
| Priority | Medium |
| Status | Open |
| Test case | TC-009 |
| Evidence | `TC-009_films_without_inventory_BUG.jpg` |

#### Description

42 films exist in the `film` table with zero inventory copies in the `inventory` table. These films appear in the catalog but cannot be rented, potentially creating a poor user experience.

#### Impact

Medium — 4.2% of the catalog (42 out of 1,000 films) is affected. Customers can search for these films but will not find them available for rental.

#### Sample Films Affected

- ALICE FANTASIA
- APOLLO TEEN
- ARGONAUTS TOWN
- ARK RIDGEMONT
- ARSENIC INDEPENDENCE
- 37 additional films

#### Recommendation

- Add inventory copies for these films; or
- Implement an availability flag; or
- Confirm that the records represent expected behavior for discontinued films.

---

## 5. Test Coverage Analysis

### 5.1 Areas Fully Tested

#### Data Validation

- Basic data retrieval and format validation
- Date and time formats
- Email formats
- Numeric data validation

#### SQL Operations

- `SELECT` queries with `WHERE` clauses
- `INNER JOIN` operations
- `LEFT JOIN` operations
- `GROUP BY` with aggregate functions
- Subqueries and nested queries
- `ORDER BY` and `LIMIT` clauses

#### Database Integrity

- Foreign key constraints
- Referential integrity
- Data consistency across tables
- Orphaned-record detection

#### Stored Procedures

- Procedure execution
- Input parameter handling
- Output parameter retrieval

### 5.2 Test Effectiveness

| Testing Area | Assessment | Result |
|---|---|---|
| Data integrity testing | Highly effective | Identified one data-quality issue affecting 42 films without inventory. |
| Constraint testing | Effective | Validated foreign key enforcement and confirmed schema behavior for other constraints. |
| Relationship testing | Effective | Validated JOIN operations and confirmed many-to-many relationships. |
| Stored procedure testing | Effective | Both procedures tested successfully. |

---

## 6. Environment Details

### 6.1 Database and Tools

| Component | Details |
|---|---|
| Database system | MySQL 8.0.45 |
| Testing tool | MySQL Workbench 8.0.40 |
| Test database | `sakila` — official MySQL sample database |
| Operating system | Windows — MySQL Workbench running on a local machine |

### 6.2 Database Statistics

| Metric | Count / Details |
|---|---:|
| Tables | Core transactional tables, including actor, film, customer, rental, payment, inventory, store, and staff |
| Total rentals | 16,044 |
| Total films | 1,000 |
| Total customers | 599 |
| Categories | 16 |

---

## 7. Test Execution Metrics

### 7.1 Time Investment

| Activity | Time |
|---|---:|
| Test execution | 2–3 hours |
| Bug investigation | Approximately 60 minutes |
| Documentation | 1–2 hours |
| **Total project time** | **Approximately 5–6 hours** |

### 7.2 Test Case Distribution

| Testing Area | Test Cases | Percentage |
|---|---:|---:|
| Basic validation | 5 | 25% |
| Relationships | 5 | 25% |
| Constraints | 4 | 20% |
| Aggregate functions | 3 | 15% |
| Stored procedures | 2 | 10% |
| Advanced queries | 1 | 5% |
| **Total** | **20** | **100%** |

### 7.3 Evidence Collected

- **Screenshots:** 20 — one per test case.
- **SQL queries:** 20 — documented in `SQL-Test-Queries.sql`.
- **Bug reports:** 1 — documented in Jira.

---

## 8. Quality Assessment

### 8.1 Strengths

**Data quality**

Overall data quality is good, with a 95% pass rate. Only one data integrity issue was identified.

**Schema design**

Foreign key constraints are properly implemented and enforced. Referential integrity is maintained across tables.

**Stored procedures**

Both tested procedures function correctly and return expected results.

**SQL functionality**

All tested SQL operations, including `SELECT`, `JOIN`, aggregate functions, and subqueries, work as expected.

### 8.2 Areas for Improvement

**Inventory management**

42 films lack inventory copies. This should be addressed by considering one or more of the following:

- Adding inventory records for these films.
- Implementing an availability flag.
- Removing unrentable films from customer-facing queries.

**Constraint coverage**

Although Sakila is a sample database, production systems should consider:

- A `NOT NULL` constraint on `customer.email`.
- A `UNIQUE` constraint on `customer.email`.
- A `CHECK` constraint requiring `payment.amount` to be positive.

---

## 9. Recommendations

### 9.1 Immediate Actions

- **Address BUG-001:** Decide whether to add inventory, implement availability flags, or document the behavior as expected.
- **Update documentation:** Document that 42 films are intentionally kept without inventory if this is the intended behavior.

### 9.2 Short-Term Improvements

- **Query optimization:** For customer-facing queries, filter out films with zero inventory.
- **Business rules:** Clarify and document business rules for films without inventory.

### 9.3 Long-Term Considerations

- **Availability view:** Create a database view that shows only rentable films.
- **Constraint enhancement:** Consider adding constraints for production systems, including `NOT NULL`, `UNIQUE`, and `CHECK`.
- **Automated testing:** Consider automating repetitive data validation tests.

---

## 10. Lessons Learned

### 10.1 Technical Lessons

**Schema verification is critical**

Initially, three additional potential bugs were identified related to constraints (TC-012, TC-013, and TC-014). Schema verification revealed that these were expected behaviors for the Sakila database. Always verify the schema design before declaring constraint-related defects.

**`LEFT JOIN` for data integrity**

Using `LEFT JOIN` with `NULL` checks is highly effective for finding orphaned records and data integrity issues.

**Aggregate functions with `HAVING`**

Combining `COUNT()` with a `HAVING` clause effectively identifies records with zero related records.

### 10.2 Process Lessons

**Screenshot everything**

Visual evidence for every test case is essential for documentation and portfolio demonstration.

**Query documentation**

Maintaining a separate SQL file containing all queries makes testing reproducible and supports clear documentation.

**Bug investigation**

Investigate apparent bugs thoroughly before reporting them as defects.

---

## 11. Skills Demonstrated

This project demonstrates the following skills:

- Manual database testing methodology
- SQL query proficiency (`SELECT`, `JOIN`, aggregate functions, and subqueries)
- Data integrity validation techniques
- Database constraint testing
- Stored procedure testing
- Bug identification and documentation
- Professional QA documentation
- Jira defect tracking
- MySQL Workbench proficiency
- Systematic test execution approach

---

## 12. Conclusion

The P5 Database SQL Testing project successfully executed 20 test cases with a **95% pass rate**. One data integrity issue was identified and documented. The testing validated that the Sakila database has generally good data quality, proper foreign key enforcement, and functional stored procedures.

The issue identified — 42 films without inventory copies — is a potential data-quality concern. It should be addressed either by adding inventory records or by implementing an availability flag system, subject to confirmation of the intended business rules.

All test artifacts have been documented, including test cases, SQL queries, screenshots, and bug reports. The project demonstrates manual database testing skills and professional QA documentation practices.

---

**Document prepared by:** Patibandla Yugala — ETL Test Engineer  
**Date:** November 2026  
**Status:** Final — Testing Complete
