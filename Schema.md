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

## `parks`
|   document_key   | data_type |   details   |
|:----------------:|:---------:|:-----------:|
|      address     |   string  | required    |
|       name       |   string  |   required  |
|      zipcode     |  integer  |   required  |
|      borough     |   string  |   required  |
|        lat       |           |   required  |
|        lng       |           |   required  |
| available_sports |   array   | sport names |
|    created_at    |  datetime |   required  |
|    updated_at    |  datetime |   required  |

## `teams`
| document_key | data_type |        details        |
|:------------:|:---------:|:---------------------:|
|   team_name  |   string  |                       |
|  num_players |  integer  |        required       |
|    players   |   array   |       player IDs      |
|   event_id   |  integer  | required, foreign key |
|  created_at  |  datetime |        required       |
|  updated_at  |  datetime |        required       |

## `posts`
| document_key | data_type |        details        |
|:------------:|:---------:|:---------------------:|
|    user_id   |  integer  | required, foreign key |
|     body     |    text   |        required       |
|   event_id   |  integer  | required, foreign key |
|  created_at  |  datetime |        required       |
|  updated_at  |  datetime |        required       |

## `connections`
| document_key | data_type |          details         |
|:------------:|:---------:|:------------------------:|
| connector_id |   string  |   required, foreign key  |
| connected_id |   string  |   required, foreign key  |
|   accepted   |  boolean  | required, default: false |
|  created_at  |  datetime |         required         |
|  updated_at  |  datetime |         required         |