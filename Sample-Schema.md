# Database Schema

### Users
| Column Name | Data Type | Details |
| :---        | :---     | :--- |
| id          | integer | not null, primary key |
| fname | string | not null |
| lname | string | not null |
| email | string | not null, indexed, unique |
| username | string | not null, indexed, unique |
| session_token | string | not null, unique |
| password_digest | string | not null |
| created_at | datetime | not null |
| updated_at | datetime | not null |
* index on email, unique: true
* index on session_token, unique: true

### Stocks
| Column Name | Data Type | Details |
| :---        | :---     | :--- |
| symbol_id   | string | not null, primary key |
| user_id | integer | not null, indexed, foreign key, index |
| name | string | not null |
| created_at | datetime | not null |
| updated_at | datetime | not null |
* user_id references Users
* index on user_id

### Portfolios
| Column Name | Data Type | Details |
| :---        | :---      | :--- |
| id          | integer   | not null, primary key|
| user_id     | integer   | not null, indexed, foreign key, unique|
| transaction_id | integer | not null, indexed, foreign key, unique|
* user_id references Users
* index on user_id
* user_id unique: true
* transaction_id references Transactions
* index on transaction_id
* transaction_id unique: true

### Portfolios Joins 
| Column Name | Data Type | Details |
| :---        | :---      | :---    |
| id          | integer   | not null, primary key|
| portfolio_id| integer   | not null, foreign key, unique|
| stock_id    | integer   | not null, foreign key, unique|
* portfolio_id references Portfolios
* stock_id references Stocks
* portfolio_id, unique: true,
* stock_id, unique: true

### Watchlists
| Column Name | Data Type | Details |
| :---        | :---     | :--- |
| id          | integer | not null, primary key |
| user_id | integer | not null, indexed, foreign key, unique |
| created_at | datetime | not null |
| updated_at | datetime | not null |
* user_id references Users
* index on user_id 
* user_id unique: true

### Watchlist Joins
| Column Name | Data Type | Details |
| :---        | :---      | :---    |
| id          | integer | not null, primary key |
| stock_id | integer | not null, indexed, foreign key, unique |
| watchlist_id | integer | not null, indexed, foreign key, unique |
* stock_id references Stocks
* watchlist_id references Watchlists
* stock_id, unique: true
* watchlist_id, unique: true


### Transactions
| Column Name | Data Type | Details |
| :---        | :---      | :---    |
| id          | integer   | not null, indexed, unique|
| portfolio_id | integer  | not null, indexed, foreign key, unique|
| symbol_id    | integer   | not null, indexed, foreign key, unique|
| purchase price | integer | not null|
| shares | integer | not null | 
* portfolio references Portfolios
* symbol_id references Stocks
* index on portfolio
* index on symbol_id 
* portfolio_id, unique: true,
* symbol_id, unique: true