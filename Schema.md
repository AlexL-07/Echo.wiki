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
* password should have a minimum length of 8, and include at least one uppercase character and a special character
* password cannot be the same as your username
* index on `username`, `email`, `session_token`, `unique: true`
* `has_many`:
    * `friended_users`
    * `server_memberships`
    * `owned_servers`
    * `authored_messages`
    * `participated_conversations`

### `conversations`
| Column Name | Data Type | Details                      |
|-------------|-----------|------------------------------|
| `id`          | bigint    | primary key, not null        |
| `title`       | string    | index, not null              |
| `creator_id`  | bigint    | foreign key, index, not null |
| `created_at`  | datetime  | not null                     |
| `updated_at`  | datetime  | not null                     |
* index on `creator_id`, `title`
* `creator_id` references `users`
* `belongs_to`:
    * `creator`
* `has_many`:
    * conversants
    * messages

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

* index on `creator_id`, `message_location_id`
* `creator_id` references `users`, `message_location_id` references either `conversations` or `channels`, `replied_message_id` references `messages`, and is optional
* `belongs_to`:
    * `creator`
    * `message_location`
    * `replied_message`, `optional`
* `has_many`:
    * `channels`
    * `members`
    * `messages`

### `servers`
| Column Name | Data Type | Details                      |
|-------------|-----------|------------------------------|
| `id`          | integer   | primary key, not null        |
| `owner_id`    | integer   | foreign key, index, not null |
| `name`        | string    | index, min: 3                |
| `is_public`   | boolean   | index, not null, unique      |
| `created_at`  | datetime  | not null                     |
| `updated_at`  | datetime  | not null                     |
* index on `owner_id`, `name`
* `owner_id` references `users`
* `belongs_to`:
    * `owner`

### `channels`
| Column Name | Data Type | Details                      |
|-------------|-----------|------------------------------|
| `id`          | bigint    | primary key, not null        |
| `server_id`   | bigint    | foreign key, index, not null |
| `name`        | string    | index, min: 3                |
| `is_public`   | boolean   | index, not null, unique      |
| `created_at`  | datetime  | not null                     |
| `updated_at`  | datetime  | not null                     |

* index on `server_id`, `name`
* `server_id` references `servers`
* `belongs_to`:
   * `server`
* `has_many`:
   * `messages`

# Join Tables

### `conversation_participants`
| Column Name     | Data Type | Details                      |
|-----------------|-----------|------------------------------|
| `id`              | bigint    | primay key, not null         |
| `participant_id`  | bigint    | foreign key, index, not null |
| `conversation_id` | bigint    | foreign key, index, not null |
| `created_at`      | datetime  | not null                     |
| `updated_at`      | datetime  | not null                     |
* index on `participant_id`, `conversation_id`
* `participant_id` references `users`, `conversation_id` references `conversations`
* `belongs_to`
    * `participant`
    * `conversation`

### `friendships`
| Column Name | Data Type | Details                      |
|-------------|-----------|------------------------------|
| `id`          | bigint    | primay key, not null         |
| `user_id`     | bigint    | foreign key, index, not null |
| `friend_id`   | bigint    | foreign key, index, not null |
| `status`      | string    | not null                     |
| `created_at`  | datetime  | not null                     |
| `updated_at`  | datetime  | not null                     |
* index on `user_id`, `friend_id`
* `status` indicates if a friendship request is outgoing, incoming, or resolved
* `user_id` and `friend_id` references `users`
* `belongs_to`
    * `friend`
    * `friendee`

### `server memberships`
| Column Name | Data Type | Details                      |
|-------------|-----------|------------------------------|
| `id`          | bigint    | primay key, not null         |
| `user_id`     | bigint    | foreign key, index, not null |
| `server_id`   | bigint    | foreign key, index, not null |
| `created_at`  | datetime  | not null                     |
| `updated_at`  | datetime  | not null                     |
* index on `user_id` and `server_id`
* `server_id` references `servers`, `user_id` references `users`
* `belongs_to`:
    * `user`
    * `server`
