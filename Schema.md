## Schema

**Users**

| column name | data type | details |
|----------|----------|------------|
| id | integer | not null, primary key |
| username |  string   | not null, indexed, unique |
| email | string | not null, indexed, unique |
| password_digest | string | not null |
| session_token | string | not null, indexed, unique |

**Projects**

| column name | data type | details |
|----------|----------|------------|
| id | integer | not null, primary key |
| title | string | not null, indexed |
| description | text | not null |
| about | text | not null |
| user_id | integer | not null, indexed, foreign key |
| goal_amount | integer | not null |
| end_date | date | not null |
| category_id | integer | not null, indexed, foreign key |

**Rewards**

| column name | data type | details |
|----------|----------|------------|
| id | integer | not null, primary key |
| project_id | integer | not null, foreign key |
| reward | string | not null |
| amount | integer | not null |

**Backings**

| column name | data type | details |
|----------|----------|------------|
| user_id | integer | not null, indexed, foreign key |
| project_id  | integer | not null, indexed, foreign key |
| amount | integer | not null |

**Categories**

| column name | data type | details |
|----------|----------|------------|
| id | integer | not null, indexed, primary key |
| name | string | not null, unique |

## Associations
User
- has many backings
- has many projects
- has many backed projects through backings

Projects
- belongs to user
- belongs to category
- has many backings
- has many users backing through backings

Rewards
- belongs to project