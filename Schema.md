# NoSQL Database Schema

## `users`
|   document_key  | data_type |  details |
|:---------------:|:---------:|:--------:|
|      email      |   string  | required |
| password_digest |   string  | required |
|     username    |   string  |          |
|      fname      |   string  | required |
|      lname      |   string  | required |
|       bio       |    text   |          |
|    home_court   |   array   | park IDs |
| favorite_sports |   array   |          |
|    created_at   |  datetime | required |
|    updated_at   |  datetime | required |

## `events`
| document_key | data_type |  details |
|:------------:|:---------:|:--------:|
|   location   |   string  | required |
|   date_time  |  datetime | required |
|     sport    |   string  | required |
|     skill    |   string  |          |
|   team_size  |  integer  | required |
|     teams    |   array   | required |
|  created_at  |  datetime | required |
|  updated_at  |  datetime | required |

