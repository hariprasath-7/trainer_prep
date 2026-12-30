# M2 — Relational Data and Database Design
**Tools:** PostgreSQL + draw.io  
Every question below matches your original M2 notes — short, visual, and easy to explain.

---

### 1) What is RDBMS?
- **Meaning:** Software that stores data in structured **tables** (rows & columns) and lets you manage it using **SQL**.
- **Examples:** PostgreSQL, MySQL, Oracle, SQL Server.
- **Say it in 1 line:** *"An RDBMS stores structured data in connected tables managed with SQL."*

---

### 2) What are the key features of RDBMS?
- Stores data in **tables** (rows + columns)
- Connects tables with **Primary Keys** & **Foreign Keys**
- Protects accuracy using **constraints** (`NOT NULL`, `UNIQUE`, `CHECK`)
- Runs powerful queries using **SQL**
- Supports safe **transactions** (ACID)
- Controls user **security / permissions**
- **Say it in 1 line:** *"Structured tables, keys, rules, SQL, transactions, and security."*

---

### 3) What is the relational model?
- **Meaning:** Organizing data into clean tables (**relations**) where:
  - **Relation** = table · **Tuple** = row (one record) · **Attribute** = column (one property) · **Domain** = allowed data type
  - tables link together via shared **ID columns (keys)**.

| customer_id | customer_name | city |
|---|---|---|
| C01 | Asha Textiles | Coimbatore |
| C02 | Kaveri Agro | Chennai |

- **Say it in 1 line:** *"The relational model organizes data into clean tables linked by shared keys."*

---

### 4) What is a Primary Key (PK)?
- **Meaning:** A column (or combo of columns) that **uniquely identifies every row** in a table.
- **2 Strict Rules:** Must be **UNIQUE** (no duplicates) and **NOT NULL** (never blank).
- **Types:** **Natural** (real-world ID like GST/email — can change), **Surrogate** (auto ID like `customer_id`, safer), **Composite** (2+ columns together, e.g., `(invoice_id, line_no)`).
- **Example:** `customer_id` in `customers` (`C01`, `C02` — never repeated, never empty).
- **Say it in 1 line:** *"A primary key is the unique, non-empty ID card for every row."*

---

### 5) What is a Foreign Key (FK)?
- **Meaning:** A column in one table that **points to the Primary Key** in another table.
- **Why?** Stops fake/broken links (**referential integrity**) — you can't create an invoice for customer `C99` if `C99` doesn't exist!

```text
customers (PK: customer_id)  ◄──  invoices (FK: customer_id)
  C01 | Asha Textiles               INV-1 | C01 | 50000
```

- **PostgreSQL `CREATE TABLE` with PK + FK:**
```sql
CREATE TABLE customers (
    customer_id VARCHAR(10) PRIMARY KEY,
    customer_name VARCHAR(100) NOT NULL
);

CREATE TABLE invoices (
    invoice_id VARCHAR(10) PRIMARY KEY,
    customer_id VARCHAR(10) NOT NULL REFERENCES customers(customer_id) ON DELETE RESTRICT,
    amount NUMERIC(12, 2) CHECK (amount >= 0)
);
```

- **Delete options:** `RESTRICT` (block delete — safest for finance), `CASCADE` (delete child rows too), `SET NULL` (clear the link).
- **Say it in 1 line:** *"A foreign key links a child row to a valid parent row."*

---

### 6) What is normalization?
- **Meaning:** Splitting one messy, repeated table into smaller, clean connected tables.
- **Why?** Less **duplicate data**, fewer **update mistakes**, cleaner maintenance.
- **Example:** If Asha Textiles changes city, you update **1 row** in `customers` instead of 500 invoice rows!
- **3 Anomalies it fixes:** **Insert** (can't add a new customer without an invoice), **Update** (changing city misses a row), **Delete** (deleting last invoice loses customer info).
- **Say it in 1 line:** *"Normalization removes duplicate data by splitting messy tables into clean, linked tables."*

---

### 7) Normalization to Third Normal Form (3NF)?
Start with one messy Excel-style table:

**Unnormalized (Bad — multiple items jammed into 1 cell):**
| inv_id | cust_id | cust_name | city | products |
|---|---|---|---|---|
| 101 | C01 | Asha | Coimbatore | Laptop, Mouse |

- **1NF (One value per cell):** Split repeating values into separate rows.  
  *(PK is now composite: `(inv_id, product)`)*
  | inv_id | product | cust_id | cust_name | city |
  |---|---|---|---|---|
  | 101 | Laptop | C01 | Asha | Coimbatore |
  | 101 | Mouse | C01 | Asha | Coimbatore |

- **2NF (No partial dependency on part of a composite PK):**  
  `cust_id`, `cust_name`, `city` depend **only on `inv_id`**, not on `product`! Split them out:
  - `invoices(inv_id PK, cust_id, cust_name, city)`
  - `invoice_items(inv_id FK, product)`

- **3NF (No transitive dependency: non-key → non-key):**  
  `cust_name` and `city` depend on **`cust_id`** (not directly on `inv_id`)! Split again:
  - `customers(cust_id PK, cust_name, city)`
  - `invoices(inv_id PK, cust_id FK)`
  - `invoice_items(inv_id FK, product)`

- **Easy memory hook:** *"Depend on **the key** (1NF), **the whole key** (2NF), and **nothing but the key** (3NF)."*

---

### 8) Entity Relationship Diagram (ERD)?
- **Meaning:** A visual blueprint of your tables (**entities**), columns (**attributes**), and links (**relationships**) — drawn in **`draw.io`** before writing SQL.

```mermaid
erDiagram
    CUSTOMER ||--o{ INVOICE : places
    INVOICE ||--|{ PAYMENT : receives
    CUSTOMER {
        string customer_id PK
        string customer_name
        string city
    }
    INVOICE {
        string invoice_id PK
        string customer_id FK
        date due_date
        decimal amount
    }
    PAYMENT {
        string payment_id PK
        string invoice_id FK
        decimal amount_paid
    }
```

- **3 Relationship Types:** `1 : 1` (user ↔ tax profile), `1 : N` (customer → invoices), `M : N` (invoice ↔ products → needs a middle/junction table like `invoice_items(invoice_id, product_id)`!).
- **`draw.io` Crow's Foot quick key:** `||` = exactly one · `o|` = zero or one · `|<` = one or many · `o<` = zero or many.
- **Say it in 1 line:** *"An ERD is the visual map of your database tables and how they connect."*

---

### 9) What is transactional (ACID)?
- **Meaning:** Grouping related database changes into **one single unit of work** — either **all succeed**, or **all cancel (rollback)**.
- **Bank transfer example (₹5,000 from A → B):**
  - **A — Atomicity:** Debit A + Credit B happen together, or neither happens.
  - **C — Consistency:** Rules/totals stay valid (no negative balance bug).
  - **I — Isolation:** Two simultaneous transfers don't overwrite each other.
  - **D — Durability:** Once `COMMIT` finishes, saved permanently even if power fails.
- **Say it in 1 line:** *"A transaction guarantees all-or-nothing safe updates via ACID."*

---

### 10) What are analytical systems (OLAP)?
- **Meaning:** Databases/warehouses built for **reading huge historical data**, running reports, and spotting business trends.
- **Example:** *"Compare total quarterly revenue across 5 regions over the last 3 years."*
- **Say it in 1 line:** *"OLAP systems analyze large historical datasets to support business decisions."*

---

### 11) Transactional (OLTP) vs Analytical (OLAP)
| Feature | OLTP (Transactional) | OLAP (Analytical) |
|---|---|---|
| **Purpose** | Run daily operations | Analyze history for decisions |
| **Design** | Normalized (**3NF**) | Denormalized (fewer joins) |
| **Queries** | Many tiny reads/writes | Few big `GROUP BY` / summary reads |
| **Example** | Banking app, checkout | Revenue dashboard, data warehouse |

- **Say it in 1 line:** *"OLTP runs the business today; OLAP studies the business over time."*

---

### 12) What is data quality?
- **Meaning:** How trustworthy and usable your data is.
- **Key Dimensions (with quick finance checks):**
  - **Accuracy:** Invoice says ₹50,000 — matches real deal (not ₹5,00,000 typo).
  - **Completeness:** No missing required fields (PAN/email isn't blank).
  - **Consistency:** Customer marked "Active" in both CRM and Billing.
  - **Uniqueness:** No duplicate invoices or customer rows.
  - **Validity:** Follows rules/format (date isn't `2026-13-45`, amount `>= 0`).
  - **Timeliness:** Fresh enough when needed (yesterday's trades ready by 9 AM).
  - **Reliability & Relevance:** Trustworthy over time and actually useful for the decision.
- **Say it in 1 line:** *"Data quality means data is accurate, complete, consistent, reliable, and useful."*

---

### 13) What is data governance?
- **Meaning:** The **rules, roles, and security** controlling how an organization manages its data safely.
- **Key parts:**
  - **Ownership (Stewardship):** Who is responsible if numbers look wrong?
  - **Access Control:** Only authorized roles see sensitive salary/bank data.
  - **Standards & Policies:** Agreed definitions (e.g., how we calculate "Net Revenue").
  - **Compliance & Security:** Following laws/privacy rules, masking **PII** (PAN/bank/email), tracking **data lineage** (where a number came from), and keeping audit logs.
- **Say it in 1 line:** *"Data governance is the set of rules and owners that keep data accurate, secure, and compliant."*
