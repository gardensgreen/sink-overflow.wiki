# Users
|column name	|data type	|details|
|---------------|---------------|--------|
|id	|integer	|not null, primary key|
|username	|string	|not null, indexed, unique|
|email	|string	|not null, indexed, unique|
|hashedPassword	|string	|not null|
|createdAt	|datetime	|not null|
|updatedAt	|datetime	|not null|

* unique index on username
* unique index on email
* Users has many  
 questions  
 answers  
 comments  
 votes  

# Questions
|column name	|data type	|details|
|---------------|---------------|--------|
|id	|integer	|not null, primary key|
|title| text| not null|
|content| text| not null|
|userId|integer	|not null, foreign key|

* Questions belong to users  
* Questions have many  
answers    
votes    

# Answers
|column name	|data type	|details|
|---------------|---------------|--------|
|id	|integer	|not null, primary key|
|content| text| not null|
|userId|integer	|not null, foreign key|
|questionId|integer|not null, foreign key|

* Answers belongs to     
questions    
users    
* Answers has many     
votes    
comments    

# Comments
|column name	|data type	|details|
|---------------|---------------|--------|
|id	|integer	|not null, primary key|
|comment| text| not null|
|userId|integer	|not null, foreign key|
|answerId|integer|not null, foreign key|

Comments belongs to     
users     
answers     

# Votes
|column name	|data type	|details|
|---------------|---------------|--------|
|id	|integer	|not null, primary key|
|isDownVote| boolean| |
|userId|integer	|not null, foreign key|
|answerId|integer|not null, foreign key|
|questionId|integer|not null, foreign key|

Votes belongs to     
answers     
questions     
users     
