← Back to [SQL](SQL)

# Basic Queries

```sql
-- SELECT
-- Used to retrieve data from a table
SELECT * FROM users;

-- INSERT
-- Used to add new data to a table
INSERT INTO users (name, email)
VALUES ('Alice', 'alice@example.com');

-- UPDATE
-- Used to modify existing data
UPDATE users
SET email = 'alice@newmail.com'
WHERE id = 1;

-- DELETE
-- Used to remove data
DELETE FROM users
WHERE id = 1;
