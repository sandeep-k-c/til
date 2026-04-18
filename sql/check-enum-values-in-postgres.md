# Check enum values in PostgreSQL

To see all values of a custom enum type:

```sql
SELECT enumlabel
FROM   pg_enum
JOIN   pg_type ON pg_enum.enumtypid = pg_type.oid
WHERE  pg_type.typname = 'your_enum_name'
ORDER  BY enumsortorder;
```

Handy before inserting data — saves you from cryptic "invalid input value for enum" errors.
