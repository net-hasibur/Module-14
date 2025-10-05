# Task Manager Database Queries

## Create `task_manager` database
```sql
CREATE DATABASE IF NOT EXISTS task_manager;
```

## Select the database
```sql
USE task_manager;
```

## Create `users` tables
```sql
CREATE TABLE users (
    id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    email VARCHAR(150) UNIQUE NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

## Create `tasks` table
```sql
CREATE TABLE tasks (
    id INT AUTO_INCREMENT PRIMARY KEY,
    user_id INT,
    title VARCHAR(200) NOT NULL,
    description TEXT,
    status ENUM('incomplete','complete') DEFAULT 'incomplete',
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE CASCADE
);
```

## Insert data into `users` table
```sql
INSERT INTO users (name, email) VALUES
('Maeesha', 'maeesha@gmail.com'),
('Shawon', 'shawon@gmail.com'),
('Tora', 'tora@gmail.com');
```

## Insert data into `tasks` table
```sql
INSERT INTO tasks (user_id, title, description, status) VALUES
(1, 'Backend', 'Build CRUD system', 'complete'),
(1, 'API Integration', 'Connect frontend with backend API', 'incomplete'),
(2, 'Frontend', 'Build login page with Bootstrap', 'complete'),
(2, 'Documentation', 'Write README file', 'complete'),
(3, 'Database', 'Write SQL Queries', 'incomplete'),
(3, 'Testing', 'Perform unit tests on modules', 'incomplete');
```

## Select all tasks
```sql
SELECT * FROM tasks;
```

## Update task’s status
```sql
UPDATE tasks SET status = 'complete' WHERE id = 2;
```

## Delete a task
```sql
DELETE FROM tasks WHERE id = 4;
```

## Show tasks with Sorting and Limit
```sql
SELECT * FROM tasks ORDER BY created_at DESC LIMIT 3;
```

## Aggregator Function
- ### Count
    ```sql
    SELECT u.name, COUNT(t.id) AS total_tasks 
    FROM users u 
    LEFT JOIN tasks t
    ON u.id = t.user_id 
    GROUP BY u.id;
    ```
- ### Max and Min
    ```sql
    SELECT MAX(created_at) AS latest_task,
    MIN(created_at) AS oldest_task 
    FROM tasks;
    ```

## Inner Join
```sql
SELECT u.name, t.title, t.status 
FROM users u 
INNER JOIN tasks t ON u.id = t.user_id;
```

## Left Join
```sql
SELECT u.name, t.title 
FROM users u 
LEFT JOIN tasks t ON u.id = t.user_id;
```

## Right Join
```sql
SELECT u.name, t.title 
FROM users u 
RIGHT JOIN tasks t ON u.id = t.user_id;
```