**User Routes**

|Request|Route|Info|
|-------|-----|----|
|GET|/api/users/:id|returns specific user info|
|POST|/api/users|returns new user info to be added to database|

**Session Routes**

|Request|Route|Info|
|-------|-----|----|
|POST|/api/session|login user|
|DELETE|/api/session|logout user|

**Portfolio Routes**

|Request|Route|Info|
|-------|-----|----|
|GET|/api/portfolios/|return current user's portfolio|
|POST|/api/portfolios/|return current user's portfolio| 

**Transactions Routes**

|Request|Route|Info|
|-------|-----|----|
|GET|/api/transactions|returns transactions made by user|
|GET|/api/transactions/:id|returns a specific transaction|
|POST|/api/transaction|adds transaction to database|

**Stock Routes**

|Request|Route|Info|
|-------|-----|----|
|GET|/api/stocks/:id|return specific stock info|
|POST|/api/stocks|adds stock to database|
|PATCH|/api/stocks/:id|updates specific stock information|

**Watchlist Routes**

|Request|Route|Info|
|-------|-----|----|
|GET|/api/watchlists/:user_id|return user's watchlist|
|POST|/api/watchlists/:watchlist_id/stock/:id|adds watchlist item to database|
|DELETE|/api/watchlists/:watchlist_id/stock/:id|removes watchlist item from database|