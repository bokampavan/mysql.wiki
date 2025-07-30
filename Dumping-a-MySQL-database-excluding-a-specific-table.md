```bash
# Dumping a MySQL database excluding a specific table

# Basic syntax:
mysqldump -u [username] -p [database_name] --ignore-table=[database_name].[table_name] > dump.sql

# Example: Exclude 'logs' table from 'mydb' database
mysqldump -u root -p mydb --ignore-table=mydb.logs > mydb_excluding_logs.sql

# To exclude multiple tables:
mysqldump -u root -p mydb \
  --ignore-table=mydb.logs \
  --ignore-table=mydb.temp_data \
  > mydb_cleaned.sql
```
