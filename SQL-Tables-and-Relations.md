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