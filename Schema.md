
<img width="1615" height="815" alt="supabase-schema" src="https://github.com/user-attachments/assets/7cbc9fda-fa3f-48e0-802d-6db84a5894b8" />

## Table `users`

### Columns

| Name | Type | Constraints |
|------|------|-------------|
| `id` | `uuid` | Primary |
| `username` | `text` |  Unique |
| `profile_image` | `text` |  Nullable |
| `description` | `text` |  Nullable |
| `created_at` | `timestamptz` |  |

## Table `collection`

### Columns

| Name | Type | Constraints |
|------|------|-------------|
| `id` | `uuid` | Primary |
| `time_added` | `timestamptz` |  |
| `user_id` | `uuid` |  |
| `album_id` | `text` |  |

## Table `listened`

### Columns

| Name | Type | Constraints |
|------|------|-------------|
| `id` | `uuid` | Primary |
| `time_added` | `timestamptz` |  |
| `user_id` | `uuid` |  |
| `album_id` | `text` |  |

## Table `ratings`

### Columns

| Name | Type | Constraints |
|------|------|-------------|
| `id` | `uuid` | Primary |
| `time_added` | `timestamptz` |  |
| `user_id` | `uuid` |  |
| `album_id` | `text` |  |
| `rating` | `text` |  |

## Table `albums`

### Columns

| Name | Type | Constraints |
|------|------|-------------|
| `id` | `text` | Primary |
| `release_date` | `text` |  Nullable |
| `title` | `text` |  |
| `cover_url` | `text` |  |
| `artist` | `text` |  |

## Table `follows`

### Columns

| Name | Type | Constraints |
|------|------|-------------|
| `id` | `uuid` | Primary |
| `follower_id` | `uuid` |  |
| `following_id` | `uuid` |  |
| `created_at` | `timestamp` |  Nullable |

## Table `listen_later`

### Columns

| Name | Type | Constraints |
|------|------|-------------|
| `id` | `uuid` | Primary |
| `user_id` | `uuid` |  |
| `album_id` | `text` |  |
| `time_added` | `timestamp` |  Nullable |

## Table `want`

### Columns

| Name | Type | Constraints |
|------|------|-------------|
| `id` | `uuid` | Primary |
| `user_id` | `uuid` |  |
| `album_id` | `text` |  |
| `time_added` | `timestamp` |  Nullable |

