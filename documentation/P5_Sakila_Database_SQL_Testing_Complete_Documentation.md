# P5 – Database SQL Testing | Sakila Schema

**Author:** Patibandla Yugala – ETL Test Engineer  
**Database:** MySQL 8.0.45 (`sakila`)  
**Documentation date:** November 2026  
**Status:** Final

## Project overview

This repository documents the MySQL Sakila sample database schema used in the P5 Database SQL Testing project. Sakila represents a DVD rental store business model and is used here for SQL learning and testing.

Official documentation: https://dev.mysql.com/doc/sakila/en/

## Database at a glance

| Object / Data | Count |
|---|---:|
| Tables | 16 |
| Views | 7 |
| Stored procedures | 3 |
| Triggers | 6 |
| Films | 1,000 |
| Actors | 200 |
| Customers | 599 |
| Rentals | 16,044 |
| Payments | 16,049 |
| Inventory items | 4,581 |
| Stores | 2 |
| Staff | 2 |

## Documentation index

| File | Contents |
|---|---|
| [01-schema-and-tables.md](docs/01-schema-and-tables.md) | Database overview and core table descriptions |
| [02-relationships-and-constraints.md](docs/02-relationships-and-constraints.md) | One-to-many, many-to-many, one-to-one relationships and constraints |
| [03-database-objects.md](docs/03-database-objects.md) | Stored procedures, views and triggers |
| [04-testing-findings.md](docs/04-testing-findings.md) | Findings and observations recorded during testing |

## Key testing finding

**BUG-001 – Films Without Inventory:** 42 films in the `film` table have no corresponding records in `inventory` (4.2% of the 1,000-film catalog). Refer to the separate bug report for reproduction steps, impact analysis and recommendations.

## Repository structure

```text
P5-Sakila-Schema/
├── README.md
└── docs/
    ├── 01-schema-and-tables.md
    ├── 02-relationships-and-constraints.md
    ├── 03-database-objects.md
    └── 04-testing-findings.md
```

## Source

MySQL Sakila sample database documentation: https://dev.mysql.com/doc/sakila/en/


---

## Part 1 – Database Schema and Core Tables

## 1. Document information

| Field | Details |
|---|---|
| Project | P5 – Database SQL Testing |
| Author | Patibandla Yugala – ETL Test Engineer |
| Database | MySQL 8.0.45 – `sakila` |
| Date | November 2026 |
| Status | Final |

## 2. Introduction

This document describes the MySQL Sakila sample database schema used for testing in this project. Sakila represents a DVD rental store business model.

- **Database name:** `sakila`
- **Database type:** Relational (MySQL)
- **Purpose:** Sample database for learning and testing SQL operations
- **Version:** Official MySQL Sakila sample database
- **Source:** https://dev.mysql.com/doc/sakila/en/

## 3. Database statistics

| Metric | Count |
|---|---:|
| Tables | 16 |
| Views | 7 |
| Stored procedures | 3 |
| Triggers | 6 |
| Films | 1,000 |
| Actors | 200 |
| Customers | 599 |
| Rentals | 16,044 |
| Payments | 16,049 |
| Inventory items | 4,581 |
| Stores | 2 |
| Staff | 2 |

## 4. Core tables

### 4.1 `actor`

**Purpose:** Stores information about actors.

**Columns**
- `actor_id` – Primary key, auto-increment
- `first_name` – VARCHAR
- `last_name` – VARCHAR
- `last_update` – TIMESTAMP

**Relationship:** Many-to-many with `film` through `film_actor`.

**Records:** 200 actors.

### 4.2 `film`

**Purpose:** Stores information about films available in the catalog.

**Columns**
- `film_id` – Primary key, auto-increment
- `title` – VARCHAR
- `description` – TEXT
- `release_year` – YEAR
- `language_id` – Foreign key to `language`
- `original_language_id` – Nullable foreign key to `language`
- `rental_duration` – TINYINT, default 3 days
- `rental_rate` – DECIMAL, default 4.99
- `length` – SMALLINT, film duration in minutes
- `replacement_cost` – DECIMAL
- `rating` – ENUM: G, PG, PG-13, R, NC-17
- `special_features` – SET: Trailers, Commentaries, Deleted Scenes, Behind the Scenes
- `last_update` – TIMESTAMP

**Relationships**
- Many-to-many with `actor` through `film_actor`
- Many-to-many with `category` through `film_category`
- One-to-many with `inventory`

**Records:** 1,000 films.

### 4.3 `film_actor` – Junction table

**Purpose:** Links films to actors (many-to-many relationship).

**Columns**
- `actor_id` – Foreign key to `actor`
- `film_id` – Foreign key to `film`
- `last_update` – TIMESTAMP

**Primary key:** Composite (`actor_id`, `film_id`).

### 4.4 `category`

**Purpose:** Stores film categories.

**Columns**
- `category_id` – Primary key, auto-increment
- `name` – VARCHAR
- `last_update` – TIMESTAMP

**Relationship:** Many-to-many with `film` through `film_category`.

**Records:** 16 categories: Action, Animation, Children, Classics, Comedy, Documentary, Drama, Family, Foreign, Games, Horror, Music, New, Sci-Fi, Sports and Travel.

### 4.5 `film_category` – Junction table

**Purpose:** Links films to categories (many-to-many relationship).

**Columns**
- `film_id` – Foreign key to `film`
- `category_id` – Foreign key to `category`
- `last_update` – TIMESTAMP

**Primary key:** Composite (`film_id`, `category_id`).

### 4.6 `inventory`

**Purpose:** Stores physical inventory copies of films at stores.

**Columns**
- `inventory_id` – Primary key, auto-increment
- `film_id` – Foreign key to `film`
- `store_id` – Foreign key to `store`
- `last_update` – TIMESTAMP

**Relationships**
- Many-to-one with `film`
- Many-to-one with `store`
- One-to-many with `rental`

**Records:** 4,581 inventory items.

**Testing note:** Some films in `film` have zero inventory copies; see BUG-001.

### 4.7 `store`

**Purpose:** Stores information about physical store locations.

**Columns**
- `store_id` – Primary key, auto-increment
- `manager_staff_id` – Foreign key to `staff`
- `address_id` – Foreign key to `address`
- `last_update` – TIMESTAMP

**Relationships**
- One-to-one with `staff` (manager)
- One-to-many with `customer`
- One-to-many with `inventory`
- One-to-many with `staff`

**Records:** 2 stores.

### 4.8 `staff`

**Purpose:** Stores information about store staff members.

**Columns**
- `staff_id` – Primary key, auto-increment
- `first_name` – VARCHAR
- `last_name` – VARCHAR
- `address_id` – Foreign key to `address`
- `picture` – BLOB, staff photo
- `email` – VARCHAR
- `store_id` – Foreign key to `store`
- `active` – BOOLEAN
- `username` – VARCHAR
- `password` – VARCHAR
- `last_update` – TIMESTAMP

**Relationships**
- Many-to-one with `store`
- One-to-many with `rental`
- One-to-many with `payment`

**Records:** 2 staff members.

### 4.9 `customer`

**Purpose:** Stores customer information.

**Columns**
- `customer_id` – Primary key, auto-increment
- `store_id` – Foreign key to `store`
- `first_name` – VARCHAR
- `last_name` – VARCHAR
- `email` – VARCHAR, nullable, no UNIQUE constraint
- `address_id` – Foreign key to `address`
- `active` – BOOLEAN
- `create_date` – DATETIME
- `last_update` – TIMESTAMP

**Relationships**
- Many-to-one with `store`
- One-to-many with `rental`
- One-to-many with `payment`

**Records:** 599 customers.

**Testing note:** Email allows NULL and duplicate values because no UNIQUE or NOT NULL constraint is defined.

### 4.10 `rental`

**Purpose:** Stores rental transaction records.

**Columns**
- `rental_id` – Primary key, auto-increment
- `rental_date` – DATETIME, NOT NULL
- `inventory_id` – Foreign key to `inventory`
- `customer_id` – Foreign key to `customer`
- `return_date` – Nullable DATETIME
- `staff_id` – Foreign key to `staff`
- `last_update` – TIMESTAMP

**Relationships**
- Many-to-one with `inventory`
- Many-to-one with `customer`
- Many-to-one with `staff`
- One-to-one with `payment` (typically)

**Records:** 16,044 rentals.

**Testing note:** `return_date` can be NULL for unreturned items.

### 4.11 `payment`

**Purpose:** Stores payment transaction records.

**Columns**
- `payment_id` – Primary key, auto-increment
- `customer_id` – Foreign key to `customer`
- `staff_id` – Foreign key to `staff`
- `rental_id` – Nullable foreign key to `rental`
- `amount` – DECIMAL, no CHECK constraint in Sakila
- `payment_date` – DATETIME
- `last_update` – TIMESTAMP

**Relationships**
- Many-to-one with `customer`
- Many-to-one with `staff`
- One-to-one with `rental` (typically)

**Records:** 16,049 payments.

**Testing note:** The amount field allows negative values at database level because no CHECK constraint is enforced.

### 4.12 `address`

**Purpose:** Stores address information for customers, staff and stores.

**Columns**
- `address_id` – Primary key, auto-increment
- `address` – VARCHAR
- `address2` – Nullable VARCHAR
- `district` – VARCHAR
- `city_id` – Foreign key to `city`
- `postal_code` – Nullable VARCHAR
- `phone` – VARCHAR
- `last_update` – TIMESTAMP

**Relationships**
- Many-to-one with `city`
- One-to-many with `customer`
- One-to-many with `staff`
- One-to-many with `store`

### 4.13 `city`

**Purpose:** Stores city information.

**Columns**
- `city_id` – Primary key, auto-increment
- `city` – VARCHAR
- `country_id` – Foreign key to `country`
- `last_update` – TIMESTAMP

**Relationships:** Many-to-one with `country`; one-to-many with `address`.

### 4.14 `country`

**Purpose:** Stores country information.

**Columns**
- `country_id` – Primary key, auto-increment
- `country` – VARCHAR
- `last_update` – TIMESTAMP

**Relationship:** One-to-many with `city`.

### 4.15 `language`

**Purpose:** Stores language information for films.

**Columns**
- `language_id` – Primary key, auto-increment
- `name` – CHAR
- `last_update` – TIMESTAMP

**Relationships**
- One-to-many with `film` through `language_id`
- One-to-many with `film` through `original_language_id`

**Records:** 6 languages – English, Italian, Japanese, Mandarin, French and German.

## 5. Table inventory note

The source schema document reports 16 tables. The core-table descriptions above enumerate the 15 named tables documented in that source; the remaining table is not described there.


---

## Part 2 – Database Relationships and Constraints

## 1. One-to-many relationships

The following one-to-many relationships are documented for the Sakila database:

| Parent table | Child table |
|---|---|
| `store` | `customer` |
| `store` | `inventory` |
| `store` | `staff` |
| `film` | `inventory` |
| `customer` | `rental` |
| `customer` | `payment` |
| `inventory` | `rental` |
| `staff` | `rental` |
| `staff` | `payment` |
| `rental` | `payment` |
| `country` | `city` |
| `city` | `address` |
| `language` | `film` |

## 2. Many-to-many relationships

| Related tables | Junction table |
|---|---|
| `film` ↔ `actor` | `film_actor` |
| `film` ↔ `category` | `film_category` |

### Junction table keys

- `film_actor`: Composite primary key (`actor_id`, `film_id`).
- `film_category`: Composite primary key (`film_id`, `category_id`).

## 3. One-to-one relationship

- `store` → `staff` (manager relationship).

The rental and payment tables are also described as typically having a one-to-one relationship.

## 4. Foreign-key constraints

The Sakila database implements foreign-key constraints on relationship columns to maintain referential integrity.

| Table | Foreign-key relationship |
|---|---|
| `film_actor` | `actor_id` → `actor`; `film_id` → `film` |
| `film_category` | `film_id` → `film`; `category_id` → `category` |
| `inventory` | `film_id` → `film`; `store_id` → `store` |
| `rental` | `inventory_id` → `inventory`; `customer_id` → `customer`; `staff_id` → `staff` |
| `payment` | `customer_id` → `customer`; `staff_id` → `staff`; `rental_id` → `rental` |

**Testing result recorded:** All foreign-key constraints were properly enforced (TC-011).

## 5. Other constraints and observations

### NOT NULL constraints

The source schema notes limited NOT NULL constraints. The notable example listed is:

- `rental.rental_date` is NOT NULL.

Other fields allow NULL for flexibility in the sample database.

### UNIQUE constraints

The source schema notes limited UNIQUE constraints. Email fields do not have UNIQUE constraints.

### CHECK constraints

No CHECK constraints are enforced in the Sakila database according to the source document. Amount fields therefore allow negative values at database level.

> The source document notes that the limited constraints are intentional for a sample database; production systems would typically implement stricter constraints.

## 6. Relationship and data-quality observation

**BUG-001 – Films Without Inventory:** 42 films exist in `film` without corresponding records in `inventory`. This does not, by itself, indicate a foreign-key violation: the documented foreign key ensures that an inventory row references a valid film, but it does not require every film to have an inventory row.


---

## Part 3 – Database Objects

## 1. Stored procedures

The Sakila database includes three stored procedures.

### 1.1 `film_in_stock`

**Purpose:** Returns inventory IDs of available copies of a film at a specific store.

**Parameters**
- `IN p_film_id` – INT
- `IN p_store_id` – INT
- `OUT p_film_count` – INT

**Tested in:** TC-018.

### 1.2 `film_not_in_stock`

**Purpose:** Returns inventory IDs of rented copies of a film at a specific store.

**Parameters**
- `IN p_film_id` – INT
- `IN p_store_id` – INT
- `OUT p_film_count` – INT

**Tested in:** TC-019.

### 1.3 `rewards_report`

**Purpose:** Generates a report of customers eligible for rewards based on rental activity.

**Testing status:** Not tested in this project.

## 2. Views

The Sakila database includes seven views for common queries:

1. `actor_info`
2. `customer_list`
3. `film_list`
4. `nicer_but_slower_film_list`
5. `sales_by_film_category`
6. `sales_by_store`
7. `staff_list`

**Testing status:** Views were not tested in this project. The focus was on base tables and direct SQL queries.

## 3. Triggers

The Sakila database includes six triggers for automatic timestamp updates:

- `customer_create_date`
- `ins_film`
- `upd_film`
- `del_film`
- `payment_date`
- `rental_date`

**Testing status:** Triggers were not tested in this project.

## 4. Additional resources

- Official documentation: https://dev.mysql.com/doc/sakila/en/
- Download page: https://dev.mysql.com/doc/index-other.html

### Schema scripts

- `sakila-schema.sql` – Creates tables, views and procedures.
- `sakila-data.sql` – Populates data.


---

## Part 4 – Testing Findings and Schema Observations

## 1. Key data-integrity finding

### BUG-001 – Films Without Inventory

**Finding:** 42 films exist in the `film` table with zero corresponding inventory records.

- **Affected records:** 42 films
- **Catalog size:** 1,000 films
- **Percentage affected:** 4.2%
- **Related tables:** `film`, `inventory`
- **Related test case:** TC-009

This represents a potential user-experience issue if customer-facing catalog queries show films that cannot be rented. Refer to the separate BUG-001 report for the reproduction query, impact analysis, workaround and recommendations.

## 2. Schema design observations

### 2.1 Flexible constraints

Sakila uses minimal NOT NULL, UNIQUE and CHECK constraints to provide flexibility as a learning/sample database. Production systems would typically enforce stricter constraints.

### 2.2 Foreign keys

The source testing document records that foreign-key relationships are properly defined and enforced, maintaining referential integrity across the database.

### 2.3 Timestamp tracking

All tables include a `last_update` timestamp field for change tracking, as recorded in the source schema overview.

## 3. Core business-data flow

The documented relationships represent the following flow:

1. Countries contain cities.
2. Cities contain addresses.
3. Customers rent inventory through rental transactions.
4. Payments track rental transactions.
5. Films connect to actors and categories through many-to-many relationships.
6. Stores manage inventory and staff.

For the complete ER diagram, refer to the official Sakila documentation.

## 4. Testing scope summary

| Area | Source-documented status |
|---|---|
| Foreign-key constraints | Tested; all properly enforced (TC-011) |
| `film_in_stock` procedure | Tested (TC-018) |
| `film_not_in_stock` procedure | Tested (TC-019) |
| `rewards_report` procedure | Not tested |
| Views | Not tested |
| Triggers | Not tested |
| Base tables and direct SQL queries | Main focus of project |

## 5. Document control

| Field | Details |
|---|---|
| Project | P5 – Database SQL Testing |
| Prepared by | Patibandla Yugala – ETL Test Engineer |
| Date | November 2026 |
| Status | Final – Schema documented based on testing observations |

## 6. Reference

MySQL Sakila sample database: https://dev.mysql.com/doc/sakila/en/
