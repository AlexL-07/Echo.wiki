# Tables

### users
| Column Name      | Data Type | Details                                                        |
|------------------|-----------|----------------------------------------------------------------|
| id               | integer   | primary key, not null                                          |
| username         | string    | index, not null, unique                                        |
| user_tag         | string    | not null, min: 4                                               |
| status           | string    | not null,  inclusion:  {online, do not disturb, away, offline} |
| email            | string    | index, not null, unique                                        |
| password_digest  | string    | not null, unique                                               |
| session_token    | string    | index, not null, unique                                        |
| created_at       | datetime  | not null                                                       |
| updated_at       | datetime  | not null                                                       |