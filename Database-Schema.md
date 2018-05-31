### users
--------------------------------------------------------------
| column name     | data type     | details                  |
| --------------- |:-------------:| ------------------------:|
| id              |   integer     |   not null, primary key  |
| username        |   string      |   not null, indexed      |
| password_digest |   string      |   not null               |
| session_token   |   string      |   not null, indexed      |
| follower_id     |   integer     |   foreign key (references users), indexed                       |

### users
--------------------------------------------------------------
| column name     | data type     | details                  |
| --------------- |:-------------:| ------------------------:|
| id              |   integer     |   not null, primary key  |
| username        |   string      |   not null, indexed      |
| password_digest |   string      |   not null               |
| session_token   |   string      |   not null, indexed      |
| follower_id     |   integer     |   foreign key (references users), indexed                       |

### following
--------------------------------------------------------------

| column name     | data type     | details                  |
| --------------- |:-------------:| ------------------------:|
| id              |   integer     |   not null, primary key                       |
| followee_id     |   integer     |   foreign key (references users), not null, indexed      |
| follower_id     |   integer     |   foreign key (references users), not null, indexed      |


### tags
--------------------------------------------------------------

| column name     | data type     | details                  |
| --------------- |:-------------:| ------------------------:|
| id              |   integer     |   not null, primary key  |
| tag             |   string      |   not null               |


### taggings
--------------------------------------------------------------

| column name     | data type     | details                  |
| --------------- |:-------------:| ------------------------:|
| id              |   integer     |   not null, primary key  |
| post_id         |   integer     |   foreign key (references posts), not null, indexed      |
| tag_id          |   integer     |   foreign key (references tags), not null, indexed       |


### likes
--------------------------------------------------------------

| column name     | data type     | details                  |
| --------------- |:-------------:| ------------------------:|
| id              |   integer     |  not null, primary key   |
| post_id         |   integer     |  foreign key (references posts), not null, indexed      |
| user_id         |   integer     |  foreign key (references users), not null, indexed      |


