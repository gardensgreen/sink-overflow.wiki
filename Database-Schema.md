# User
|column name	|data type	|details|
|---------------|---------------|--------|
|id	        |integer        |not null, primary key|
|username	|string	        |not null, indexed, unique|
|email	        |string	        |not null, indexed, unique|
|hashedPassword	|string	        |not null|
|createdAt	|datetime	|not null|
|updatedAt	|datetime	|not null|

# Song
|column name	|data type	|details|
|---------------|---------------|--------|
|id	        |integer	|not null, primary key|
|title          |string         |not null|
|songUrl        |string         |not null|
|artworkUrl     |string         |        |
|userId         |integer        |not null, foreign key -> User.id |
|createdAt	|datetime	|not null|
|updatedAt	|datetime	|not null|

