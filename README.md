# Parch & Posey — SQL Retail Analysis

SQL analysis of a paper distributor's sales database: 6,912 orders, 351 accounts,
50 sales representatives across 4 regions, and 9,073 web events spanning
December 2013 to January 2017.

Fifteen business questions answered with exploratory aggregation, multi-table
joins, CTEs and subqueries, and window functions (PostgreSQL).

## Entity Relationship Diagram

![ERD](images/erd.png)

## Key findings

- **Northeast leads total sales ($7,744,405.36) but posts a below-average order
  value.** The region wins on order volume, not order size.
- **Standard paper generates the highest revenue ($9,672,346.54) at the lowest
  unit price ($4.99).** Poster commands the highest unit price ($8.12) with the
  lowest revenue — standard dominates by volume, not by value. The database holds
  no cost data, so profitability cannot be derived, only revenue.
- **Account averages are sensitive to outliers.** Pacific Life ranks first by
  average order value ($19,639.94 across 13 orders), but a single $232,207.07
  purchase accounts for roughly 91% of its total.
- **Web channel figures cannot be attributed to individual sales.** `web_events`
  holds no key linking an event to an order, so joining through accounts repeats
  order quantities across every event of that account. All 351 accounts register
  direct-channel activity, meaning the channel covers 100% of accounts by
  construction rather than by commercial performance.

## Repository structure

| Path | Contents |
|---|---|
| `queries/analysis.sql` | All 15 queries, annotated |
| `docs/` | Full write-up, data dictionary and ERD (Word) |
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