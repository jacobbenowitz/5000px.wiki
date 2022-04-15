# Postgres Database Schema

### Table of Contents:

  - [**`Users`**](#users)
  - [**`Profiles`**](#profiles)
  - [**`Photos`**](#photos)
  - [**`Comments`**](#comments)
  - [**`Follows`**](#follows)
  - [**`PhotoLikes`**](#photolikes)
  - [**`UserProfiles`**](#userprofiles)
  - [**`UserPhotos`**](#userphotos)
  
<br>

## **`Users`**

*Standard Table*

| column name     | data type | details                   |
| :-------------- | :-------- | :------------------------ |
| id              | integer   | not null, primary key     |
| username        | string    | not null, indexed, unique |
| email           | string    | not null, indexed, unique |
| password_digest | string    | not null                  |
| session_token   | string    | not null, indexed, unique |
| created_at      | datetime  | not null                  |
| updated_at      | datetime  | not null                  |

`Users` details:

- indexed on `username, unique: true`
- indexed on `session_token, unique: true`
- `gender inclusion: { in: ['Male', 'Female', 'Not specified']}`
- `has_many photos`
- `has_many likes`
- `has_many comments`
- `has_many follows`
- `has_many followers`
- `has_many userPhotos`
- `has_one profile`

<br>

## **`Profiles`**

*Standard Table with Foreign Key*

| column name    | data type  | details                        |
| :------------- | :--------- | :----------------------------- |
| id             | integer    | not null, primary key          |
| first_name     | string     | not null                       |
| last_name      | string     | not null                       |
| profile_avatar | string     | image url                      |
| profile_banner | string     | image url                      |
| website_url    | string     | -                              |
| instagram_url  | string     | -                              |
| lenses         | string     | -                              |
| cameras        | string     | -                              |
| birthday       | date       | -                              |
| city           | string     | -                              |
| country        | string     | -                              |
| about          | text(1200) | -                              |
| gender         | string     | -                              |
| user_id        | string     | not null, indexed, foreign key |
| created_at     | datetime   | not null                       |
| updated_at     | datetime   | not null                       |

`Profiles` details:

- indexed on `user_id`
- `user_id` references `Users`
- `belongs_to user`

<br>

## **`Photos`**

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

`Photos` details:

- indexed on `user_id`
- `user_id` references `Users`
- `belongs_to user`
- `has_many likes`
- `has_many likers`

<br>

## **`Comments`**

*Standard Table with Foreign Keys*

| column name | data type  | details                        |
| ----------- | ---------- | ------------------------------ |
| id          | integer    | not null, primary key          |
| body        | text(1200) | not null                       |
| photo_id    | integer    | not null, indexed, foreign key |
| user_id     | string     | not null, indexed, foreign key |
| created_at  | datetime   | not null                       |
| updated_at  | datetime   | not null                       |

`Comments` details:

- indexed on `user_id` and `photo_id`
- `user_id` references `Users`
- `photo_id` references `Photos`
- `belongs_to user`
- `belongs_to photo`

<br>

## **`Follows`**

*Joins Table*

| column name       | data type | details                        |
| :---------------- | :-------- | :----------------------------- |
| **`id`**          | integer   | not null, primary key          |
| **`follower_id`** | integer   | not null, indexed, foreign key |
| **`followee_id`** | integer   | not null, indexed, foreign key |
| **`created_at`**  | datetime  | not null                       |
| **`updated_at`**  | datetime  | not null                       |

`Follows` details:

- index on `follower_id` and `followee_id`, `unqiue: true`
- `follower_id` and `followee_id` references `Users`
- `belongs_to follower`
- `belongs_to followee`

<br>

## **`PhotoLikes`**

*Joins table*

| column name      | data type | details                        |
| :--------------- | :-------- | :----------------------------- |
| **`id`**         | integer   | not null, primary key          |
| **`liker_id`**   | integer   | not null, indexed, foreign key |
| **`photo_id`**   | integer   | not null, indexed, foreign key |
| **`created_at`** | datetime  | not null                       |
| **`updated_at`** | datetime  | not null                       |

`Likes` details:

- index on `[:liker_id, :photo_id], unique: true`
- `photo_id` references `Photos`
- `liker_id` references `Users`
- `belongs_to liker`
- `belongs_to photo`


## **`UserProfiles`**

*Joins table*

| column name      | data type | details                        |
| :--------------- | :-------- | :----------------------------- |
| **`id`**         | integer   | not null, primary key          |
| **`user_id`**    | integer   | not null, indexed, foreign key |
| **`profile_id`** | integer   | not null, indexed, foreign key |
| **`created_at`** | datetime  | not null                       |
| **`updated_at`** | datetime  | not null                       |

`UserProfiles` details:

- indexed on `user_id`
- `profile_id `references `Profiles`
- `user_id` references `Users`


## **`UserPhotos`**

*Joins table*

| column name      | data type | details                        |
| :--------------- | :-------- | :----------------------------- |
| **`id`**         | integer   | not null, primary key          |
| **`user_id`**    | integer   | not null, indexed, foreign key |
| **`photo_id`**   | integer   | not null, indexed, foreign key |
| **`created_at`** | datetime  | not null                       |
| **`updated_at`** | datetime  | not null                       |

`UserPhotos` details:

- indexed on `user_id`
- `photo_id `references `Photos`
- `user_id` references `Users`