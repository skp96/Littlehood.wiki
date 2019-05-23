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
| id          | integer | not null, primary key |
| user_id | integer | not null, foreign key, index |
| name | string | not null |
| symbol | string | not null |
| change | string | not null |
| perc_change | string | not null |
| description | text | not null |
| ceo | string | not null |
| employees | integer | not null |
| headquarters | string | not null |
| founded | integer | not null |
| market_cap | float | not null |
| price_earnings_ratio | float | not null |
| dividend_yield | float | not null |
| average_volume | float | not null |
| sector | string | not null | 
| created_at | datetime | not null |
| updated_at | datetime | not null |
* user_id references Users
* index on user_id 
* watchlist_id references Watchlists
* index on watchlist_id
* watchlist_id is unique
* portfolio_id references Portfolios
* index on portfolio_id
* portfolio_id is unique

### Portfolios
| Column Name | Data Type | Details |
| :---        | :---      | :--- |
| id          | integer   | not null, primary key|
| user_id     | integer   | not null, indexed, foreign key, unique|
| transaction_id | integer | not null, indexed, foreign key, unique|

### Portfolios Joins 
| Column Name | Data Type | Details |
| :---        | :---      | :---    |
| id          | integer   | not null, primary key|
| portfolio_id| integer   | not null, foreign key, unique|
| stock_id    | integer   | not null, foreign key, unique|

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
* watchlist_id references watchlist
* [:watchlist_id, :crypto_id], unique: true

### Transactions
| Column Name | Data Type | Details |
| :---        | :---      | :---    |
| id          | integer   | not null, indexed, unique|
| portfolio_id | integer  | not null, indexed, foreign key, unique|
| stock_id    | integer   | not null, indexed, foreign key, unique|
| purchase price | integer | not null|
| shares | integer | not null | 