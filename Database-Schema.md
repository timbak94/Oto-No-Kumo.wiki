# Database Schema

## `users`
| column name   | data type     | details       |
| ------------- | ------------- | ------------- |
| id  | integer  | not null, primary key  |
| username  | string | not null, indexed  |
| email| string  | not null, indexed, unique  |
| img_url| string  | not null  |
| password_digest| string  | not null, indexed, unique  |
| session_token| string | not null, indexed, unique  |
| created_at| datetime | not null  |
| updated_at| datetime | not null  |

## `albums`
| column name   | data type     | details       |
| ------------- | ------------- | ------------- |
| id  | integer  | not null, primary key  |
| title  | string | not null, indexed  |
| user_id| integer| not null, indexed, foreign key  |
| img_url| string  | not null  |
| created_at| datetime | not null  |
| updated_at| datetime | not null  |

## `tracks`
| column name   | data type     | details       |
| ------------- | ------------- | ------------- |
| id  | integer  | not null, primary key  |
| title  | string | not null, indexed  |
| album_id| integer| not null, indexed, foreign key  |
| ord | integer| not null  |
| created_at| datetime | not null  |
| updated_at| datetime | not null  |

## `comments`
| column name   | data type     | details       |
| ------------- | ------------- | ------------- |
| id  | integer  | not null, primary key  |
| body| string | not null, indexed  |
| track_id| integer| not null, indexed, foreign key  |
| author_id | integer| not null, indexed, foreign key  |
| created_at| datetime | not null  |
| updated_at| datetime | not null  |