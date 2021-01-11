## `users`

|column name   |  data type | details  |
|---|---|---|
| `id   ` | integer | not null, primary key, unique |
| `email ` | string | not null, unique |
| `subscription ` | integer | not null |
| `password_digest` | string | not null |
| `session_token ` | string | not null |

## "tv_shows'
|column name   |  data type | details  |
|---|---|---|
| `show_id ` |
| `title` |
|  `year ` |
| `genere` |
| `rating ` |
| `cast `|
| `director `|
 
## 'tv_show_season'
|column name   |  data type | details  |
|---|---|---|
| `show_id `| integer | foreign key |
| `episode_id `| integer | unique, not null |
| `season_id `| integer | unique, not null |
| `tv_show_id `| integer | primary key, composite {show_id, season_id, episode_id}
| `genre `| string | not null |
| `rating `|
| `cast `|
| `director `|

## 'movies'
|column name   |  data type | details  |
|---|---|---|
| movie_id |
| `title` |
|  `year ` |
| `genere` |
| `rating ` |
| `cast `|
| `director `|
| `stream_url `|
| `timestamp `|
