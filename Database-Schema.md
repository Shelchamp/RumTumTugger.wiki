### users

| column name     | data type     | details                  |
| --------------- |:-------------:| ------------------------:|
| id              |   integer     |   not null, primary key  |
| username        |   string      |   not null, indexed      |
| password_digest |   string      |   not null               |
| session_token   |   string      |   not null, indexed      |