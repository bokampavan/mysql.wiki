# README: MySQL SQL Modes and Query Differences

## Introduction
This README summarizes the discussion about why a SQL query behaved differently on two MySQL servers and explains the role of **SQL modes**. It also includes a step-by-step guide, examples, and a tip.

## Why the Query Worked on One Machine but Failed on Another
- The same query ran fine on one server but failed on another with error:
  ```
  ERROR 3065 (HY000): Expression #1 of ORDER BY clause is not in SELECT list
  ```
- Cause: **Different SQL modes**.
  - Machine A had `ONLY_FULL_GROUP_BY` enabled (stricter rules).
  - Machine B did not have it enabled (looser rules).
- With `ONLY_FULL_GROUP_BY`, all columns in `ORDER BY` must also appear in the `SELECT DISTINCT` list.

## Step-by-Step Explanation
1. **Check SQL modes on both machines**
   ```sql
   SELECT @@sql_mode;
   ```
   - Machine A: `ONLY_FULL_GROUP_BY,STRICT_TRANS_TABLES,NO_ZERO_IN_DATE,NO_ZERO_DATE,ERROR_FOR_DIVISION_BY_ZERO,NO_ENGINE_SUBSTITUTION`
   - Machine B: `STRICT_ALL_TABLES,NO_ENGINE_SUBSTITUTION`

2. **Understand the difference**
   - `ONLY_FULL_GROUP_BY` enforces strict SQL compliance in `GROUP BY` and `DISTINCT` queries.
   - Without it, MySQL is lenient and allows ambiguous queries.

3. **Fix options**
   - **Best practice**: Add the column (`r.case_due_time`) to your `SELECT` if you want to `ORDER BY` it.
   - **Alternative**: Use a subquery to order internally but expose only the columns you need.
   - **Last resort**: Remove `ONLY_FULL_GROUP_BY` from SQL mode (not recommended unless required for compatibility).

## SQL Mode Cheatsheet (Loose vs Strict)

| Mode                     | Loose Behavior Example                                  | Strict Behavior Example                                     |
|---------------------------|---------------------------------------------------------|-------------------------------------------------------------|
| ONLY_FULL_GROUP_BY        | `SELECT name, age FROM users GROUP BY name;` (works, random `age`) | Errors unless you aggregate: `SELECT name, MAX(age) FROM users GROUP BY name;` |
| STRICT_TRANS_TABLES       | Inserts bad data (`'abc'` into INT) silently becomes `0` | Throws error, forces fix before insert                      |
| STRICT_ALL_TABLES         | Same as above, but strict across all engines            | Same, strict everywhere                                     |
| NO_ZERO_IN_DATE           | Allows `2025-00-12`                                     | Throws error                                                |
| NO_ZERO_DATE              | Allows `'0000-00-00'`                                   | Throws error                                                |
| ERROR_FOR_DIVISION_BY_ZERO| `10/0` → returns `NULL`                                 | Throws error                                                |
| NO_ENGINE_SUBSTITUTION    | Missing engine silently replaced                        | Throws error, forces explicit engine availability           |

## Summary
- Query differences came from **SQL mode** settings, not schema or data.
- `ONLY_FULL_GROUP_BY` was the main culprit, enforcing that `ORDER BY` columns be included in `SELECT DISTINCT`.
- To fix: **adapt your query** (preferred) or **change SQL mode** (legacy compatibility).

## Tip
Always design queries to be portable under strict SQL modes (`ONLY_FULL_GROUP_BY` on). This avoids surprises when deploying across different environments and makes your SQL more standard-compliant.
