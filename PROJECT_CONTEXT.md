# Project Context

## Goal
Olist customer retention and delivery performance analytics (portfolio project for data analyst roles).
Business question: about 97% of customers buy only once. Why don't they return, and what can the business do about it?
Dataset: Olist Brazilian E-Commerce dataset (Kaggle), 99,441 orders, 2016-09-04 to 2018-10-17, 9 relational CSV files.
The ~97% one-time-buyer figure is CONFIRMED on the data (see Key findings).

## About me
- Applying for data-related roles for six months with no interview calls yet.
- Out of practice with Python, SQL, Power BI and Excel; using this project to rebuild fundamentals.
- Everything must be free of cost.
- Prefers one step at a time; fill-in-the-blank templates work well, then a review. Gets confused by long query chains and by being told to replace several cells: say exactly WHICH cell to edit and give only that cell's code. Prefer synthesis over more queries.
- Updates the README, this file and the Word notes once at the end of each working day.
- Lost interest in the project after the retention tests (16 Nov 2026). Wants to FINISH FAST with no extra steps, then start a second, more interesting project. Lean plan below. Must still be able to explain the project in interviews.
- Took a long break (26 Oct to 16 Nov 2026): after a break, re-run all notebook cells (Run All) before continuing.

## Tools
- Database: MySQL 8.0.43 (local server, Windows service); database name olist; MySQL Workbench for one-off tasks
- SQL client in VS Code: "Database Client" extension (publisher cweijan), free tier. Its CSV/XLSX export is a paid feature, so exports are done with a Python script. Connection name: olist_local, host 127.0.0.1, port 3306. Connection details are stored by VS Code outside the repo.
- Python 3.11 (Anaconda) in VS Code with Jupyter: pandas, numpy, matplotlib, seaborn, scikit-learn, scipy, xgboost, sqlalchemy, pymysql, python-dotenv
- Power BI Desktop, Excel
- Git + GitHub (repo: olist-retention-analytics, user: karanpatel9725-tech)
- OS: Windows; PowerShell terminal in VS Code
- AI assistants: Claude and ChatGPT (used alternately). Claude has no memory between chats; this file is the only carry-over.
- Walkthrough video (Phase 6): Loom free plan chosen (screen + camera). Limits when checked: 25 videos, 5 minutes each, 720p; verify at sign-up. OBS Studio is the fallback. Teams not used. Never show .env or passwords on screen.

## Project location
D:\VS\Olist Project\olist-retention-analytics

## Folder structure
data/raw, data/processed, sql, scripts, notebooks, dashboard, reports, images
Root files: README.md, PROJECT_CONTEXT.md, .env (git-ignored), .env.example, .gitignore, LICENSE
- sql/ holds SQL files only (numbered). scripts/ holds runnable Python files.
- Files so far: sql/01_create_tables.sql, 02_orphan_checks.sql, 03_add_foreign_keys.sql, 04_data_profiling.sql (13 queries), 05_business_questions.sql (19 queries); scripts/test_connection.py, load_data.py, export_for_excel.py; notebooks/01_cleaning_eda.ipynb, notebooks/02_retention_rfm.ipynb (analysis finished, closing summary written); images/er_diagram.png; reports/olist_excel_summary.xlsx
- sql/06_window_functions.sql (3 queries), notebooks/03_modeling.ipynb, dashboard/olist_dashboard.pbix (16.8 MB, committed) and images/dashboard_page1.png, dashboard_page2.png exist. The Power BI CSVs are exported by the last cells of notebooks 02 and 03 (no separate script).
- data/processed/ (CSVs git-ignored): the four Excel CSVs and orders_enriched.csv (99,441 rows x 18 columns, recreated by notebook 01).
- Personal interview-prep notes live in a Word file OUTSIDE the repo (olist_project_notes.docx), updated 2 Dec 2026 (rows for 26 Oct, 16 Nov, 17 Nov and 2 Dec).

## Conventions
- snake_case names; SQL files numbered (01_, 02_, ...); notebooks numbered (01_, 02_, ...)
- Use customer_unique_id (not customer_id) to identify customers
- Credentials live in .env (never committed, never pasted into chat or code); .env variables: DB_USER, DB_PASSWORD, DB_HOST, DB_NAME (optional DB_PORT, default 3306)
- Raw data in data/raw (never edited); cleaned data in data/processed
- Database: olist (utf8mb4, collation utf8mb4_0900_ai_ci)
- Run each Git command on its own line (commit and push separately); run commands from the repo folder
- Commit locally after each step; push once at the end of a step group or session (user's preference from 16 Nov).
- In the Database Client extension, select the whole query (for CTEs, from WITH to the final semicolon) before clicking Run.
- Comment lines must start with "--"; check for leftover blanks before running.
- Avoid SQL reserved words as aliases (for example "or"); use o, c, oi, r.
- Orphan-check pattern: child table on the left, LEFT JOIN parent, WHERE parent column IS NULL.
- Never join order_items and order_payments directly (rows multiply); aggregate each to one row per order first.
- In pandas, after every merge check the row count (99,441) and that order_id is unique; reconcile new numbers against the SQL results.
- ALWAYS filter order_status == 'delivered' before using is_late, delivery_days or delay_days: 6 canceled orders have a delivery date, so is_late is filled for them.
- Each query and chart is followed by an INSIGHT comment with real numbers; check the customer count next to every percentage; "slow" (days) is not "late" (after the promised date).
- Statistical tests: report the effect size next to the p-value (p of 0.0 is written "p < 0.001"); say association, not cause.
- Heatmaps: mask months that have not happened yet as NaN (not 0); keep every month column (reindex) so true zeros are not hidden; cap the colour scale just above the highest value.
- Close Excel before committing (its ~$ lock file); ~$* is in .gitignore.

## Roadmap (lean plan agreed 16 Nov 2026)
- Phase 0: Setup - DONE
- Phase 1: SQL and Excel fundamentals - DONE (19 business queries, Excel summary; pivot tables skipped; Query 20 on late sellers deferred to the dashboard)
- Phase 2: Python cleaning and EDA - DONE (notebook 01: analysis table, five charts)
- Phase 3: Cohort retention, RFM, delivery impact with hypothesis tests - DONE (notebook 02, Steps 16-18). SQL window functions (Step 19) - DONE (sql/06, 3 queries).
- Phase 4 (LEAN): DONE. Notebook 03: logistic regression, random forest, permutation importance, limitations, category chi-square test, answer to the business question. Skipped XGBoost, K-Means, SHAP.
- Phase 5 (LEAN): DONE. 2-page Power BI dashboard (1 The problem, 2 The drivers), DAX measures, no relationships and no slicers (on purpose). Skipped drill-through.
- Phase 6 (LEAN): README case study, 1-page business summary, 2-minute video, resume and LinkedIn update.

## Current status
- Last updated: 2 Dec 2026. Phases 0-5 are done. Current phase: Phase 6 packaging (lean).
- Done since the last update: exported rfm_segments.csv, cohort_retention.csv (long format, 210 rows) and category_repeat.csv (21 rows) from notebooks 02 and 03; loaded four CSVs into Power BI; DAX measures; page 1 (committed 17 Nov, dff8144) and page 2 (committed and pushed 2 Dec); screenshots in images/.
- Confirmed pushed: git status showed main in sync with origin/main after the page 2 commit (2 Dec). NOT yet committed: README and this file (updated 2 Dec). The Word notes live outside the repo.
- Remaining: README final pass (read it once), 1-page business summary PDF in reports/, requirements.txt, 2-minute video (Loom), resume bullets, LinkedIn post. Then start the second, more interesting project.

## Notebook 01 (notebooks/01_cleaning_eda.ipynb)
- Loads orders, customers, order_items, order_payments, order_reviews, products, sellers, product_category_translation via SQLAlchemy and .env; every row count matches MySQL.
- reviews_latest: latest review per order (sort by order_id, review_creation_date desc, review_answer_timestamp desc; keep first): 98,673 rows.
- orders_enriched (one row per order, 99,441 x 18): the 8 orders columns plus customer_unique_id, customer_state, review_score, delivery_days, delay_days (whole calendar days, like MySQL DATEDIFF), is_late (full date-time test; NaN if not delivered), order_value and n_items (NaN for orders without items), order_number and person_total_orders (canceled and unavailable orders excluded, so NaN for them).
- Reconciled with SQL: delivered with a date 96,470; average delivery 12.5 days; late 8.1%; delivered revenue 15,419,773.75; AOV 159.83; orders kept 98,207; people 94,990; repeat buyers 2,888 (3.04%).
- Charts: monthly revenue, delivery-time histogram, review-score distribution, top 10 states, top 10 categories; each with an insight cell.

## Notebook 02 (notebooks/02_retention_rfm.ipynb)
- Loads data/processed/orders_enriched.csv with dates parsed. Variables: orders; first (order_number == 1, one row per person); cohort_size; valid (98,207 orders with order_number, plus order_month, cohort_month, months_since_first); active; retention; rfm; summary; d; f; table; state.
- Cohorts: cohort_month = month of first valid order. Window 2017-01 to 2018-08 (20 cohorts, 94,697 people). 2016 cohorts: 2, 290 and 1 people. No cohort exists for 2018-09 or 2018-10 (cause not checked).
- Retention matrix: active people / cohort size x 100. In the retention cell, active is cut to the window, reindexed to months 0-19 (fill 0), and months that have not happened yet are set to NaN. (The raw active matrix has columns 0-17, 19, 20: month 18 is missing because nobody ordered then, and month 20 comes from 2016 cohorts; the reindex fixes both.) Heatmap drops month 0 and uses vmax = 1.0.
- RFM: snapshot = last valid order + 1 day = 2018-09-04 09:06:57. recency_days = days since last order; frequency = orders; monetary = sum of order_value over all valid orders (includes valid orders not yet delivered). r_score and m_score are quintiles via rank(method="first") (18,998 people each; ties split by row order); f_band = 1 / 2 / 3+.
- Segment rules (my own, not a standard; first match wins): Champions = repeat buyer and r_score >= 4; Loyal = other repeat buyers; New customers = one order and r_score >= 4; At risk = one order, r_score 2-3 and m_score >= 4; About to lose = one order, r_score 2-3, lower spend; Lost = one order, r_score 1.
- Mann-Whitney: delivered orders only (order_status == 'delivered'), with review and is_late; two-sided.
- Chi-square (scipy chi2_contingency, default continuity correction on 2x2) on f = first orders that are delivered with is_late not null (85,698 on time + 7,595 late = 93,293 people); repeat = person_total_orders > 1. Robustness: first orders from 2017-01-01 to before 2018-03-01 (6+ months to return). Review-score test: f with a review score (92,678 people), Cramer's V as effect size.
- State table: f grouped by customer_state, kept if 500+ customers (17 states, 90,835 customers); late_pct and repeat_pct.
- Closing summary markdown cell at the end (written 16 Nov).

## Notebook 03 (notebooks/03_modeling.ipynb)
- Loads orders_enriched.csv (same loader as notebook 02). m = first orders (order_number == 1), delivered, is_late not null, purchase date from 2017-01-01 to before 2018-03-01 (6+ months to return): 55,227 people, 2,220 repeat buyers (4.02%); target repeat = person_total_orders > 1.
- Features (first-order only, no leakage): order_value, n_items, delivery_days, delay_days, is_late, review_score (409 missing, median-imputed inside the pipeline), customer_state (one-hot). Scaler and imputer are inside the sklearn Pipeline.
- Split: 80/20 stratified, random_state 42 (44,181 train, 11,046 test, 444 repeat buyers in test).
- Logistic regression (class_weight balanced): ROC-AUC 0.539; repeat class precision 0.044, recall 0.541, F1 0.081; accuracy 50.9% (always-no baseline 95.98%).
- Random forest (300 trees, min_samples_leaf 50, balanced_subsample): ROC-AUC 0.533. The 0.006 gap is within noise; neither is better.
- Permutation importance (roc_auc, 10 repeats, random forest): delay_days 0.0059 (std 0.0054), review_score 0.0044 (0.0052), n_items 0.0042 (0.0077), order_value 0.0040 (0.0080), is_late 0.0017 (0.0017), delivery_days 0.0012 (0.0044), customer_state -0.0074 (0.0137). All within about one std of zero: no feature clearly matters; not ranked.
- Category chi-square: Query 19 output pasted into the notebook (21 rows: 20 categories with 1,000+ customers plus a blank-category group of 1,377 customers); repeat counts rebuilt as customers x rate (each uniquely recovered). 84,144 customers, 2,555 repeat (3.04%); chi2 279.4, dof 20, p < 0.001; Cramer's V 0.058. Fashion bags vs the rest: 5.91% (102 of 1,726) vs 2.98% (2,453 of 82,418), p < 0.001; the other categories still differ without fashion bags (p < 0.001).
- Last cells: limitations of the model, and "Answer to the business question" (5 findings, recommendations, size-of-the-prize illustration: 1-point rise = about 950 repeat buyers, about 151,800 revenue at AOV 159.83, assumptions stated).

## SQL window functions (sql/06_window_functions.sql; run with USE olist; at the top)
- Query 1 ROW_NUMBER per customer_unique_id by purchase time, canceled/unavailable excluded: 98,207 orders, 94,990 people, 94,990 first orders, 3,217 repeat orders.
- Query 2 LAG: 3,217 repeat orders from 2,888 people; average gap 78.9 days (DATEDIFF, calendar dates); same date 930, 1-30 days 696, over 30 days 1,591 (sum 3,217). Same-date orders may be split baskets (not checked).
- Query 3 running total of delivered revenue (price + freight) by month: ends at 15,419,773.75 in 2018-08 (no delivered orders in 2018-09/10); 2017-11 peak 1,153,364.20 (7,289 orders).

## Power BI dashboard (dashboard/olist_dashboard.pbix, 16,790,625 bytes)
- Data: four CSVs from data/processed/ loaded with Get data > Text/CSV: orders_enriched (99,441 rows), rfm_segments (94,990), cohort_retention (210; cohort_month set to Text, months_since_first whole number), category_repeat (21). NO relationships between tables (on purpose), NO slicers (a slicer would filter some charts and not others). The file stores a fixed path to data/processed.
- Calculated column Order Month = FORMAT(order_purchase_timestamp, "YYYY-MM"). Calculated column Delivery Status (Late / On time / blank for non-delivered or no delivery date).
- Measures: Total Customers (distinct customer_unique_id with order_number not blank: 94,990); Repeat Customers (person_total_orders > 1: 2,888); Repeat Rate (3.04%); Delivered Revenue (order_status = delivered: 15,419,773.75); On-Time Delivery % (numerator and denominator both NOT ISBLANK(is_late); about 91.9%); Delivered Orders (with date) (96,470); Late Delivery % (is_late = 1; about 8.1%); Avg Review Score; People % and Spend % (RFM, share of total using ALL(rfm_segments)).
- Page 1 "1 The problem": title "Why don't customers come back? 97% of customers buy only once"; five cards (display units None); line chart of Delivered Revenue by Order Month, sorted by month (title: revenue grew through 2017 and was flat in 2018).
- Page 2 "2 The drivers": (a) late delivery % by customer_state, filtered to states with 500+ delivered orders (17 states: MA 19.67, CE 15.32, BA 14.04, RJ 13.47, PA 12.37, ES 12.23, MS 11.55, PB 11.03, PE 10.80, SC 9.76, GO 8.18, RS 7.15, DF 7.07, MT 6.77, SP 5.89, MG 5.61, PR 5.00); (b) average review score by Delivery Status: on time 4.29, late 2.57; (c) repeat_rate_pct by category (21 bars incl. "(no category)"); (d) People % and Spend % by RFM segment (At risk 14.89% / 26.52%).
- Not built: a cohort retention chart (the table is loaded but unused), slicers, drill-through, relationships.
- Fixes made along the way: cards were bar charts; line chart was sorted by revenue; cohort_month became a date; blank = 0 in DAX (needed NOT ISBLANK in the numerator); category label decimals set to 2; pasted formulas must replace the default "Measure =" text.
- Commit the .pbix sparingly (each commit stores another ~16 MB copy); it has been committed twice.

## Key decisions (with reasons)
- MySQL chosen because MySQL Workbench was already installed. Requires 8.0+ for CTEs and window functions.
- Credentials in .env so the public repo never exposes passwords.
- Tables created with explicit SQL for proper types and keys; CSVs loaded with pandas to_sql.
- Misspelled source columns product_name_lenght and product_description_lenght renamed to ..._length in the loader.
- order_reviews has no primary key: neither review_id nor order_id is unique.
- Raw CSVs and data/processed/*.csv are git-ignored (size, GitHub 100 MB limit, Kaggle terms).
- Cohort analysis window: 2017-01 to 2018-08 (20 months). 2016 and 2018-09/10 are incomplete.
- REVENUE = SUM(price + freight_value) from order_items, delivered orders only. order_payments is used only for payment-type questions.
- Delivery and review analysis: status = 'delivered' AND order_delivered_customer_date IS NOT NULL. Late = delivered after order_estimated_delivery_date (full date and time).
- Reviews: one per order, the latest by review_creation_date (tie-break review_answer_timestamp); join reviews on order_id only.
- Repeat buyer = person (customer_unique_id) with 2+ orders excluding canceled and unavailable. "First order" = earliest such order. Category of a customer = category of the first item of the first order.
- order_value stays NaN (not 0) for the 775 orders without items (unavailable 603, canceled 164, created 5, invoiced 2, shipped 1; none delivered).
- Stopped writing business queries at 19; results synthesised in the Excel summary and notebook 01.
- Excel results are exported with scripts/export_for_excel.py (copies of Queries 7, 9, 15 and 19); the workbook is committed (about 51 KB).
- The server also holds unrelated databases (abc, atliq_tshirts, companydb, emp, mysql, parks_and_recreation, sakila, std, world). Never modify them.
- RFM Frequency uses fixed bands (1, 2, 3+) because 96.96% of people have one order; Recency and Monetary use quintiles. Segment rules are my own choice and are stated in the notebook.
- Mann-Whitney (not a t-test) for review scores: whole numbers 1-5, heavily piled at 5 and skewed. Effect size reported as the probability that a random on-time order scores higher than a random late one (ties as half).
- Repeat-rate gaps tested with chi-square; the robustness check uses first orders with 6+ months to return because late-in-period customers had less time to come back.
- Dashboard reads CSV files (not MySQL) so it opens without the database; no relationships and no slicers by design; the .pbix is committed sparingly.
- Lean plan (16 Nov 2026): skip XGBoost, K-Means, SHAP, drill-through and a third dashboard page; keep 3 window-function queries, logistic regression + random forest, a 2-page Power BI dashboard, README, 1-page summary, 2-minute video. Reason: the user lost interest and must be able to explain the project.

## Key findings so far (all computed from the data)
Profiling (sql/04):
- 99,441 orders, 2016-09-04 to 2018-10-17. 2016 nearly empty (November missing); real volume from 2017-01; peak 2017-11; 2018-09/10 tiny (16 and 4).
- Status: delivered 96,478 (97.0%); shipped 1,107; canceled 625; unavailable 609; invoiced 314; processing 301; created 5; approved 2.
- 8 delivered orders have no delivery date; 6 canceled orders have one (cause unknown; confirmed again in notebook 02). In orders, order_approved_at is missing for 160 and order_delivered_carrier_date for 1,783 (not investigated, not used).
- Reviews: 99,224 rows, 98,410 distinct review_id, 98,673 distinct order_id; 768 orders without a review; 547 orders have more than one review (202 with differing scores); some review_ids shared across a customer's orders.
- customer_id is created per order: 99,441 customer_id vs 96,096 people.
- Orders per person (all statuses): 93,099 of 96,096 (96.88%) have exactly 1 order. Excluding canceled/unavailable: 92,102 of 94,990 (96.96%); 2,888 people (3.04%) ordered more than once.

Business questions (sql/05):
- Revenue (price + freight, delivered): 15,419,773.75 across 96,478 orders; AOV 159.83. Payments total 15,422,461.77 (gap 2,688.02, 0.017%). 299 of 96,477 comparable orders differ by more than 0.01; one delivered order (bfbd0f9b...) has no payment row.
- Monthly: 127,482.37 (2017-01) to peak 1,153,364.20 (2017-11, 7,289 orders); 2018-01 to 2018-08 flat at 966,168.41 to 1,132,878.93.
- Categories: health_beauty 9.2% (1,412,089.53), watches_gifts 8.2%, bed_bath_table 7.9%, sports_leisure 7.3%, computers_accessories 6.7%; top 10 = 62.4%.
- Payments: credit_card 78.5%, boleto 18.0%, voucher 2.2%, debit_card 1.4%.
- States by customer location: SP 37.4% (5,769,703.15), RJ 13.3%, MG 11.8% (62.5% together); top 10 = 87.4%.
- Delivery (96,470 orders): 12.5 days vs 24.4 promised; 8.1% late. Late share: AL 23.9%, MA 19.7%, PI 16.0%, CE 15.3%, SE 15.2%, BA 14.0%, RJ 13.5%; SP 5.9%. Small samples (RR, AP, AC, AM) unreliable.
- Review score (95,824 reviewed delivered orders): on time 4.29 (88,163); late 2.57 (7,661). By band: up to 3 days 3.59; 4-7 days 2.10; over 7 days 1.70.
- Repeat rate by first-order delivery (93,291 customers): on time 3.07% (85,697); late 2.52% (7,594). 96.93% of on-time first-order customers also never returned.
- Repeat rate by first-order review score (92,683 customers): 1 star 2.92%; 2: 2.75%; 3: 2.94%; 4: 2.78%; 5: 3.14%. Range 0.39 points.
- Repeat rate by state of first order (17 states with 500+ customers): RJ 3.37% highest, CE 1.62% lowest; overall 3.04%.
- Repeat rate by first-item category (21 rows, 1,000+ customers each): fashion_bags_accessories 5.91% highest, electronics 1.65% lowest; range 4.26 points. health_beauty 2.79% and watches_gifts 2.14% are below the 3.04% average.

EDA (notebook 01):
- Delivery time (96,470 delivered orders): median 10 days, mean 12.5, std 9.6, 75% within 16 days, max 210; 298 orders (about 0.3%) took more than 60 days.
- Review scores (95,832 reviewed delivered orders, average 4.16): 1 star 9.8%, 2 stars 3.0%, 3 stars 8.3%, 4 stars 19.7%, 5 stars 59.2%. (95,832 does not match 95,824 in SQL and notebook 02; not reconciled.)
- Top 10 states and top 10 categories match SQL Queries 11 and 8.

Cohort retention (notebook 02):
- 94,990 people have a first valid order; 2,888 (3.04%) ordered again. 98,207 valid orders, so 3,217 repeat orders (about 1.11 per repeat buyer); 1,273 of them (39.6%) fall in the same calendar month as the first order.
- Largest cohort 2017-11 (7,190 people); 2018 cohorts between 5,920 and 6,951.
- In the window, no cell after month 0 is above 0.71% (2017-10, month 1). Month 1 is the darkest column for most cohorts; later months sit at roughly 0.1% to 0.4% with no second wave. Strongest month 1: 2017-08 0.68%, 2017-09 0.69%, 2017-10 0.71%. Weakest: 2017-12 0.22%, 2017-02 0.24%. 2018 cohorts month 1: 0.33% to 0.58%.
- Old cohorts are small, so cells beyond month 10 swing with one person (one person = 0.13 points in the 752-person 2017-01 cohort; 0.66% in month 12 but 0.00% in months 9 and 18). Treat as noise.
- Caveat: each cell counts people active in that month, not people who ever returned. Differences between cohorts not significance-tested.

RFM (notebook 02; 94,990 people; monetary total 15,735,527.03, which is 315,753.28 above delivered-only revenue; likely because it includes valid orders not yet delivered, not split by status):
- Recency: median 224 days (1 to 729). Spend per person: median 107.90, mean 165.65, max 13,664.08. 7 people have monetary 0. Most orders by one person: 16.
- Frequency bands: 1 order 92,102; 2 orders 2,652; 3+ orders 236 (2,888 repeat buyers).
- Segments (people, % of people, revenue, % of revenue):
  - New customers: 36,754 (38.69%), 6,054,703.31 (38.48%); avg recency 95.6 days, avg spend 164.74
  - At risk: 14,146 (14.89%), 4,172,943.62 (26.52%); avg recency 273.5 days, avg spend 294.99
  - Lost: 18,543 (19.52%), 2,974,811.78 (18.91%); avg recency 479.6 days, avg spend 160.43
  - About to lose: 22,659 (23.85%), 1,642,809.82 (10.44%); avg recency 273.5 days, avg spend 72.50
  - Loyal: 1,646 (1.73%), 491,200.66 (3.12%); avg recency 326.5 days, avg spend 298.42
  - Champions: 1,242 (1.31%), 399,057.84 (2.54%); avg recency 94.0 days, avg spend 321.30
- Repeat buyers (Champions + Loyal) are 3.04% of people and 5.66% of monetary value. At risk is 14.89% of people but 26.52% of value; About to lose is the reverse.
- Hypothesis (untested): At risk is the best group for a win-back experiment with a control group; About to lose is a weak target (low spend). Past spend does not mean they will return.

Delivery impact on reviews (notebook 02, Mann-Whitney, two-sided, delivered orders only; counts match SQL exactly):
- 95,824 reviewed delivered orders: on time 88,163 (mean 4.29, median 5.0); late 7,661 (mean 2.57, median 2.0). U = 524,647,305; p < 0.001. Effect size: a random on-time order scores higher than a random late one 77.7% of the time (50% = no difference; ties as half).

Delivery impact on repeat buying (notebook 02, chi-square):
- First orders, delivered, with is_late (93,293 people): on time 2,633 of 85,698 repeat (3.07%); late 192 of 7,595 (2.53%). chi2 = 6.86, p = 0.0088; gap 0.54 points (about 18% lower in relative terms). 97.5% of late and 96.9% of on-time customers never ordered again. (SQL gave 85,697 / 7,594 and 2.52% for late: 1 person per group, cause not checked.)
- Robustness (first orders 2017-01 to 2018-02, 6+ months to return): on time 2,083 of 50,969 (4.09%); late 137 of 4,258 (3.22%). chi2 = 7.47, p = 0.0063; gap 0.87 points (about 21% lower). The gap did not shrink, so limited time to return does not explain it; overall rates are higher, so time to return affects the level.
- Review score vs repeat (92,678 people; SQL had 92,683): 2.91% (1 star), 2.69% (2), 2.99% (3), 2.78% (4), 3.15% (5). chi2 = 8.29, dof 4, p = 0.082; Cramer's V = 0.0095. Not significant, effect near zero. "Not significant" does not prove no effect.

State view (notebook 02; 17 states with 500+ delivered first-order customers, 90,835 people; customers, late %, repeat %):
- MA 697, 19.66, 2.15; CE 1,257, 15.51, 1.67; BA 3,157, 14.06, 2.88; RJ 11,898, 13.46, 3.32; ES 1,926, 12.31, 2.91; PA 921, 12.16, 2.39; MS 680, 11.62, 2.65; PB 503, 11.13, 2.39; PE 1,547, 10.86, 2.33; SC 3,443, 9.82, 2.67; GO 1,893, 8.29, 3.17; RS 5,163, 7.24, 3.12; MT 855, 7.02, 3.39; DF 2,016, 6.80, 2.98; SP 39,120, 5.92, 3.13; MG 10,994, 5.65, 2.98; PR 4,765, 5.02, 2.94.
- AL, PI and SE (high late share in SQL Query 13) fall below 500 customers here. This 17-state set differs from SQL Query 18 (RJ 3.37% highest there; MT 3.39% here); not reconciled. Not a statistical test (17 points; small states swing with a few people).
- RJ has a high late share and one of the highest repeat rates, so delivery does not explain state differences.

STORY SO FAR: about 97% buy once, at every cohort age, with no second wave. Late delivery strongly lowers review scores and is linked to a small but significant drop in repeat buying; review score itself does not separate repeaters. First-purchase category separates repeaters most (1.65% to 5.91%; p < 0.001) but the effect is small (Cramer's V 0.058). First-order data cannot predict who returns (ROC-AUC about 0.53). Repeat buyers are 3.04% of people and 5.66% of spend; At risk is the best win-back test group. The real reasons for not returning are NOT visible in this dataset (no marketing, price, promotion or competitor data). All results are associations; groups may differ in state, seller and product mix.

Recommendations (hypotheses to test): (1) win-back experiment on At risk with a control group; (2) logistics work in MA, CE, BA, RJ to protect review scores; (3) first-purchase offers and cross-selling starting from higher-repeat categories (fashion_bags_accessories, furniture_decor, bed_bath_table); (4) do not expect on-time delivery alone to fix retention.

## Open issues
- Dashboard: cohort_retention loaded but not charted; state chart uses all delivered orders (500+) while notebook 02 uses first-order customers (values differ slightly); fixed CSV path in the .pbix.
- State gaps and cohort differences are NOT significance-tested (category and delivery are). Repeat rate by lateness band not done. Models: one 80/20 split, no cross-validation or confidence intervals, only 444 repeat buyers in test, not tuned.
- Category test: 84,144 customers (21 rows of Query 19), counts rebuilt from rates; category not adjusted for price or buyer type. Same-date repeat orders (930) may be split baskets, not checked.
- Small count differences vs SQL, causes not checked: 85,698 / 7,595 vs 85,697 / 7,594; 92,678 vs 92,683; notebook 01 shows 95,832 reviewed delivered orders vs 95,824 elsewhere; state table set differs from SQL Query 18.
- Reasons not known: why 299 orders differ between payments and items; why SP has lower revenue per order; the 6 canceled orders with a delivery date; the one delivered order without a payment; why categories differ in repeat rate; why no cohorts exist for 2018-09/10; why 160 orders lack an approval date and 1,783 a carrier date.
- The 315,753.28 gap between RFM monetary and delivered revenue is not split by status. 7 people with monetary 0 versus 8 valid orders without items: not checked.
- Person with 16 orders (17 including canceled/unavailable) not investigated. Total number of review_ids shared across orders not measured; revenue share without a category not measured.
- scripts/load_data.py will fail if re-run now (foreign keys need parents loaded first). Fix before any re-run.
- Query 20 (late sellers) deferred to the dashboard Operations page. Pivot tables not practised (can be done on orders_enriched).

## Next task
1. Commit and push README.md and PROJECT_CONTEXT.md (git status -sb first).
2. Phase 6 (lean): read the README once end to end (summary, numbers, screenshots show); write a 1-page business summary (problem, 5 findings, recommendations, limits; save as PDF in reports/); add requirements.txt; record the 2-minute video (problem, 2-3 insights, dashboard tour, recommendation; never show .env); resume bullets and a LinkedIn post using real numbers only.
3. Update the Word notes at the end of the project; then start the second project.

## Reminders
- Commit after each working step with a clear message; push at the end of a step group.
- Update the README at the end of each phase.
- Update the Word notes at the end of each working day or phase, with a new row in its Update log. Claude reminds.