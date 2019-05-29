# **Frontend Routes**
Components are organized as follows:
* Root
* * App
* * * NavBar
* * * Main Components
* * * Footer

The following routes, defined in App, will render components between NavBar and Footer.

* /
* * Splash - introduction page displaying login and signup options
* /signup
* * SessionForm - a form displaying input fields for user to signup
* /loggin
* * SessionForm - a form displaying input fields for user to login
* /home
* * Graph Components: portfolio graph, sector graph, value per asset graph
* * WatchList Component: contains stocks component to show all stocks being watched
* * News Component: displays recent news
* * Transaction Component: displays a log of recent transactions
* /ticker
* * Graph Components: stock graph
* * Transaction Component: displays buy/sell option
* * Company Info Component: displays information about the company associated with ticker
* * News Component: displays recent news
* /account
* * Account Component: displays information about portfolio value, cash, and buying power. Displays log of all previous transactions