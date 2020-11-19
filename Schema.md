## `users`
| column name     | data type | details               |
|-----------------|:---------:|-----------------------|
| `id`              | integer   | not null, primary key |
| `email`           | string    | not null, unique, indexed              |
| `first_name`      | string    | not null              |
| `last_name`      | string    | not null              |
| `password_digest` | string    | not null              |
| `session_token`   | string    | not null, indexed, unique              |
| `created_at`      | datetime  | not null              |
| `updated_at`      | datetime  | not null              |


## `classes`
| column name | data type | details               |
|-------------|:---------:|-----------------------|
| `id`          | integer   | not null, primary key |
| `creator_id`  | integer   | not null, indexed, foreign key              |
| `title`       | string    | not null              |
| `created_at`  | datetime  | not null              |
| `updated_at`  | datetime  | not null              |

* `creator_id` references `users`

## `decks`
| column name  | data type | details               |
|--------------|:---------:|-----------------------|
| `id`           | integer   | not null, primary key |
| `title`        | string    | not null              |
| `objective`    | string    |                       |
| `created_at`   | datetime  | not null              |
| `updated_at`   | datetime  | not null              |

* `class_id` references `classes`

## `categories`
| column name  | data type | details               |
|--------------|:---------:|-----------------------|
| `id`           | integer   | not null, primary key |
| `category`     | string    | not null              |
| `deck_id`      | integer   | not null, indexed, foreign_key |
| `created_at`   | datetime  | not null              |
| `updated_at`   | datetime  | not null              |

* `deck_id` references `decks`
* `deck_id`+`category` unique

## `cards`
| column name   | data type | details               |
|---------------|:---------:|-----------------------|
| `id`            | integer   | not null, primary key |
| `deck_id`       | integer   | not null, indexed, foreign key |
| `question`      | text      | not null              |
| `answer`        | text      | not null              |
| `created_at`    | datetime  | not null              |
| `updated_at`    | datetime  | not null              |

* `deck_id` references `decks`

## `views`
| column name   | data type | details               |
|---------------|:---------:|-----------------------|
| `id`            | integer   | not null, primary key |
| `user_id`       | integer   | not null, indexed, foreign key |
| `card_id`       | integer   | not null, indexed, foreign key |
| `user_score`    | integer   |                       |
| `created_at`    | datetime  | not null              |
| `updated_at`    | datetime  | not null              |

* `user_id` references `users`
* `card_id` references `cards`

