# Database Schema

## `**users**`

|column name   |  data type | details  |
|---|---|---|
| `id   ` | integer | not null, primary key, unique |
| `email ` | string | not null, unique |
| `subscription ` | integer | not null |
| `password_digest` | string | not null |
| `session_token ` | string | not null |

