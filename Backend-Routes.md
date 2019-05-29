**User Routes**

|Request|Action|Route|Info|
|-------|------|-----|----|
| POST  |CREATE|/api/users/|signup new user|
| GET   |SHOW  |/api/users/:id|returns user information|

**Session Routes**

|Request|Action|Route|Info|
|-------|------|-----|----|
|POST   |CREATE|/api/session|creates a new login session for user|
|DELETE |DESTROY|/api/session|logs user out of current session|

**Portfolio Routes**

|Request|Action|Route|Info|
|-------|------|-----|----|
| POST  |CREATE|/api/portfolios/| creates a portfolio for the current user
| GET   |SHOW  |/api/portfolios/:id| returns the current user's portfolio
| DELETE|DESTROY|/api/portfolios/:id| delete user portfolio

**Transactions Routes**

|Request|Action|Route|Info|
|-------|------|-----|----|
|POST   |CREATE|/api/transactions/| creates a transaction
|GET    |INDEX |/api/transactions | returns all transactions


**Stock Routes**

|Request|Action|Route|Info|
|-------|------|-----|----|
|POST   |CREATE|/api/stocks/| creates a stock
|GET    |INDEX |/api/stocks/| returns all stocks
|GET    |SHOW  |/api/stocks/:id| returns a specific stock
|PATCH  |UPDATE|/api/stocks/:id| updates a specific stock

**Watchlist Routes**

|Request|Action|Route|Info|
|-------|------|-----|----|
|POST   |CREATE|/api/watchlists/| creates a watchlist
|GET    |SHOW  |/api/watchlists/:id| returns a specific watchlist
|DELETE |DESTROY|/api/watchlists/:id| removes a specific watchlist
