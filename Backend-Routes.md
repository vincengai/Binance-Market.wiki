## HTML ##
 
 * `GET /` `StaticPagesController#root`


## API Endpoints ##
 * `GET /api/users` - Returns id, username and email of each User for the User Search feature
 * `POST /api/users` - Sign up

## Session
  * `POST /api/session` - login
  * `DELETE /api/session` - logout

## Coins ##
  * `GET /api/coins` - returns list of coins
  * `Get /api/coins/:id` - returns specified coin

## Transactions ##
  * `GET /api/transactions` - returns all of the user's processing transactions
  * `GET /api/transactions/:id` - returns specified transaction
  * `PATCH /api/transactions/:id` - edits specified transaction 
  * `DELETE /api/transactions/:id` - removes specified transaction`

