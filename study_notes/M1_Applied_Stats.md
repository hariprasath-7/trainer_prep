# M1 — Applied Statistics for Business
**Tools:** Microsoft Excel (Microsoft 365 web) / Google Sheets *(same formulas work in both!)*  
Every question below matches your original M1 notes — short, visual, and easy to explain.

---

### 1) What is statistics?
- **Meaning:** Collecting, organizing, summarizing, and analyzing data so we can make smart decisions instead of guessing.
- **Example:** Instead of saying *"sales feel low,"* a store checks 6 months of sales numbers to find which product actually dropped.
- **Say it in 1 line:** *"Statistics turns raw data into informed decisions."*

---

### 2) What are the types of statistics?
| Type | What it does | Finance example |
|---|---|---|
| **Descriptive** | Summarizes data you **already have** | "Last month's average invoice was ₹15,000." |
| **Inferential** | Uses a **small sample** to estimate the **whole group** | "From 100 audited bills, ~5% of all bills may be late." |

- **Say it in 1 line:** *"Descriptive tells what happened; inferential estimates what's true for the bigger group."*

---

### 3) What is descriptive? *(your #4)*
- **Meaning:** Describing a dataset clearly using summary numbers and charts — no guessing about unseen data.
- **Example:** A monthly report showing Total Revenue = ₹5L, Average Bill = ₹10k, Highest Bill = ₹80k.
- **Say it in 1 line:** *"Descriptive statistics summarizes the exact data in front of you."*

---

### 4) What is inferential? *(your #5)*
- **Meaning:** Checking a **sample** and using probability to draw careful conclusions about the **entire population**.
- **Example:** A bank checks 500 loans out of 50,000 to estimate overall default risk.
- **Say it in 1 line:** *"Inferential statistics uses a sample to make careful predictions about the whole population."*

---

### 5) Descriptive measures and distributions *(your #7)*

**A. Descriptive Measures**  
Use these 5 invoice amounts (₹ thousands): **`[10, 12, 12, 15, 101]`**

| Measure | Simple meaning | Result | Excel / Sheets Formula |
|---|---|---|---|
| **Mean** | Average (add all ÷ count) | `30` *(pulled up by 101!)* | `=AVERAGE(A1:A5)` |
| **Median** | Middle value when sorted | **`12`** *(not fooled by outlier)* | `=MEDIAN(A1:A5)` |
| **Mode** | Value that repeats most | `12` | `=MODE.SNGL(A1:A5)` |
| **Range** | Highest − Lowest | `101 - 10 = 91` | `=MAX(A1:A5)-MIN(A1:A5)` |
| **Variance** | Average squared spread from mean | `1578.5` *(sample)* | `=VAR.S(A1:A5)` |
| **Std Dev** | √Variance — spread in same unit (₹) | `39.7` *(sample)* | `=STDEV.S(A1:A5)` / `=STDEV.P(...)` |

> **Remember:** For money/salaries with huge outliers, **Median** is more honest than **Mean**. Use **`.S`** for a **sample** (default) and **`.P`** only when you have the **entire population**.

**B. Distributions (Shape of your data)**
| Distribution | Shape | Simple example |
|---|---|---|
| **Normal** | Symmetric bell curve (`Mean = Median = Mode`) — **68% / 95% / 99.7%** within 1 / 2 / 3 std devs | Heights, measurement errors |
| **Skewed** | Tail stretches to one side | Right-skewed: salaries/invoices (`Mean > Median`) · Left-skewed: easy exam scores (`Mean < Median`) |
| **Uniform** | All values equally likely (flat bar) | Rolling a fair dice (1–6) |
| **Binomial** | Count of Yes/No successes in `n` tries | How many of 20 customers pay on time? |

- **Excel quick check:** `=SKEW(A1:A5)` (`> 0` right-skewed, `< 0` left-skewed).
- **Say it in 1 line:** *"Measures summarize the center and spread; distributions show the shape of the data."*

---

### 6) What is sampling? *(your #8)*
- **Meaning:** Picking a smaller, representative group (**sample**) from a large group (**population**) so you don't have to study everyone.

| Method | How you pick | Example |
|---|---|---|
| **Random** | Everyone has an equal chance | Lottery draw of 50 customers |
| **Stratified** | Split into groups first, pick from each | Sample from Small, Medium, and Big clients |
| **Systematic** | Pick every *k*-th item in a list | Audit every 10th invoice |
| **Cluster** | Pick whole groups/locations at random | Audit all bills from 3 random branches |

- **Say it in 1 line:** *"Sampling studies a fair subset to save time while still representing the whole group."*

---

### 7) What is sampling error? *(your #9)*
- **Meaning:** The natural difference between your **sample result** and the **true population result** just because you didn't measure everyone.
- **Example:** True average bill across all 10,000 clients = ₹20,000. Your sample of 50 clients averages ₹19,400. Sampling error = **₹600**.
- **How to shrink it:** Use a **larger** sample and fair random sampling. *(A bigger sample does **NOT** fix **sampling bias**, e.g., surveying only happy customers.)*
- **Say it in 1 line:** *"Sampling error is the small gap between a sample and the real population."*

---

### 8) What is confidence intervals? *(your #10)*
- **Meaning:** A **range** of plausible values for the true population number, instead of one risky guess.
- **Example:** *"95% confident average overdue period is **24 to 32 days**."* (Better than just saying "28 days".)
- **What 95% really means:** If we repeated this sampling 100 times, about **95 of those ranges** would contain the true average. *(Avoid saying "95% chance the true mean is inside this one range.")*
- **Wider vs narrower:** Higher confidence (99% vs 95%) = **wider** range; bigger sample size = **narrower** range.
- **Excel / Sheets:** `=CONFIDENCE.T(0.05, STDEV.S(A2:A100), COUNT(A2:A100))` *(gives the ± margin around the mean)*.
- **Say it in 1 line:** *"A confidence interval gives a safe range that shows how certain our estimate is."*

---

### 9) What is hypothesis testing? *(your #11)*
- **Meaning:** A structured test to check if a result is **real** or just **random luck**.
- **2 Statements:**
  - **Null ($H_0$):** "Nothing changed / no effect" *(e.g., New reminder email does NOT reduce late bills).*
  - **Alternative ($H_1$):** "Something changed" *(e.g., New reminder email DOES reduce late bills).*
- **Simple rule (p-value):**
  - `p < 0.05` → Unlikely to be luck → **Reject $H_0$** (real effect).
  - `p >= 0.05` → Could just be luck → **Fail to reject $H_0$** (not enough proof — never say "proven true").
- **2 Possible Errors:**
| Error | Meaning | Finance example |
|---|---|---|
| **Type I** (False Positive) | Rejected a true $H_0$ | Flagging a genuine customer as fraud |
| **Type II** (False Negative) | Missed a false $H_0$ | Missing a real fraudster |
- **Excel / Sheets:** `=T.TEST(group1_range, group2_range, 2, 3)` *(gives the p-value directly)*.
- **Say it in 1 line:** *"Hypothesis testing tests whether a claim is backed by data or just random chance."*

---

### 10) What is chi-square? *(your #12)*
- **Meaning:** A test to check if **two category columns** are related (not numeric averages!).
- **Tiny Example:** Does *City* affect *Paid On Time / Late*?

| City | Paid On Time | Late |
|---|---:|---:|
| Chennai | 45 | 5 |
| Coimbatore | 30 | 20 |

- It compares **Observed counts** (what actually happened) vs **Expected counts** (if city didn't matter). *(Quick check: expected counts in each cell should usually be **≥ 5**.)*
- **Excel / Sheets:** Build the table with a **PivotTable**, then run `=CHISQ.TEST(observed_range, expected_range)`.
- **Say it in 1 line:** *"Chi-square checks if two categorical variables are actually connected."*

---

### 11) What is correlation? *(your #13)*
- **Meaning:** Measures how two numeric columns move together (**strength + direction**), from **`-1` to `+1`**.

| Value | Meaning | Finance example |
|---:|---|---|
| `+1` | Move up together perfectly | Hours billed vs consulting fees |
| `0` | No straight-line link | Customer ID vs invoice amount |
| `-1` | One goes up, other goes down | Interest rate vs bond price |

- **Excel / Sheets:** `=CORREL(A2:A50, B2:B50)`
- **Say it in 1 line:** *"Correlation tells how strongly two numbers move together, from -1 to +1."*

---

### 12) What is causation? *(your #14)*
- **Meaning:** One change **directly causes** the other change (true cause-and-effect).
- **Example:** Raising a product's price causes fewer customers to buy (verified by testing price change while keeping other things same).
- **Say it in 1 line:** *"Causation means A actually makes B happen."*

---

### 13) Difference between correlation and causation *(your #15)*
| Correlation | Causation |
|---|---|
| Two things move together | One thing directly **triggers** the other |
| Easy to spot (`=CORREL`) | Needs careful proof (like A/B test) |
| Can be fooled by a hidden 3rd factor | Rules out hidden factors |

- **Classic Example:** Ice cream sales and drowning both go up together (**correlated**). Ice cream does **not** cause drowning — **hot summer weather** causes both!
- **Say it in 1 line:** *"Things moving together doesn't prove one caused the other."*

---

### 14) What is an honest interpretation of a result? *(your #16)*
- **Meaning:** Explaining what the data shows **fairly** — including limits, missing data, outliers, and other possible reasons — without exaggerating.
- **Example:** *"Sales rose 20% in December — this correlates with our ad campaign, though holiday season also likely helped."*
- **Watch out for traps:** Cherry-picking date ranges, hiding small sample sizes, or cutting off chart y-axes to make tiny changes look huge.
- **Say it in 1 line:** *"Honest interpretation means reporting the truth, the uncertainty, and the limits — without overclaiming."*
