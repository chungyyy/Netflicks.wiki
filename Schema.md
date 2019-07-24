# INITIAL DATABASE SCHEMA

| Column name     | Data type | Details  |
|-----------------|-----------|----------|
| Id              | integer   | not null |
| email           | string    | not null |
| password_digest | string    | not null |
| session_token   | string    | not null |
| created_at      | datetime  | not null |
| updated_at      | datetime  | not null |