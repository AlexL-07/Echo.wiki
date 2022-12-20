# Tables

### `users`
| Column Name      | Data Type | Details                                                        |
|------------------|-----------|----------------------------------------------------------------|
| `id`               | bigint    | primary key, not null                                          |
| `username`         | string    | index, not null, unique                                        |
| `user_tag`         | string    | not null, min: 4                                               |
| `status`           | string    | not null,  inclusion:  {online, do not disturb, away, offline} |
| `email`            | string    | index, not null, unique                                        |
| `password_digest`  | string    | not null, unique                                               |
| `session_token`    | string    | index, not null, unique                                        |
| `created_at`       | datetime  | not null                                                       |
| `updated_at`       | datetime  | not null                                                       |

### `conversations`
| Column Name | Data Type | Details                      |
|-------------|-----------|------------------------------|
| `id`          | bigint    | primary key, not null        |
| `title`       | string    | index, not null              |
| `creator_id`  | bigint    | foreign key, index, not null |
| `created_at`  | datetime  | not null                     |
| `updated_at`  | datetime  | not null                     |

### `messages`
| Column Name         | Data Type | Details                      |
|---------------------|-----------|------------------------------|
| `id`                  | bigint    | primary key, not null        |
| `message_location_id` | bigint    | foreign key, index, not null |
| `creator_id`          | bigint    | foreign key, index, not null |
| `replied_messaged_id` | bigint    | foreign key, index, not null |
| `content`             | string    | not null                     |
| `created_at`          | datetime  | not null                     |
| `updated_at`          | datetime  | not null                     |

### `servers`
| Column Name | Data Type | Details                      |
|-------------|-----------|------------------------------|
| `id`          | integer   | primary key, not null        |
| `owner_id`    | integer   | foreign key, index, not null |
| `name`        | string    | index, min: 3                |
| `is_public`   | boolean   | index, not null, unique      |
| `created_at`  | datetime  | not null                     |
| `updated_at`  | datetime  | not null                     |

### `channels`
| Column Name | Data Type | Details                      |
|-------------|-----------|------------------------------|
| `id`          | bigint    | primary key, not null        |
| `server_id`   | bigint    | foreign key, index, not null |
| `name`        | string    | index, min: 3                |
| `is_public`   | boolean   | index, not null, unique      |
| `created_at`  | datetime  | not null                     |
| `updated_at`  | datetime  | not null                     |

# Join Tables

### `conversation_participants`
| Column Name     | Data Type | Details                      |
|-----------------|-----------|------------------------------|
| `id`              | bigint    | primay key, not null         |
| `participant_id`  | bigint    | foreign key, index, not null |
| `conversation_id` | bigint    | foreign key, index, not null |
| `created_at`      | datetime  | not null                     |
| `updated_at`      | datetime  | not null                     |

### `friendships`
| Column Name | Data Type | Details                      |
|-------------|-----------|------------------------------|
| `id`          | bigint    | primay key, not null         |
| `user_id`     | bigint    | foreign key, index, not null |
| `friend_id`   | bigint    | foreign key, index, not null |
| `status`      | string    | not null                     |
| `created_at`  | datetime  | not null                     |
| `updated_at`  | datetime  | not null                     |

### `server memberships`
| Column Name | Data Type | Details                      |
|-------------|-----------|------------------------------|
| `id`          | bigint    | primay key, not null         |
| `user_id`     | bigint    | foreign key, index, not null |
| `server_id`   | bigint    | foreign key, index, not null |
| `created_at`  | datetime  | not null                     |
| `updated_at`  | datetime  | not null                     |