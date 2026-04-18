# Use materialized views instead of repeating complex joins

If you find yourself writing the same multi-table JOIN in every query, create a materialized view:

```sql
CREATE MATERIALIZED VIEW mv_active_records AS
SELECT a.id, a.name, b.status, c.category
FROM   table_a a
JOIN   table_b b ON a.id = b.a_id
JOIN   table_c c ON b.id = c.b_id
WHERE  b.status = 'ACTIVE';
```

Then query the MV directly. Refresh it on a schedule (`REFRESH MATERIALIZED VIEW mv_active_records`).

Trade-off: data is only as fresh as the last refresh. Fine for dashboards and analytics; not for real-time lookups.
