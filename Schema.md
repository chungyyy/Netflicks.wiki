# INITIAL DATABASE SCHEMA
### Users
| Column name     | Data type | Details  |
|-----------------|-----------|----------|
| id              | integer   | not null, primary key |
| email           | string    | not null, indexed, unique |
| password_digest | string    | not null |
| session_token   | string    | not null, indexed, unique |
| created_at      | datetime  | not null |
| updated_at      | datetime  | not null |

### Videos
| Column name     | Data type | Details  |
|-----------------|-----------|----------|
| id              | integer   | not null, primary key |
| title           | string    | not null, indexed |
| description     | string    | not null |
| year            | integer   | not null |
| maturity rating | string    | not null |
| created_at      | datetime  | not null |
| updated_at      | datetime  | not null |

### Genres
| Column name     | Data type | Details  |
|-----------------|-----------|----------|
| id              | integer   | not null, primary key |
| name            | string    | not null, indexed |
| created_at      | datetime  | not null |
| updated_at      | datetime  | not null |

### Video_Genre
| Column name     | Data type | Details  |
|-----------------|-----------|----------|
| id              | integer   | not null, primary key |
| video_id        | integer   | not null, indexed |
| genre_id        | integer   | not null, indexed |
| created_at      | datetime  | not null |
| updated_at      | datetime  | not null |

### Watch_list
| Column name     | Data type | Details  |
|-----------------|-----------|----------|
| id              | integer   | not null, primary key |
| profile_id      | integer   | not null, indexed |
| video_id        | integer   | not null, indexed |
| created_at      | datetime  | not null |
| updated_at      | datetime  | not null |

### Profile
| Column name     | Data type | Details  |
|-----------------|-----------|----------|
| id              | integer   | not null, primary key |
| name            | string    | not null |
| user_id         | integer   | not null, indexed |
| created_at      | datetime  | not null |
| updated_at      | datetime  | not null |

### Comments
| Column name     | Data type | Details  |
|-----------------|-----------|----------|
| id              | integer   | not null, primary key |
| body            | string    | not null |
| profile_id      | integer   | not null, indexed |
| video_id        | integer   | not null, indexed |
| created_at      | datetime  | not null |
| updated_at      | datetime  | not null |