# M4 — SQL for Financial Datasets
**Tool:** PostgreSQL  
Every question below matches your original M4 notes — short, visual, with tiny runnable examples.

---

### 1) What is a Common Table Expression (CTE)?
- **Meaning:** A temporary named step created with `WITH` so big queries read neatly from **top to bottom**.
```sql
-- Chain 2+ CTEs with a comma
WITH paid_only AS (
    SELECT customer_id, amount FROM invoices WHERE status = 'PAID'
),
customer_totals AS (
    SELECT customer_id, SUM(amount) AS total
    FROM paid_only
    GROUP BY customer_id
)
SELECT * FROM customer_totals
WHERE total > 500;
```
- **Bonus:** A **Recursive CTE** (`WITH RECURSIVE`) walks hierarchies like manager trees or nested ledger accounts.
- **Say it in 1 line:** *"A CTE names an intermediate query step with `WITH` to keep complex SQL clean."*

---

### 2) What are Window Functions?
- **Meaning:** Calculate across related rows using **`OVER (...)`** **without collapsing rows** (unlike `GROUP BY`!).

| `GROUP BY` | Window Function (`OVER`) |
|---|---|
| Shrinks 10 rows → 3 summary rows | **Keeps all 10 rows** + adds a calculated column |

- Inside `OVER (...)`:
  - `PARTITION BY col` = reset calculation per group *(e.g., per customer)*
  - `ORDER BY col` = order rows inside that group
- **Important rule:** You **cannot** put a window function directly in `WHERE` — wrap it in a **CTE** first, then filter!
- **Say it in 1 line:** *"Window functions calculate totals, ranks, or previous-row values while keeping every row."*

---

### 3) What is `ROW_NUMBER()`?
- **Meaning:** Gives every row a **strictly unique sequence**: `1, 2, 3, 4...` (even if values tie!).
- **Use:** Removing duplicates, pagination, picking 1 latest record per customer.
```sql
-- Number each customer's invoices from highest to lowest
SELECT customer_id, invoice_id, amount,
       ROW_NUMBER() OVER (PARTITION BY customer_id ORDER BY amount DESC) AS row_num
FROM invoices;
```
- **Say it in 1 line:** *"`ROW_NUMBER()` gives every row a unique number: 1, 2, 3 — no ties."*

---

### 4) What is `RANK()`?
- **Meaning:** Ties get the **same rank**, and the next rank **skips a number**.

| amount | `ROW_NUMBER()` | `RANK()` | `DENSE_RANK()` *(bonus compare)* |
|---:|---:|---:|---:|
| 500 | 1 | **1** | 1 |
| 500 | 2 | **1** | 1 |
| 300 | 3 | **3** *(skipped 2!)* | 2 *(no gap)* |

- **Say it in 1 line:** *"`RANK()` gives tied rows the same rank and skips the next number."*

---

### 5) What is `LAG()`?
- **Meaning:** Peeks at the **previous row's** value (great for Month-over-Month change!).
```sql
SELECT month, revenue,
       LAG(revenue) OVER (ORDER BY month) AS prev_month_rev
FROM monthly_sales;
```
| month | revenue | prev_month_rev |
|---|---:|---:|
| Jan | 100 | **NULL** |
| Feb | 150 | **100** |
| Mar | 120 | **150** |
- **MoM Growth % formula:** `(revenue - prev) * 100.0 / NULLIF(prev, 0)` *(use `NULLIF` so dividing by 0 never crashes!)*
- **Say it in 1 line:** *"`LAG()` looks back at the previous row without needing a self-join."*

---

### 6) What is `LEAD()`?
- **Meaning:** Peeks at the **next row's** value (opposite of `LAG()`).
```sql
SELECT month, revenue,
       LEAD(revenue) OVER (ORDER BY month) AS next_month_rev
FROM monthly_sales;
```
| month | revenue | next_month_rev |
|---|---:|---:|
| Jan | 100 | **150** |
| Feb | 150 | **120** |
| Mar | 120 | **NULL** |
- **Say it in 1 line:** *"`LEAD()` looks forward at the next row without needing a self-join."*

---

### 7) What are running totals?
- **Meaning:** A **cumulative sum** that adds up step by step down the rows.
```sql
SELECT month, revenue,
       SUM(revenue) OVER (
           ORDER BY month
           ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW
       ) AS running_total
FROM monthly_sales;
```
| month | revenue | running_total |
|---|---:|---:|
| Jan | 100 | **100** |
| Feb | 150 | **250** *(100+150)* |
| Mar | 120 | **370** *(250+120)* |
- **Per-customer running total:** Add `PARTITION BY customer_id` before `ORDER BY`.
- **Tip:** Use `ROWS BETWEEN ...` (not default `RANGE`) so tied dates don't jump together!
- **Say it in 1 line:** *"A running total keeps adding each row to the sum so far using `SUM() OVER (ORDER BY ...)`."*

---

### 8) What is fiscal (year)?
- **Meaning:** A company's 12-month **financial reporting year** — may differ from Jan–Dec!
- **Example (India):** **April 1 → March 31** (so `2026-02-10` belongs to **FY2025-26**, `2026-04-10` belongs to **FY2026-27**).
```sql
SELECT invoice_date,
       CASE WHEN EXTRACT(MONTH FROM invoice_date) >= 4
            THEN 'FY' || EXTRACT(YEAR FROM invoice_date)::INT
            ELSE 'FY' || (EXTRACT(YEAR FROM invoice_date)::INT - 1)
       END AS fy_start,
       'Q' || (((EXTRACT(MONTH FROM invoice_date)::INT + 8) % 12) / 3 + 1) AS fy_quarter
FROM invoices;
```
- **Indian FY Quarters:** `Q1 = Apr–Jun` · `Q2 = Jul–Sep` · `Q3 = Oct–Dec` · `Q4 = Jan–Mar`.
- **Say it in 1 line:** *"A fiscal year is a company's 12-month accounting year (like Apr–Mar in India)."*

---

### 9) What is a calendar (table)?
- **Meaning:** A helper **date dimension table** (`dim_date`) with one row per day storing weekday, weekend, holiday, fiscal year, and fiscal quarter.
- **Why?** Lets analysts join once instead of repeating messy date formulas everywhere.

| date_val | day_name | is_weekend | fiscal_quarter |
|---|---|---|---|
| 2026-04-01 | Wednesday | FALSE | Q1 |
| 2026-04-04 | Saturday | TRUE | Q1 |

- **Say it in 1 line:** *"A calendar table stores date details like holidays and fiscal quarters for clean reporting."*

---

### 10) What is date logic?
- **Meaning:** Using SQL date functions to **extract parts, compare, and do math on dates**.
```sql
SELECT
    DATE_TRUNC('month', invoice_date)::DATE AS month_start,
    EXTRACT(YEAR FROM invoice_date)         AS yr,
    CURRENT_DATE - due_date                 AS days_overdue  -- returns integer days in PostgreSQL!
FROM invoices;
```
- **Say it in 1 line:** *"Date logic extracts parts, truncates to months, and computes day differences between dates."*

---

### 11) What are ageing buckets?
- **Meaning:** Grouping **unpaid invoices** by how many days overdue they are — helps finance chase the oldest money first!
```sql
SELECT
    CASE
        WHEN CURRENT_DATE <= due_date             THEN 'Not Due'
        WHEN CURRENT_DATE - due_date <= 30        THEN '01-30 Days'
        WHEN CURRENT_DATE - due_date <= 60        THEN '31-60 Days'
        WHEN CURRENT_DATE - due_date <= 90        THEN '61-90 Days'
        ELSE '90+ Days'
    END AS ageing_bucket,
    COUNT(*) AS bill_count,
    SUM(amount) AS total_due
FROM invoices
WHERE status = 'OPEN'
GROUP BY ageing_bucket;
```
| ageing_bucket | bill_count | total_due |
|---|---:|---:|
| 01-30 Days | 2 | 55000 |
| 61-90 Days | 1 | 70000 |
| 90+ Days | 1 | 80000 |
- **Note:** For partial payments, subtract `COALESCE(SUM(amount_paid), 0)` before bucketing.
- **Say it in 1 line:** *"Ageing buckets group overdue bills into bands like 0–30, 31–60, 61–90, and 90+ days."*

---

### 12) What is a cohort?
- **Meaning:** A group of customers who started in the **same time period** (e.g., all customers whose first order was in **January 2026**).
- **Why?** Tracks whether older vs newer groups stay active (**retention**).
- **Say it in 1 line:** *"A cohort is a group of customers who share the same starting period."*

---

### 13) What is cohort construction?
- **Meaning:** 3 simple steps in SQL:
  1. Find each customer's **first month** (`MIN(DATE_TRUNC('month', invoice_date))`).
  2. Calculate **months since start** (`0, 1, 2...`).
  3. **Count distinct customers** per `(cohort_month, month_index)`.

```sql
WITH active AS (
    SELECT customer_id,
           DATE_TRUNC('month', invoice_date)::DATE AS active_month
    FROM invoices
),
first_order AS (
    SELECT customer_id,
           MIN(active_month) AS cohort_month
    FROM active
    GROUP BY customer_id
)
SELECT f.cohort_month,
       (EXTRACT(YEAR FROM a.active_month)::INT - EXTRACT(YEAR FROM f.cohort_month)::INT) * 12
       + (EXTRACT(MONTH FROM a.active_month)::INT - EXTRACT(MONTH FROM f.cohort_month)::INT) AS month_index,
       COUNT(DISTINCT a.customer_id) AS customers
FROM active AS a
JOIN first_order AS f ON a.customer_id = f.customer_id
GROUP BY f.cohort_month, month_index
ORDER BY f.cohort_month, month_index;
```
| cohort_month | month_index | customers |
|---|---:|---:|
| 2026-01-01 | 0 *(start)* | 3 |
| 2026-01-01 | 1 *(next mo)* | 2 |
| 2026-02-01 | 0 *(start)* | 2 |
- **Say it in 1 line:** *"Cohort construction finds each user's start month, then counts how many return each month after."*

---

### 14) What is pivoting in SQL?
- **Meaning:** Flipping **rows into columns** for compact summary reports.
- In PostgreSQL (no built-in `PIVOT` keyword), use **`SUM(CASE WHEN ...)`** or **`FILTER (WHERE ...)`**:

```sql
SELECT
    city,
    -- PostgreSQL shorthand: FILTER (WHERE ...)
    COALESCE(SUM(amount) FILTER (WHERE status = 'PAID'), 0) AS paid,
    -- Standard SQL (works in every DB): SUM(CASE WHEN ...)
    SUM(CASE WHEN status = 'OPEN' THEN amount ELSE 0 END) AS open
FROM invoices AS i
JOIN customers AS c ON c.customer_id = i.customer_id
GROUP BY city;
```

| city | paid | open |
|---|---:|---:|
| Chennai | 600 | 200 |
| Coimbatore | 500 | 300 |

- **Say it in 1 line:** *"Pivoting flips category rows into side-by-side columns using conditional `SUM` / `FILTER`."*
