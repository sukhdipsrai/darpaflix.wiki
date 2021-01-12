## `users`

|column name   |  data type | details  |
|---|---|---|
| `id   ` | integer | not null, primary key, unique |
| `email ` | string | not null, unique |
| `subscription ` | integer | not null |
| `password_digest` | string | not null |
| `session_token ` | string | not null |
| `timestamp `| string | not null |

## `profiles`

|column name   |  data type | details  |
|---|---|---|
| `profile_id `| integer | primary key, not null |
| `user_id` | integer | not null, foriegn_key, unique |
| `name` | string | not null |
| `image_id` | integer | not null |
| `timestamp `| string | not null |

## `tv_shows`
|column name   |  data type | details  |
|---|---|---|
| `show_id ` | integer| not null |
| `title` | string | not null |
|  `year ` | integer | not null |
| `genre` | string | not null |
| `rating ` | string | not null |
| `cast `| string | not null |
| `director `| string | not null |
 | `timestamp `| string | not null |

## `tv_show_episode`
|column name   |  data type | details  |
|---|---|---|
| `show_id `| integer | foreign key |
| `episode_id `| integer | unique, not null |
| `season_id `| integer | unique, not null |
| `tv_show_id `| integer | primary key, composite {show_id, season_id, episode_id}
| `genre `| string | not null |
| `rating ` | string | not null |
| `cast `| string | not null |
| `director `| string | not null |
| `timestamp `| string | not null |

## `movies`
|column name   |  data type | details  |
|---|---|---|
| movie_id | integer | primary key, not null |
| `title` | string | not null |
|  `year ` | string | noy null |
| `genre` | string | not null |
| `rating ` | string | not null |
| `cast `| string | not null |
| `director `| string | not null 
| `timestamp `| string | not null |
