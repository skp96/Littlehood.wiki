```js
{
    entities: {
        users: {
            id: 1,
            portfolio_id: 1,
            email: sunnyp@gmail.com
            first_name: Sunny,
            last_name: Patel,
            portfolio_value: 1000000,
            buying_power: 500000,
            transactions: [1, 6, 10],
            watchlist: 1
        }
        portfolio: {
            id: 1,
            user_id: 1,
            cash: 50000
            stocks: {
                APPL: 50,
                GS: 25
            }
        }
        watchlist: {
            id: 1,
            stocks: ["GS, "TSLA", "BAC"]
        }
        transactions: {
            1: {
                id: 1,
                user_id: 1,
                stock_id: 1,
                transaction_type: "buy",
                price: 194.58,
                shares: 350,
                date: 01-01-2019,
            }
        }
        stocks: {
            "GS": {
                stock_id: "1",
                symbol: "GS"
                name: "Goldman Sachs",
                ceo: "David Michael Solomon",
                employees: 36600,
                headquarters: "New York, New York",
                founded: 1869,
                closing price: 191.59,
                market_cap: 71.46,
                pe_ratio: 7.71,
                dividend_yield: 1.89,
                90_day_average_volume: 3052150,
                sector: "Financial Services"
            }
        }
    }
 errors: {
           login: ["Invalid username or password"],
           transaction: ["Insufficient funds"],
           search: ["Company not found"],
           watchlist: ["Company already in watchlist"]
        },
ui: {loading: true/false},
session: {currentUserId: 1},
}
```