# M3 — SQL Core
**Tools:** PostgreSQL + DBeaver Community Edition  
Every question below matches your original M3 notes — using one tiny sample table throughout!

**Sample Tables Used Below:**
`customers`
| customer_id | customer_name | city |
|---|---|---|
| C01 | Asha | Coimbatore |
| C02 | Kaveri | Chennai |
| C03 | Meera | Bengaluru |

`invoices`
| invoice_id | customer_id | amount | discount |
|---|---|---:|---:|
| I1 | C01 | 500 | 50 |
| I2 | C01 | 300 | NULL |
| I3 | C02 | 200 | 20 |

*(Notice: **C03 Meera** has **0 invoices** — great for learning joins & NULLs!)*

---

### 1) What is SQL?
- **Meaning:** **Structured Query Language** — the standard language to talk to relational databases (create tables, add/edit/delete data, ask questions).
- **Say it in 1 line:** *"SQL is the language we use to manage and query tables in a database."*

---

### 2) Why do we need SQL?
- Excel slows down or breaks with millions of rows and multiple users.
- SQL handles **large data safely**, pulls **exact answers fast**, and repeats cleanly for reports.
- **Say it in 1 line:** *"SQL lets us safely store, filter, and analyze large datasets quickly."*

---

### 3) What are the types of SQL?
| Type | Full Name | Commands | Purpose |
|---|---|---|---|
| **DDL** | Data Definition | `CREATE`, `ALTER`, `DROP`, `TRUNCATE` | Build/change table **structure** |
| **DML** | Data Manipulation | `SELECT`, `INSERT`, `UPDATE`, `DELETE` | Read/change **rows** |
| **DCL** | Data Control | `GRANT`, `REVOKE` | Manage user **permissions** |
| **TCL** | Transaction Control | `COMMIT`, `ROLLBACK` | Save or undo **transactions** |

- **Say it in 1 line:** *"DDL = structure, DML = data, DCL = access, TCL = transactions."*

---

### 4) What is `SELECT`?
- **Meaning:** Picks which **columns** to show from a table.
```sql
SELECT customer_name, city
FROM customers;
```
| customer_name | city |
|---|---|
| Asha | Coimbatore |
| Kaveri | Chennai |
| Meera | Bengaluru |
- **Say it in 1 line:** *"`SELECT` chooses which columns you want to see."*

---

### 5) What is `WHERE` (and operators)?
- **Meaning:** Filters **individual rows** before grouping.

| Operator | Meaning | Example |
|---|---|---|
| `=`, `<>`, `>`, `<`, `>=`, `<=` | Compare values | `amount >= 300` |
| `AND`, `OR`, `NOT` | Combine rules | `amount >= 300 AND customer_id = 'C01'` |
| `IN (...)` | Match any item in list | `city IN ('Chennai', 'Bengaluru')` |
| `BETWEEN a AND b` | Inclusive range | `amount BETWEEN 200 AND 500` |
| `LIKE` / `ILIKE` *(Postgres)* | Pattern match (`%` any chars, `_` 1 char) | `customer_name ILIKE 'a%'` |
| `IS NULL` / `IS NOT NULL` | Missing value check | `discount IS NULL` |

```sql
SELECT invoice_id, amount
FROM invoices
WHERE amount >= 300 AND customer_id = 'C01';
```
| invoice_id | amount |
|---|---:|
| I1 | 500 |
| I2 | 300 |
- **Say it in 1 line:** *"`WHERE` filters individual rows based on a condition."*

---

### 6) What is `ORDER BY`?
- **Meaning:** Sorts the output rows ascending (`ASC`, default) or descending (`DESC`).
```sql
SELECT invoice_id, amount
FROM invoices
ORDER BY amount DESC;
```
| invoice_id | amount |
|---|---:|
| I1 | 500 |
| I2 | 300 |
| I3 | 200 |
- **Handy extras:** Add **`LIMIT 2`** for "Top 2 rows", or **`NULLS LAST`** (`ORDER BY discount DESC NULLS LAST`) in PostgreSQL.
- **Say it in 1 line:** *"`ORDER BY` sorts the final result from low-to-high or high-to-low."*

---

### 7) What is `DISTINCT`?
- **Meaning:** Removes **duplicate rows** from the result.
```sql
SELECT DISTINCT customer_id
FROM invoices;
```
Output: `C01`, `C02` *(C01 appears once instead of twice)*.
- **Say it in 1 line:** *"`DISTINCT` removes duplicate values from the result."*

---

### 8) What are aggregate functions?
- **Meaning:** Crunch many rows into **one summary number**.
| Function | Does | Result on `invoices.amount` |
|---|---|---:|
| `COUNT(*)` | Counts all rows | `3` |
| `COUNT(discount)` | Counts non-NULL values only | `2` |
| `COUNT(DISTINCT customer_id)` | Counts unique non-NULL values | `2` |
| `SUM(amount)` | Adds values | `1000` |
| `AVG(amount)` | Average (skips `NULL`!) | `333.33` |
| `MIN(amount)` | Smallest | `200` |
| `MAX(amount)` | Largest | `500` |
- **Say it in 1 line:** *"Aggregate functions summarize many rows into a single number."*

---

### 9) What is `GROUP BY`?
- **Meaning:** Splits rows into buckets (like envelopes) and calculates an aggregate **for each bucket**.
```sql
SELECT customer_id, SUM(amount) AS total
FROM invoices
GROUP BY customer_id;
```
| customer_id | total |
|---|---:|
| C01 | 800 |
| C02 | 200 |
- **Rule:** Every non-aggregated column in `SELECT` must also be listed in `GROUP BY`.
- **Say it in 1 line:** *"`GROUP BY` groups matching rows together so you can summarize each group."*

---

### 10) What is `HAVING`?
- **Meaning:** Filters **groups AFTER `GROUP BY`** (because `WHERE` cannot filter `SUM()` / `COUNT()`!).
```sql
-- WHERE + HAVING working together
SELECT customer_id, SUM(amount) AS total
FROM invoices
WHERE amount >= 200         -- filter rows FIRST
GROUP BY customer_id
HAVING SUM(amount) > 500;   -- filter groups AFTER
```
Output: **`C01 | 800`** *(C02 is dropped because 200 ≤ 500)*.

> **SQL Order to Remember:** `FROM` → `JOIN` → `WHERE` (rows) → `GROUP BY` → `HAVING` (groups) → `SELECT` → `ORDER BY`
- **Say it in 1 line:** *"`WHERE` filters rows before grouping; `HAVING` filters groups after grouping."*

---

### 11) What is `JOIN`?
- **Meaning:** Combines columns from two (or more) tables using a matching column (like `customer_id`).
- **Types:** `INNER`, `LEFT`, `RIGHT`, `FULL OUTER`, `SELF`.
- **Say it in 1 line:** *"`JOIN` stitches related tables together side-by-side."*

---

### 12) What is `UNION`?
- **Meaning:** Stacks the results of two `SELECT` queries **on top of each other** (same columns & types).
  - `UNION` removes duplicates.
  - `UNION ALL` keeps duplicates (faster!).
```sql
SELECT customer_name FROM active_customers
UNION
SELECT customer_name FROM past_customers;
```
- **Say it in 1 line:** *"`JOIN` combines tables side-by-side; `UNION` stacks rows top-to-bottom."*

---

### 13) What is a `SUBQUERY`?
- **Meaning:** A query placed **inside** another query (`WHERE`, `FROM`, or `SELECT`) to feed it a value, list (`IN` / `EXISTS`), or mini-table.
```sql
SELECT invoice_id, amount
FROM invoices
WHERE amount > (SELECT AVG(amount) FROM invoices);
```
*(Inner query gives `333.33`, outer query returns `I1 | 500`.)*
- **Say it in 1 line:** *"A subquery is a query inside another query."*

---

### 14) What is `INNER JOIN`?
- **Meaning:** Keeps **ONLY** rows that match in **both** tables.
```sql
SELECT c.customer_name, i.invoice_id, i.amount
FROM customers AS c
INNER JOIN invoices AS i ON c.customer_id = i.customer_id;
```
| customer_name | invoice_id | amount |
|---|---|---:|
| Asha | I1 | 500 |
| Asha | I2 | 300 |
| Kaveri | I3 | 200 |
*(Meera C03 is dropped because she has no invoice!)*
- **Say it in 1 line:** *"`INNER JOIN` returns only matching rows from both tables."*

---

### 15) What is `LEFT JOIN`?
- **Meaning:** Keeps **ALL** rows from the **left** table, matching rows from right, and fills `NULL` when there's no match.
```sql
SELECT c.customer_name, i.invoice_id, i.amount
FROM customers AS c
LEFT JOIN invoices AS i ON c.customer_id = i.customer_id;
```
| customer_name | invoice_id | amount |
|---|---|---:|
| Asha | I1 | 500 |
| Asha | I2 | 300 |
| Kaveri | I3 | 200 |
| **Meera** | **NULL** | **NULL** |
- **Anti-join trick:** Add `WHERE i.invoice_id IS NULL` to find customers with **0 invoices** (`Meera`).
- **Say it in 1 line:** *"`LEFT JOIN` keeps every row on the left, even with no match on the right."*

---

### 16) What is `FULL JOIN` (`FULL OUTER JOIN`)?
- **Meaning:** Keeps **ALL** rows from **both** tables (`NULL` wherever the other side has no match).
- **Finance use:** **Bank reconciliation** — find bank rows missing from ledger AND ledger rows missing from bank!
```sql
-- Imagine invoice I4 exists with customer_id 'C99' (missing in customers)
SELECT c.customer_name, i.invoice_id
FROM customers AS c
FULL OUTER JOIN invoices AS i ON c.customer_id = i.customer_id;
```
| customer_name | invoice_id |
|---|---|
| Asha | I1 |
| Kaveri | I3 |
| **Meera** | **NULL** *(no invoice)* |
| **NULL** | **I4** *(no customer)* |
- **Say it in 1 line:** *"`FULL JOIN` keeps every row from both sides, showing NULL where unmatched."*

---

### 17) What is a `SELF JOIN`?
- **Meaning:** Joining a table **to itself** using two different aliases (`e` and `m`).

`employees`: `E1 Priya (manager: NULL)` · `E2 Karthik (manager: E1)` · `E3 Divya (manager: E2)`
```sql
SELECT e.emp_name AS employee, m.emp_name AS manager
FROM employees AS e
LEFT JOIN employees AS m ON e.manager_id = m.emp_id;
```
| employee | manager |
|---|---|
| Priya | NULL |
| Karthik | Priya |
| Divya | Karthik |
- **Say it in 1 line:** *"A `SELF JOIN` links rows inside the same table, like Employee → Manager."*

---

### 18) What is `NULL` handling?
- **Meaning:** `NULL` means **missing / unknown** — NOT `0` and NOT empty text.
- **3 Golden Rules:**
  1. Never write `= NULL` — always write **`IS NULL`** or **`IS NOT NULL`**.
  2. Replace missing values with **`COALESCE(discount, 0)`**; guard division-by-zero with **`NULLIF(x, 0)`** *(turns `0` into `NULL`)*.
  3. **`COUNT(discount)`** gives `2` (skips NULL); **`COUNT(*)`** gives `3` (counts every row)!
```sql
SELECT invoice_id, COALESCE(discount, 0) AS clean_discount
FROM invoices;
```
- **Say it in 1 line:** *"`NULL` means unknown — check with `IS NULL` and replace with `COALESCE()`."*

---

### 19) What is query readability?
- **Meaning:** Formatting SQL so any teammate (or future you!) can read it in 5 seconds:
  - `UPPERCASE` keywords (`SELECT`, `FROM`, `WHERE`)
  - One clause/column per line with clean indentation
  - Meaningful aliases (`c` for `customers`, not `t1`)
  - **DBeaver shortcuts:** `Ctrl + Shift + F` (auto-format) · `Ctrl + Enter` (run query) · `Ctrl + /` (toggle comment).
- **Say it in 1 line:** *"Clean indentation, uppercase keywords, and clear aliases make SQL easy to read and debug."*

---

### 20) What is query commenting?
- **Meaning:** Short notes ignored by SQL that explain **why** a filter or rule exists.
```sql
-- Single-line comment: skip cancelled bills per audit rule
/* Multi-line comment:
   Calculates billed total per customer */
```
- **Say it in 1 line:** *"Comments document the 'why' behind your query using `--` or `/* ... */`."*
