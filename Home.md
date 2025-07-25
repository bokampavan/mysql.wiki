Welcome to the mysql wiki!
## 🔍 MySQL Constraints: PRIMARY KEY vs UNIQUE vs KEY (Index)

### 🔑 1. PRIMARY KEY
- **Purpose**: Uniquely identifies each row in a table.
- **Properties**:
  - Must be **unique** and **not null**.
  - A table can have **only one** primary key.
  - Can be a single column or a composite (multi-column) key.
  - **Automatically indexed**.

✅ **Example**:
```sql
CREATE TABLE students (
    student_id INT PRIMARY KEY,
    name VARCHAR(100)
);
```

Composite primary key:
```sql
CREATE TABLE enrollments (
    student_id INT,
    course_id INT,
    PRIMARY KEY (student_id, course_id)
);
```

---

### 🌟 2. UNIQUE KEY
- **Purpose**: Ensures all values in a column or group of columns are unique.
- **Properties**:
  - Allows **NULLs**.
  - A table can have **multiple** unique keys.
  - Creates a **unique index**.

✅ **Example**:
```sql
CREATE TABLE users (
    user_id INT PRIMARY KEY,
    email VARCHAR(100) UNIQUE
);
```

Composite unique key:
```sql
CREATE TABLE employees (
    emp_id INT PRIMARY KEY,
    first_name VARCHAR(50),
    last_name VARCHAR(50),
    UNIQUE (first_name, last_name)
);
```

---

### ⚙️ 3. KEY (INDEX)
- **Purpose**: Used for faster search and sorting, **not** to enforce uniqueness.
- **Properties**:
  - Not necessarily unique.
  - Can be on single or multiple columns.
  - Improves performance for `WHERE`, `JOIN`, `ORDER BY`, etc.

✅ **Example**:
```sql
CREATE TABLE orders (
    order_id INT PRIMARY KEY,
    customer_id INT,
    order_date DATE,
    KEY idx_customer_order (customer_id, order_date)
);
```

---

### 🧩 Summary Table

| Constraint   | Enforces Uniqueness | Allows NULLs | Auto Index | One per table? | Main Use         |
|--------------|----------------------|---------------|--------------|-----------------|------------------|
| PRIMARY KEY  | ✅ Yes               | ❌ No         | ✅ Yes       | ✅ Yes           | Row identity     |
| UNIQUE       | ✅ Yes               | ✅ Yes        | ✅ Yes       | ❌ No            | Data integrity   |
| KEY (INDEX)  | ❌ No                | ✅ Yes        | ✅ Yes       | ❌ No            | Query performance|

---

### 🔒 Example Using All Constraints

```sql
CREATE TABLE accounts (
    account_id INT PRIMARY KEY,
    username VARCHAR(50) NOT NULL UNIQUE,
    email VARCHAR(100) UNIQUE,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    KEY idx_created (created_at)
);
```

- `account_id`: Primary key.
- `username`, `email`: Must be unique.
- `created_at`: Regular index for performance.

