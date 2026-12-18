# Parch & Posey — SQL Retail Analysis

SQL analysis of a paper distributor's sales database: 6,912 orders, 351 accounts,
50 sales representatives across 4 regions, and 9,073 web events spanning
December 2013 to January 2017.

Fifteen business questions answered with exploratory aggregation, multi-table
joins, CTEs and subqueries, and window functions (PostgreSQL).

## Entity Relationship Diagram

![ERD](images/erd.png)

## Sales by region

| Region | Orders | Total sales | Avg order value |
|---|---:|---:|---:|
| Northeast | 2,357 | $7,744,405.36 | $3,285.70 |
| Southeast | 2,024 | $6,458,497.00 | $3,190.96 |
| West | 1,634 | $5,925,122.96 | $3,626.15 |
| Midwest | 897 | $3,013,486.51 | $3,359.52 |

Company total: $23,141,511.83 across 6,912 orders, averaging $3,348.02 per order.

The two rankings are almost inverted — the regions with the highest total sales
post the lowest average order value.

## Key findings

- **Northeast leads total sales but posts the lowest average order value.** The
  region wins on order volume, not order size: 2,357 orders against West's
  1,634, but each worth about $340 less.
- **Standard paper generates the highest revenue ($9,672,346.54) at the lowest
  unit price ($4.99).** Poster commands the highest unit price ($8.12) with the
  lowest revenue — standard dominates by volume, not by value. The database
  holds no cost data, so profitability cannot be derived, only revenue.
- **Account averages are sensitive to outliers.** Pacific Life ranks first by
  average order value ($19,639.94 across 13 orders), but a single $232,207.07
  purchase accounts for roughly 91% of its total.
- **Web channel figures cannot be attributed to individual sales.** `web_events`
  holds no key linking an event to an order, so joining through accounts repeats
  order quantities across every event of that account. All 351 accounts register
  direct-channel activity, meaning the channel covers 100% of accounts by
  construction rather than by commercial performance.

## Recommendation

Investigate why Northeast generates the highest sales volume at the lowest
average order value. The gap against West is roughly $340 per order across
2,357 orders: closing it entirely would add around $800,000 in revenue at the
same order count.

Three directions worth testing before acting — whether the gap reflects a
different customer mix, whether discounting varies by region, and whether order
composition shifts toward standard paper in Northeast. The database holds no
cost data, so none of this can be framed as a margin question until cost figures
are available.

## Repository structure

| Path | Contents |
|---|---|
| `queries/analysis.sql` | All 15 queries, annotated with questions and answers |
| `docs/` | Full write-up, data dictionary and ERD (Word and PDF) |
| `images/` | ERD diagram |
| `data/` | Source dataset |

## Techniques used

`GROUP BY` aggregation · `UNION ALL` · multi-table joins · CTEs · correlated
subqueries · `CASE` expressions · window functions (`PARTITION BY`, running
totals, moving averages with frame clauses)

## Running the queries

Recreate the database locally (PostgreSQL):

    createdb parch_and_posey
    psql -d parch_and_posey -f data/parch_and_posey.sql

Then run the statements in `queries/analysis.sql`.

## Author

Aldo Amaya

## Note on the dataset

Parch & Posey is a fictional company. The dataset is used in Udacity's
*SQL for Data Analysis* course.
