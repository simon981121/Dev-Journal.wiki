← Back to [SQL](SQL)

# Tables & Relations

## Tables
Data in SQL is stored in tables with rows and columns.

Example:

```sql
CREATE TABLE users (
    id INTEGER PRIMARY KEY,
    name TEXT,
    email TEXT
);


Primary Key
A primary key uniquely identifies a row in a table.

Example:

id uniquely identifies each user


Foreign Key
A foreign key creates a relationship between two tables.

Example:

CREATE TABLE orders (
    id INTEGER PRIMARY KEY,
    user_id INTEGER,
    FOREIGN KEY (user_id) REFERENCES users(id)
);

This means each order belongs to a specific user.
