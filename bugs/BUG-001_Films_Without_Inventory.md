## BUG-001 – Films Exist Without Inventory Copies

## 1. Bug Information

| Field | Details |
|---|---|
| Bug ID | BUG-001 |
| Summary | Films exist without inventory copies |
| Project | P5 – Database SQL Testing |
| Jira Project | `P5SQL` |
| Issue Type | Data Consistency Issue / Business Rule Violation |
| Severity | Medium (sample database context); potentially High in production |
| Priority | Medium |
| Status | Open |
| Test Case | TC-009 – Film-Inventory Relationship Validation |
| Found By (as recorded) | Artur Dmytriyev |
| Date Found (as recorded) | February 2026 |
| Document Author | Patibandla Yugala – ETL Test Engineer |
| Documentation Date | November 2026 |

## 2. Summary

The database contains **42 films** in the `film` catalog that have zero corresponding inventory copies. These films are present in the `film` table but have no matching records in the `inventory` table, meaning they cannot be rented through the inventory represented in the database.

This may be intentional in the Sakila sample database—for example, to represent discontinued or historical titles. However, if the business rule states that every catalog film must be rentable or explicitly marked as unavailable, the current data represents a business-rule gap.

This is a business-rule/data-consistency concern rather than a database corruption issue.

## 3. Environment

| Component | Details |
|---|---|
| Database | MySQL 8.0.45 |
| Database Name | `sakila` |
| Tables Affected | `film`, `inventory` |
| Tool | MySQL Workbench 8.0.40 |

## 4. Steps to Reproduce

1. Connect to the `sakila` database using MySQL Workbench.
2. Execute the following SQL query:

```sql
SELECT
    f.film_id,
    f.title,
    COUNT(i.inventory_id) AS total_copies
FROM film f
LEFT JOIN inventory i
    ON f.film_id = i.film_id
GROUP BY
    f.film_id,
    f.title
HAVING COUNT(i.inventory_id) = 0
ORDER BY f.title;
```

3. Review the results.
4. Observe that 42 films have `total_copies = 0`.

## 5. Expected Result

One of the following conditions should apply:

- Every film in the `film` table should have at least one inventory copy; or
- Films without inventory should be explicitly marked as unavailable or inactive; or
- Customer-facing catalog queries should exclude films that have no inventory, or clearly display them as unavailable.

**Assumed business rule:** The customer-facing catalog should display only rentable films or clearly identify films that are unavailable.

## 6. Actual Result

The query returns **42 films** with `total_copies = 0`. These films exist in the catalog but have no corresponding physical inventory records at any store.

**Validation note:** This impact assumes customer-facing catalog queries are based on the `film` table without filtering for inventory availability. If the application already filters catalog results by inventory, the user-facing impact is reduced and the issue may be limited to data housekeeping.

## 7. Sample Affected Records

| Film ID | Film Title | Inventory Copies |
|---:|---|---:|
| 14 | ALICE FANTASIA | 0 |
| 33 | APOLLO TEEN | 0 |
| 36 | ARGONAUTS TOWN | 0 |
| 38 | ARK RIDGEMONT | 0 |
| 41 | ARSENIC INDEPENDENCE | 0 |
| 87 | BOONDOCK BALLROOM | 0 |
| 108 | BUTCH PANTHER | 0 |
| 128 | CATCH AMISTAD | 0 |
| 144 | CHINATOWN GLADIATOR | 0 |
| 148 | CHOCOLATE DUCK | 0 |
| ... | 32 additional films | 0 |

**Total affected:** 42 out of 1,000 films (4.2% of the catalog).

## 8. Impact Analysis

### 8.1 Business Impact

- Customers may find films in the catalog but be unable to rent them.
- This can cause confusion and a poor customer experience.
- If the films are expected to be rentable, the missing inventory may represent potential lost rental revenue.
- The issue may indicate incomplete inventory setup or a gap in catalog-management rules.

### 8.2 Technical Impact

- There is a data consistency concern between the `film` and `inventory` tables.
- Catalog display logic may not account for films with no inventory.
- Missing inventory could be caused by incomplete migration or setup.
- Foreign-key relationships remain intact; this is not, by itself, a referential-integrity violation.

### 8.3 User Impact

**Medium** in the sample database context. In a production system, severity could be High if customers are shown unavailable films as rentable.

### 8.4 Store-Specific Consideration

The validation uses global inventory counts across all stores. Store-specific availability was not tested. A film may have inventory at Store 1 but none at Store 2. Production queries should therefore apply the appropriate store filter.

## 9. Root Cause Analysis

### Possible Causes

1. **Incomplete data migration:** Inventory records may not have been created for every film during database setup.
2. **Business rule:** Films may intentionally remain in the catalog as discontinued or historical titles.
3. **Missing inventory:** Physical copies may have been lost, damaged, or never purchased.
4. **Data-entry error:** A film may have been added to the catalog without completing the inventory-creation step.

### Most Likely Cause

The behavior appears consistent with the Sakila sample database, where catalog entries without physical inventory may be intentional to demonstrate different data scenarios.

However, if the assumed business rule requires all catalog films to be rentable or explicitly marked unavailable, this should be tracked as a business-rule consistency issue.

## 10. Recommendations

### 10.1 Immediate Actions

- Confirm with the product owner whether films without inventory are valid catalog records.
- Add an availability or active-status attribute if the business model requires explicit status tracking.
- Ensure customer-facing catalog queries handle films with zero inventory appropriately.

### 10.2 Short-Term Actions

- If the films are intended to be rentable, create the required inventory records.
- Document the business rules governing the relationship between catalog films and inventory.
- Review catalog queries and confirm that unavailable films are not presented as rentable.

### 10.3 Long-Term Actions

- Create a database view for films with inventory, if appropriate for the application.
- Add clear availability indicators to the user interface.
- Add validation to the film-creation workflow so inventory requirements are enforced where applicable.
- Include this relationship check in recurring data-quality testing.

## 11. Suggested Catalog Query

The following query returns films that have at least one inventory record for a specified store:

```sql
SELECT DISTINCT
    f.film_id,
    f.title
FROM film f
INNER JOIN inventory i
    ON f.film_id = i.film_id
WHERE i.store_id = ?;
```

Replace `?` with the store identifier or use a parameter in the application.

## 12. Workaround

A basic workaround is to filter out films that have no inventory records:

```sql
SELECT
    f.film_id,
    f.title,
    COUNT(i.inventory_id) AS available_copies
FROM film f
LEFT JOIN inventory i
    ON f.film_id = i.film_id
GROUP BY
    f.film_id,
    f.title
HAVING COUNT(i.inventory_id) > 0
ORDER BY f.title;
```

### Important Limitation

This query confirms only that inventory records exist. It does **not** establish that copies are currently available for rental. A production availability check may also need to consider:

- Copies currently rented out.
- Store-specific inventory distribution.
- Reserved or damaged inventory.
- Rental status and return records.

## 13. Evidence

**Evidence file:** `TC-009_films_without_inventory_BUG.jpg`

The evidence is expected to show the query results identifying films with zero inventory copies. Add the screenshot to the repository and update the path below if it is stored in a subfolder.

```text
evidence/TC-009_films_without_inventory_BUG.jpg
```

## 14. Related Test Cases

| Test Case | Description | Relevance |
|---|---|---|
| TC-009 | Film-Inventory relationship | Bug discovered during relationship validation |
| TC-006 | Actor-Film relationship | Validated film records in the catalog |
| TC-002 | Total films count | Confirmed 1,000 films in the database |
| TC-010 | Store-Manager relationship | Validated store data structure |

## 15. Additional Observations

- The issue was observed across the Sakila database.
- The 42 affected films contain valid values in other catalog columns, including title, description, and rating.
- The affected films span multiple categories and ratings.
- No clear pattern was identified in the films without inventory.
- Foreign-key relationships are intact; no orphaned inventory-to-film relationship was identified by this test.

## 16. Follow-Up Actions

- [ ] Confirm with the stakeholder whether zero-inventory catalog films are expected.
- [ ] Document the approved business rule.
- [ ] Review customer-facing catalog query behavior.
- [ ] Implement a data or application fix if required.
- [ ] Retest after the fix or business-rule clarification.
- [ ] Update the Jira ticket with the retest outcome.

## 17. Overall Bug Statistics

| Category | Count |
|---|---:|
| Total Bugs | 1 |
| Critical | 0 |
| High | 0 |
| Medium | 1 |
| Low | 0 |
| Data Consistency / Business Rule | 1 |
| Functional | 0 |
| Performance | 0 |
| Open | 1 |
| Fixed | 0 |

## 18. Testing Notes and Quality Assessment

- **Discovery method:** Systematic relationship testing using `LEFT JOIN` queries to identify films without corresponding inventory records.
- **Test coverage:** 20 test cases executed across 6 testing blocks.
- **Discovery block:** Block 2 – JOINs & Relationships.
- **Bug discovery rate:** 5% (1 bug across 20 executed test cases).

The finding indicates generally good data quality within the executed test scope, with one business-rule consistency concern. It does not establish database corruption.

## 19. Document Control

| Field | Details |
|---|---|
| Prepared By | Patibandla Yugala |
| Role | ETL Test Engineer |
| Project | P5 – Database SQL Testing |
| Jira Project | `P5SQL` |
| Last Updated | November 2026 |
| Document Status | Final – Bug documented and tracked |
| Jira Issue Status | Open |
