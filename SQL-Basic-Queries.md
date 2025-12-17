← Back to [SQL](SQL)

# Basic Queries

### SELECT
Used to retrieve data from a table.
Example:
SELECT * FROM users;


### INSERT 
Used to add new data to a table.
Example:
INSERT INTO users (name, email)
VALUES ('Alice', 'alice@example.com');


### UPDATE
Used to modify existing data.
Example:
UPDATE users
SET email = 'alice@newmail.com'
WHERE id = 1;


### DELETE 
Used to remove data. 
Example: 
DELETE FROM users
WHERE id = 1;


