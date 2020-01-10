# Database Schema


***

## `users`
| **Column Name** | **Data Type** | **Notes** |
|-----------------|---------------|-----------| 
| `id` | integer | not null, primary key |
| `username` | string | not null, unique, indexed |
| `email` | string | not null, unique, indexed |
| `password_digest` | string | not null |
| `session_token` | string | indexed, not null, unique |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

## `projects`
| **Column Name** | **Data Type** | **Notes** |
|-----------------|---------------|-----------| 
| `id` | integer | not null, primary key |
| `title` | string | not null |
| `body` | text | not null |
| `author_id` | integer | not null, indexed, foreign key |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

`author_id` is a foreign key referencing `users`

## `comments`
| **Column Name** | **Data Type** | **Notes** |
|-----------------|---------------|-----------| 
| `id` | integer | not null, primary key |
| `body` | text | not null |
| `author_id` | integer | not null, indexed, foreign key |
| `project_id` | integer | not null, indexed, foreign key |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

`author_id` is a foreign key referencing `users`

`project_id` is a foreign key referencing `projects`

## `steps`
| **Column Name** | **Data Type** | **Notes** |
|-----------------|---------------|-----------| 
| `id` | integer | not null, primary key |
| `title` | string | not null |
| `body` | text | not null |
| `project_id` | integer | not null, indexed, foreign key |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

`project_id` is a foreign key referencing `projects`