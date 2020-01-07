Welcome to the FullStack-Project- wiki!
# Users #

| Column Name     | Data Type   | Details  |
| --------------- |:-----------:| :-----:|
| `id`             |integer      | null:false primary key|
| `first_name` 	   | string	 | null: false |
| `last_name`	   | string	 | null: false |
| `state`          | string      | null: false |
| `email`          | string      | null: false, indexed, unique|
| `session_token`  | string      | null: false, indexed |
| `password_digest`| string      | null: false |
| `created_at`	   | datetime	 | null: false |
| `updated_at`	   | datetime	 | null: false |

# Coins #

| Column Name     | Data Type   | Details   |
| --------------- |:-----------:| :--------:|
| `id`            |integer      | null:false, primary key|
| `name` 	  | string	| null: false, indexed   |
| `symbol`	  | string	| null: false |
| `opening_price` | float       | null: false |
| `lowest_price`  | float       | null: false |
| `highest_price` | float       | null: false |
| `closing_price` | float       | null: false |
| `volume`        | integer     | null: false |
| `created_at`	  | datetime	| null: false |
| `updated_at`	  | datetime	| null: false |

# Wallets #
| Column Name     | Data Type   | Details   |
| --------------- |:-----------:| :--------:|
| `id`            |integer      | null:false primary key|
| `symbol`        | string	| null: false, indexed  |
| `name`	  | string	| null: false, indexed  |
| `user_id`       | integer     | null: false, foreign key |
| `wallet_address`| string      | null: false |
| `created_at`	  | datetime	| null: false |
| `updated_at`	  | datetime	| null: false |

# Wallet_Transaction #
| Column Name     | Data Type   | Details   |
| --------------- |:-----------:| :--------:|
| `id`            | integer     | null:false, primary key  |
| `wallet_id`	  | string	| null: false, foreign key |
| `user_id`       | integer     | null: false, foreign key |
| `wallet_address`| string      | null: false |
| `type`          | string      | null: false |
| `quantity`      | integer     | null: false |
| `price`         | float       | null: false |
| `created_at`	  | datetime	| null: false |
| `updated_at`	  | datetime	| null: false |

# Watchlist #
| Column Name     | Data Type   | Details   |
| --------------- |:-----------:| :--------:|
| `id`            | integer     | null:false, primary key  |
| `user_id`       | integer     | null: false, foreign key |
| `coin_id`      | integer     | null: false, foreign key |
| `created_at`	  | datetime	| null: false |
| `updated_at`	  | datetime	| null: false |