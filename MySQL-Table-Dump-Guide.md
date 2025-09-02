# MySQL Table Dump & Restore Guide

## Dump a single table
mysqldump -u username -p database_name table_name > table_name.sql

Example:
mysqldump -u root -p mydb employees > employees.sql

---

## Dump multiple tables
mysqldump -u username -p database_name table1 table2 > tables.sql

---

## Dump with `CREATE DATABASE` and `USE` statements
mysqldump -u username -p --databases database_name --tables table_name > table_name.sql

---

## Dump only structure (schema, no data)
mysqldump -u username -p -d database_name table_name > table_schema.sql

---

## Dump only data (no CREATE statements)
mysqldump -u username -p -t database_name table_name > table_data.sql

---

# Restore Commands

## Restore a dump into a database
mysql -u username -p database_name < table_name.sql

Example:
mysql -u root -p mydb < employees.sql

---

## Restore into a different database
mysql -u username -p new_database < table_name.sql

---

## Restore with `CREATE DATABASE` included
If the dump file has `CREATE DATABASE` and `USE` statements (created with `--databases` option):
mysql -u username -p < table_name.sql
