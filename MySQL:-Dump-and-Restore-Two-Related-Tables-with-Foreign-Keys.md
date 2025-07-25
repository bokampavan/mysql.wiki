# 🐬 MySQL: Dump and Restore Two Related Tables with Foreign Keys

This guide demonstrates how to **dump and reload** two MySQL tables with a foreign key relationship. It ensures proper order and disables foreign key checks during import to avoid constraint violations.

---

## 🧾 Assumptions

- Database name: `my_database`
- Tables involved:
  - `parent_table` — the referenced table (e.g., `users`)
  - `child_table` — the table with the foreign key (e.g., `orders`)
- Foreign key constraint exists:
  ```sql
  CONSTRAINT `child_table_ibfk_1` FOREIGN KEY (`parent_id`) REFERENCES `parent_table` (`id`) ON DELETE RESTRICT ON UPDATE RESTRICT
  ```

---

## 📤 Step 1: Dump the Tables (Correct Order)

Dump both tables, **parent first**, to maintain referential integrity during import.

```bash
mysqldump -u your_user -p my_database parent_table child_table > dump.sql
```

👉 *This command dumps both structure and data.*

---

## 📥 Step 2: Import the Dump (With FK Checks Disabled)

When restoring, **disable foreign key checks** temporarily to prevent insert errors:

```sql
-- Login to MySQL
mysql -u your_user -p my_database

-- Then run:
SET FOREIGN_KEY_CHECKS=0;
SOURCE /path/to/dump.sql;
SET FOREIGN_KEY_CHECKS=1;
```

Or via command line:

```bash
mysql -u your_user -p my_database < dump.sql
```

---

## ⚙️ Optional: Dump Structure and Data Separately

Structure only:

```bash
mysqldump -u your_user -p --no-data my_database parent_table child_table > structure.sql
```

Data only:

```bash
mysqldump -u your_user -p --no-create-info my_database parent_table child_table > data.sql
```

You can then manually add:

```sql
SET FOREIGN_KEY_CHECKS=0;
-- your data.sql content
SET FOREIGN_KEY_CHECKS=1;
```

---

## ✅ Summary

1. Dump tables: **parent first**, then **child**
2. During import: disable `FOREIGN_KEY_CHECKS`
3. Import dump file
4. Re-enable foreign key checks

This ensures a clean export/import process with foreign key constraints preserved and no integrity issues.

