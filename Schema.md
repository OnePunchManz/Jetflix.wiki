# **Database Schema**
## Users Table
| `Users Table`     | data type | details                   |
|-------------------|-----------|---------------------------|
| User_id           | integer   | primary key               |
| Email             | string    | not null, unique, indexed |
| Password_digest   | string    | not null                  |
| credit_card_number | integer   | not null                  |
| username          | string    | not null                  |

##  Movies Table
| `Movies Table` | data type | details           |
|----------------|-----------|-------------------|
| movie_id       | integer   | primary key       |
|  Title         | string    | not null, indexed |
| Genre          | string    | optional          |
| Director       | string    | optional          |
| Actor          | string    | optional          |
| Year           | date      | optional          |

## TV Shows Table

| `TV Shows Table` | data type | details           |
|------------------|-----------|-------------------|
| tv_show_id       | integer   | primary key       |
|  Title           | string    | not null, indexed |
| Genre            | string    | optional          |
| Director         | string    | optional          |
| Actor            | string    | optional          |
| Year             | date      | optional          |

## My List Table

| `My List Table` | data type | details               |
|-----------------|-----------|-----------------------|
| list_item_no    | integer   | primary key           |
| movie_id        | integer   | foreign key, optional |
| tv_show_id      | integer   | foreign key, optional |