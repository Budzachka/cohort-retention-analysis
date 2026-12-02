# User Retention Analysis: Cohort Analysis (SQL + Google Sheets)

Cohort analysis of user retention (Retention Rate) with a comparison of promo users and organic users.

**Tools:** PostgreSQL (DBeaver), Google Sheets

---

## Goal

Evaluate how user retention changes during the first months after signup and compare the behavior of users acquired through promotions (`promo_signup_flag = 1`) and organically (`promo_signup_flag = 0`).

## Data

Two raw tables from a PostgreSQL database:

| Table | Description |
|---|---|
| `cohort_users_raw` | Users: signup date (text, mixed formats), acquisition source, device, `promo_signup_flag` |
| `cohort_events_raw` | User events: event date (text, mixed formats), event type, revenue |

Data issues handled in the project: dates stored as text in different formats (different separators, 2- or 4-digit year), NULL values, test events, and events outside the observation window.

## Part 1. SQL: preparing the cohort data

The query (see [`cohort_analysis.sql`](cohort_analysis.sql)) is built with CTEs:

1. **Users CTE** — cleaned `signup_datetime`: trimmed spaces, removed the time part, unified separators, validated the date pattern with `CASE`, converted to a date with `to_date()`.
2. **Events CTE** — the same cleaning for `event_datetime`.
3. **JOIN** of users and events by `user_id`; dates converted to year-month (cohort month and activity month).
4. **Month offset** — difference in months between the event and the signup (user lifetime).
5. **Filtering** — removed users without a signup date, events without a date or event type, and test events; the registration event is kept as activity in month 0.
6. **Final aggregation** — unique users by `promo_signup_flag`, `cohort_month`, and `month_offset`, limited to the observation period January–June 2025 and sorted by group, cohort, and offset.

**Output fields:** `promo_signup_flag`, `cohort_month`, `month_offset`, `users_total`

## Part 2. Google Sheets: cohort tables

The query result was exported to CSV and imported into Google Sheets (sheets: `Data`, `Cohort_tables`, `Conclusions`).

- **Cohort table (user counts)** — pivot table: rows = `cohort_month`, columns = `month_offset`, values = `users_total`, with gradient conditional formatting.
- **Retention Rate table** — same structure, each cell is calculated relative to month 0 of the cohort (month 0 = 100%), shown as percentages without decimals; cells empty in the upper table stay empty.
- **Slicer by `promo_signup_flag`** — switches both tables between promo users (1), organic users (0), and all users.

![Cohort tables, promo users](images/cohort_promo.png)
*Cohort tables filtered by promo users (promo_signup_flag = 1): user counts and Retention Rate by month*

![Cohort tables, organic users](images/cohort_organic.png)
*Cohort tables filtered by organic users (promo_signup_flag = 0): user counts and Retention Rate by month*

## Conclusion

Promo users drop off sharply during the first months of activity, while organic users show higher and more stable long-term Retention Rate. This indicates a better quality of organic acquisition, in terms of audience engagement and loyalty.

## What I Practiced

- Cohort analysis and Retention Rate calculation
- SQL: date parsing and cleaning (`CASE`, `split_part` / regular expressions, `to_date`), CTEs, JOINs, filtering, aggregation, month offset calculation
- Google Sheets: pivot tables, gradient conditional formatting, retention formulas, slicers
- Comparing user groups and drawing conclusions about acquisition quality


## Author

Anastasiia Budzak — [GitHub](https://github.com/Budzachka)
