
### **`users`**
| **column**            | **data type** |  **details**  |
|-------------------|-----------|-----------|
|`id`               |  integer  | not null, primary key  |
|`username`         |  string   | not null, indexed , unique  |
|`password_digest`  |  string   | not null  |
|`session_token`    |  string   | not null, indexed, unique |
| `created_at`      |  datetime | not null  |
|`updated_at`       |  datetime | not null  |

* index on `username, unique: true`
* index on `session_token, unique: true`
* `has_many pins`
* `has_many boards`
* `has_many following_boards`



### **`boards`**
| column            | data type |  details  |
|-------------------|-----------|-----------|
|`id`               |  integer  | not null, primary key  |
|`name`         |  string   | not null |
|`description`  |  body  |   |
|`owner_id`    |  integer   | not null, indexed, foreign_key|
| `created_at`      |  datetime | not null  |
|`updated_at`       |  datetime | not null  |

* index on `owner_id`
* `owner_id` reference `users`
* `has_many pins`
* `has_many followers`
* `belongs_to owner`


### **`pins`**
| column            | data type |  details  |
|-------------------|-----------|-----------|
|`id`               |  integer  | not null, primary key  |
|`title`         |  string   | not null |
|`description`  |  body  |   |
|`uploader_id`    |  integer   | not null, indexed, foreign_key|
| `created_at`      |  datetime | not null  |
|`updated_at`       |  datetime | not null  |

* index on `uploader_id`
* `belongs_to uploader`
* `uploader_id` reference `users`

### **`board_pins`**
| column            | data type |  details  |
|-------------------|-----------|-----------|
|`id`               |  integer  | not null, primary key  |
|`pin_id`         |   integer   | not null, indexed, foreign_key|
|`board_id`    |  integer   | not null, indexed, foreign_key|
| `created_at`      |  datetime | not null  |
|`updated_at`       |  datetime | not null  |


### **`follows`**
| column            | data type |  details  |
|-------------------|-----------|-----------|
|`id`               |  integer  | not null, primary key  |
|`follower_id`   |  integer   | not null , indexed, foreign_key|
|`board_id`         |  integer   | not null , indexed, foreign_key|
| `created_at`      |  datetime | not null  |
|`updated_at`       |  datetime | not null  |

* `follower_id` reference `users`
* `board_id` reference `boards`

### **`comments`**
| column            | data type |  details  |
|-------------------|-----------|-----------|
|`id`               |  integer  | not null, primary key  |
|`description`  |  body  |  not null |
|`commenter_id`         |  integer   | not null , indexed, foreign_key|
|`pin_id`    |  integer   | not null, indexed, foreign_key|
| `created_at`      |  datetime | not null  |
|`updated_at`       |  datetime | not null  |

* `belongs_to commenter`
* `belongs_to pin`
* `commenter_id` reference `users`
* `pin_id` reference `pins`

### **`likes(bonus)`**
| column            | data type |  details  |
|-------------------|-----------|-----------|
|`id`               |  integer  | not null, primary key  |
|`liker_id`   |  integer   | not null , indexed, foreign_key|
|`comment_id`         |  integer   | not null , indexed, foreign_key|
| `created_at`      |  datetime | not null  |
|`updated_at`       |  datetime | not null  |

* `liker_id` reference `users`
* `comment_id` reference `comments`


