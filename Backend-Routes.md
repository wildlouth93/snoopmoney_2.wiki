# HTML
* **GET** / StaticPagesController#root

# API Endpoints
## users
* **POST** /api/users - sign up
* **SHOW** /api/users/user_id - show user page 

## session
* **POST** /api/session - log in 
* **DELETE** /api/session - log out

## watchlist
* **POST** /api/watchlists -- create new watchlist
* **GET** /api/watchlists/:watchlistID -- shows individual watchlist
* **PATCH** /api/watchlists/:watchlistID -- edit watchlist with new watchlistItem

## holdings
* **GET** /api/holdings -- returns holdings
* **POST** /api/holdings -- creates holding
*** GET** /api/holdings/:holdingID -- returns individual holding 
* **PATCH** /api/holdings/:holdingID -- edit holding, buy more stock
* **DELETE** /api/holdings/:holdingID -- delete holding, sell stock

## company 
* **GET** ???/companies -- returns companies according to search params
