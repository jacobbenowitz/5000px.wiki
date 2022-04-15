# Postgres Database Schema

### Table of Contents:

- [Postgres Database Schema](#postgres-database-schema)
    - [Table of Contents:](#table-of-contents)
  - [**`users`**](#users)
  - [**`profiles`**](#profiles)
  - [**`photos`**](#photos)
  - [**`follows`**](#follows)
  - [**`likes`**](#likes)
  
<br>

## **`users`**

*Standard Table*

| column name           | data type  | details                   |
| :-------------------- | :--------- | :------------------------ |
| **`id`**              | integer    | not null, primary key     |
| **`username`**        | string     | not null, indexed, unique |
| **`email`**           | string     | not null, indexed, unique |
| **`password_digest`** | string     | not null                  |
| **`session_token`**   | string     | not null, indexed, unique |
| **`first_name`**      | string     | not null                  |
| **`last_name`**       | string     | not null                  |
| **`birthday`**        | date       | -                         |
| **`city`**            | string     | -                         |
| **`country`**         | string     | -                         |
| **`about`**           | text(1200) | -                         |
| **`gender`**          | string     | -                         |
| **`created_at`**      | datetime   | not null                  |
| **`updated_at`**      | datetime   | not null                  |

Users details:

- index on `username, unique: true`
- index on `email, unique: true`
- index on `session_token, unique: true`
- `gender` verified: Male, Female, Not specified (default)
- `has_many photos`
- `has_many likes`
- `has_many follows`
- `has_many followers`

<br>

## **`profiles`**

*Standard Table with Foreign Key*

| column name          | data type | details                        |
| :------------------- | :-------- | :----------------------------- |
| **`id`**             | integer   | not null, primary key          |
| **`profile_avatar`** | image     | -                              |
| **`profile_banner`** | image     | -                              |
| **`website_url`**    | string    | -                              |
| **`instagram_url`**  | string    | -                              |
| **`lenses`**         | string    | -                              |
| **`cameras`**        | string    | -                              |
| **`user_id`**        | string    | not null, indexed, foreign key |
| **`created_at`**     | datetime  | not null                       |
| **`updated_at`**     | datetime  | not null                       |

Profiles details:

- index on `user_id`
- `user_id` references users
- `belongs_to user`

<br>

## **`photos`**

*Standard Table with Foreign Key*

| column name       | data type  | details                        |
| :---------------- | :--------- | :----------------------------- |
| **`id`**          | integer    | not null, primary key          |
| **`title`**       | string     | not null                       |
| **`description`** | text(1200) | -                              |
| **`location`**    | string     | -                              |
| **`camera`**      | string     | -                              |
| **`lens`**        | string     | -                              |
| **`user_id`**     | string     | not null, indexed, foreign key |
| **`created_at`**  | datetime   | not null                       |
| **`updated_at`**  | datetime   | not null                       |

Photos details:

- index on `user_id`
- `user_id` references `users`
- `belongs_to user`
- `has_many likes`
- `has_many likers`

<br>

## **`follows`**

*Joins Table*

| column name       | data type | details                        |
| :---------------- | :-------- | :----------------------------- |
| **`id`**          | integer   | not null, primary key          |
| **`follower_id`** | integer   | not null, indexed, foreign key |
| **`followee_id`** | integer   | not null, indexed, foreign key |
| **`created_at`**  | datetime  | not null                       |
| **`updated_at`**  | datetime  | not null                       |

Follows details:

- index on `follower_id` and `followee_id`, `unqiue: true`
- `follower_id` and `followee_id` references `users`
- `belongs_to follower`
- `belongs_to followee`

<br>

## **`likes`**

*Joins table*

| column name      | data type | details                        |
| :--------------- | :-------- | :----------------------------- |
| **`id`**         | integer   | not null, primary key          |
| **`liker_id`**   | integer   | not null, indexed, foreign key |
| **`photo_id`**   | integer   | not null, indexed, foreign key |
| **`created_at`** | datetime  | not null                       |
| **`updated_at`** | datetime  | not null                       |

Likes details:

- index on `[:liker_id, :photo_id], unique: true`
- `photo_id` references `photos`
- `liker_id` references `users`
- `belongs_to liker`
- `belongs_to photo`
