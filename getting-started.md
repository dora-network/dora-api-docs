# Getting started with the DORA API

- [Getting started with the DORA API](#getting-started-with-the-dora-api)
  - [Introduction](#introduction)
  - [Authentication](#authentication)
    - [Bearer Token](#bearer-token)
    - [API Key](#api-key)
      - [API Key Management via DORA UI](#api-key-management-via-dora-ui)
      - [API Key Management via API](#api-key-management-via-api)
    - [Using the API Key for Authentication](#using-the-api-key-for-authentication)
    - [Listing your API Keys](#listing-your-api-keys)
    - [Revoking an API Key](#revoking-an-api-key)
    - [Logging in to the DORA UI via API key](#logging-in-to-the-dora-ui-via-api-key)
    - [Streaming APIs](#streaming-apis)
    - [Market Data](#market-data)
    - [User Specific Data](#user-specific-data)
  - [Using the API](#using-the-api)
    - [User configuration](#user-configuration)
    - [Deposits And Withdrawals](#deposits-and-withdrawals)
    - [Assets](#assets)
      - [Coupons](#coupons)
    - [Order books](#order-books)
    - [Orders](#orders)
      - [Submitting orders](#submitting-orders)
        - [Conditional Orders](#conditional-orders)
          - [Adding take profit / stop loss to an open position](#adding-take-profit--stop-loss-to-an-open-position)
        - [Error responses for invalid orders](#error-responses-for-invalid-orders)
      - [Cancelling orders](#cancelling-orders)
      - [Updating orders](#updating-orders)
      - [Querying orders](#querying-orders)
      - [Closing positions](#closing-positions)
      - [Bulk order placement](#bulk-order-placement)
    - [Ledgers](#ledgers)
    - [Accounts](#accounts)
      - [Creating isolated accounts](#creating-isolated-accounts)
        - [Example: first and second trade on the same bond](#example-first-and-second-trade-on-the-same-bond)
      - [The Global Account cash reserve](#the-global-account-cash-reserve)
      - [Maximum leverage](#maximum-leverage)
        - [Example: Setting leverage on an order](#example-setting-leverage-on-an-order)
        - [When the leverage limit drops to 1x with a position still open](#when-the-leverage-limit-drops-to-1x-with-a-position-still-open)
    - [Leverage operations](#leverage-operations)
      - [Virtual borrowing](#virtual-borrowing)
      - [Borrowing and repaying](#borrowing-and-repaying)
      - [Leverage accrued interest (LAI)](#leverage-accrued-interest-lai)
    - [Reporting](#reporting)
      - [Trades](#trades)
      - [Transactions](#transactions)
    - [Historical Data](#historical-data)

## Introduction

The DORA platform (U.S. Patent 12,596,578) provides a digital marketplace for trading fractionalized bonds
opening a new era of financial inclusion.

The DORA API allows developers to interact with the platform programmatically,
enabling them to build applications that can trade, make markets, manage positions
and analyse market data on the DORA platform.

## Authentication

At present, DORA's API requires authentication via a Bearer token or an API key.

### Bearer Token

To obtain a Bearer token, you need to log in to the DORA UI using your credentials.

Once logged in, you can find your authentication token in the user menu by clicking
on your user avatar in the top right corner.

Click on the `COPY TOKEN` button to copy your authentication token to the clipboard.

You can then use this token to authenticate your API requests by including it in the
`Authorization` header as follows:

```html
Authorization: Bearer <your-authentication-token></your-authentication-token>
```

Authentication tokens are valid for a limited time and will need to be refreshed
periodically using the method above.

### API Key

#### API Key Management via DORA UI

Log into DORA as usual, using the user menu in the top right corner,

![User Menu](./images/dora-ui-top-right.png)

choose the account settings option from the menu.

![Full User Menu](./images/dora-ui-user-menu.png)

This will load the account settings page where you will be able to generate
your API keys.

![API Key Generator](./images/dora-ui-api-key-generation.png)

In the `Label` box, give a name for your api, this is to help you remember what the key is for.

You can optionally set an expiration date for the key. If an expiration date is set
the key will automatically become invalid at the expiration time.

Click the `Generate Key` button to generate the key, you will be presented with a
dialog presenting you with the key id, the label you selected, and the generated key.

You will be warned to save the generated key as it cannot be displayed again after
you close the dialog.

The keys you have generated will be listed below the API Key Generation section. To revoke
any key, choose the key you want to revoke and press the `Revoke` button.

#### API Key Management via API

To create an API key for the first time, you will need to use your Bearer token
to authenticate the request. Follow the steps above to obtain your authentication token.

> Note: This authentication token is refreshed periodically for security reasons.
> if you encounter authentication issues while using the API, please repeat the
> steps above to obtain a new token, then try again.

Once you have your authentication token, you can use the following `curl` command
to request a new API key:

```bash
curl -L -X POST -H "Authorizatio: Bearer <YOUR TOKEN>" -H "Content-Type: application/json" --data '{"label": "your-label-for-identifying-this-key"}' https://staging.dora.co/v1/user/apikey
```

If you receive an error response like this:

```json
{
  "error": "unauthorized: token has invalid claims: token is expired",
  "metadata": {
    "status_code": 401,
    "trace_id": "staging-019b9916-a6cb-7f12-a897-f1a7ca750ee7",
    "request_id": "staging-019b9916-a6cb-7f15-89d5-0a7023e32dac"
  }
}
```

The authorization key you provided is invalid or expired. See note above for details.
Obtain a new token from the DORA UI and try again.

If the request is successful, you will receive a response like this:

```json
{
  "data": {
    "key_id": "unique identifier for your key",
    "api_key": "your-generated-api-key",
    "label": "your-label-for-identifying-this-key"
  },
  "metadata": {
    ... metadata fields ...
  }
}
```

The `key_id` is the unique identifier for your api key and will be required when you
want to delete the key. When requesting your list of keys, this identifier is provided
in the response.

The `label` is the identifying label you provided when creating the key.

The `api_key` is the key you will use to authenticate your API requests to DORA. Please
store this value securely, as it will not be shown again. If you lose this value, you
will need to delete the key and create a new one.

### Using the API Key for Authentication

Once you have generated your API key, you can use it to authenticate your requests to
DORA's API. To do this, replace the `Bearer <token>` part of your Authorization header
with `ApiKey <your-generated-api-key>`

**Example:**

Replace this:

```bash
curl -L -X GET -H "Authorization: Bearer <token> ...

```

With this:

```bash
curl -L -X GET -H "Authorization: ApiKey <your-generated-api-key> ...
```

For streaming API requests, you need to provide the api key as a query parameter instead of in the header.
The query parameter to pass is `x-api-key`.

**Example:**

```bash
wscat -c "wss://staging.dora.co:8085/v1/orderbooks/<order_book_id>/open/stream?since=2026-01-01T09:28:23.687804Z&x-api-key=<your-generated-api-key>
```

### Listing your API Keys

Once you have your generated API keys, you can start using them to authenticate your requests.
You can test that your key is working by listing your existing API keys.

```bash
curl -L -H "Authorization: ApiKey <your-generated-api-key>" -H "Content-Type: application/json" https://staging.dora.co/v1/user/apikey
```

You should receive a response like this:

```json
{
  "data": {
    "api_keys": [
      {
        "user_id": "your-user-id",
        "key_id": "unique identifier for your key",
        "label": "your-label-for-identifying-this-key",
        "expires_at": null,
        "is_active": true
      },
    ]
  },
  "metadata": {
    ... metadata fields ...
  }
}
```

### Revoking an API Key

To revoke an API key, you will need the `key_id` of the key you want to delete.
It is recommended to create a new API key before revoking an existing one to avoid any disruption in service.
Once you have created a new key, you can use the key in the request to revoke the old key.

If you revoked an API key that is currently in use, and you don't have another valid API key,
you will need to login to the DORA UI to generate a new authentication token to create a new API key.

To revoke an API key, you can make a `PUT` request to the following endpoint: `https://staging.dora.co/v1/user/apikey/{key-id}/revoke`

**Example:**

```bash
curl -L -X PUT -H "Authorization: ApiKey <your-generated-api-key>" -H "Content-Type: application/json" https://staging.dora.co/v1/user/apikey/{key_id}/revoke
```

### Logging in to the DORA UI via API key

The user's API key can also be used to log in to the DORA trading UI directly. Simply direct your browser to the
base URL for the DORA UI and use the `/login?apikey=<your-api-key>` path. E.g. `https://<base-dora-url>/login?apikey=<your-api-key>`.
This will allow users to be authenticated by their API key instead of having to use a username and password combination
and bypass the login screen for direct access to the DORA UI.

### Streaming APIs

DORA provides several websocket endpoints for real-time data streaming. These endpoints allow you to receive updates on
market data, user orders, transactions, and ledgers.

For streaming endpoints that require authentication, you need to provide your API key or bearer token as a query parameter.

For Bearer token authentication, use the `token` query parameter:

`GET /v1/user/{user_id}/orders/all/stream?token=<your-authentication-token>`

For API key authentication, use the `x-api-key` query parameter:

`GET /v1/user/{user_id}/orders/all/stream?x-api-key=<your-generated-api-key>`

All streaming endpoints allow users to fetch historical data before receiving the real-time updates. This is useful for
cases where you want to start processing data from a specific point in time. For example, if you disconnected from DORA
for a while, you can fetch the data you missed when not connected, before subscribing to the real-time updates.

### Market Data

The following endpoints are available for market data streaming:

`GET /v1/orderbook/{orderbook_id}/open/stream?[since=YYYY-MM-DDTHH:mm:ssZZZ]` provides L3 order book updates for the given order book.

`GET /v1/charts/{orderbook_id}/candle/stream?[since=YYYY-MM-DDTHH:mm:ssZZZ]&[resolution=XX]` provides candlestick bars
for the chosen resolution (e.g., 1 minute, 5 minutes, etc.) for the given order book. If no resolution is specified,
the default is 1 minute.

`GET v1/trades/{orderbook_id}/stream?[since=YYYY-MM-DDTHH:mm:ssZZZ]` provides trades that have been executed on the given order book,
i.e. tick data for the order book. This includes information about the price, volume, and time of each trade.
This endpoint is useful for tracking the history of trades and understanding market activity.

`GET /v1/prices/stream?[since=YYYY-MM-DDTHH:mm:ssZZZ]` provides the latest price updates for all assets on the DORA platform.
This endpoint is useful for tracking the current price of assets and understanding market trends.

It is also possible to filter the price stream by specific asset IDs using the `asset_id` query parameter
`GET /v1/prices/stream?asset_id={asset_id1}`.

To get a one-time snapshot of the current prices for all assets, you can use the endpoint: `GET /v1/price` which returns
the latest price for all assets on the DORA platform. If you want a one-time snapshot of the price for a specific asset only,
you can use the endpoint: `GET /v1/price/asset/{asset_id}`.

> **Note**: It is important to note that the price stream, or price snapshot endpoints should be used to get the latest price
> an asset is trading at on it's associated order book. This is due to the liquidity pool model used by DORA, where each order book
> is backed by a liquidity pool that determines the price of the asset based on supply and demand. All orders, whether market or limit
> orders, are matched against the liquidity pool.
>
> When a market order is placed, it is executed at the best available price in the liquidity pool. If the size of the market order
> is sufficiently large, it may impact the price of the asset in the liquidity pool, and move the price towards the top of the order book.
> If this happens, the market order may be partially filled by the liquidity pool until the price reaches the top of the order book, at
> which point, the resting orders on the order book are matched against the liquidity pool until they are filled. The remaining quantity of
> the market order is then filled at the new price level until it is completely filled, or the price moves an reaches the new top of the order book.
>
> When a limit order is placed, the matching engine will check the liquidity pool for the best available price. If the price set by
> the liquidity pool is better than the limit price set by the user, the order will be filled at the liquidity pool price.
> If the limit price is better than the liquidity pool price, the order will be added to the order book and matched when the price
> conditions are met.
>
> It is possible for large limit orders to impact the liquidity pool price as well, if the order size is sufficiently large.
> In this case, the limit order will be filled by the liquidity pool, if the pool price moves enough to trigger the next level of
> orders on the order book, they will continue to be filled and move the price until the orders on the order book are exhausted,
> and the price has not moved sufficiently to match against the top of the order book.
>
> It is also important to note that the mid price calculated from the best bid and ask prices in the order book may not be better
> than the liquidity pool price. This is why it is recommended to use the price stream or price snapshot endpoints to determine
> the latest asset price when market making or trading on the DORA platform.

`GET /v1/orderbook/{orderbook_id}/balances/stream?[since=YYYY-MM-DDTHH:mm:ssZZZ]` provides updates on the balances of the base and
quote asset of the order book. The balances provide a view of the current liquidity available in the underlying liquidity pool
associated with the order book.

> **Multiplexed alternative:** for a single connection that carries requests, responses, and notifications for many streams at once, see the [Multiplexed WebSocket (`wsplex`) guide](./multiplex-websocket/README.md). The legacy per-stream endpoints above continue to work and are not deprecated.

### User Specific Data

`GET /v1/user/{user_id}/orders/all/stream?[since=YYYY-MM-DDTHH:mm:ssZZZ]` provides updates on all orders placed by a specific user.
This endpoint allows you to track the status of orders, including when they are placed, filled, or cancelled.

`GET /v1/user/{user_id}/ledger/stream?[since=YYYY-MM-DDTHH:mm:ssZZZ]` provides updates on the user's ledger, which includes positions
and balances available for trading etc.

`GET /v1/user/{user_id}/transactions/stream?[since=YYYY-MM-DDTHH:mm:ssZZZ]` provides updates on the user's transactions, generated
on the DORA platform. This includes deposits, withdrawals, coupon payments, and other financial activities.

## Using the API

### User configuration

DORA provides limited support for updating user account data. The endpoint:

`PUT /v1/user/config/self` is a shortcut for updating your user avatar url, or timezone. Any other user data changes must be done
via the DORA web application or through the user interface provided by the platform.

To retrieve your user configuration data, you can use the endpoint:

`GET /v1/user/self`

### Deposits And Withdrawals

As a SaaS platform, DORA does not hold deposits of assets that are tradable on the platform. DORA performs the matching and
maintains a ledger detailing the transactions and transfer of assets between the parties involved.

As such, DORA can only record deposits that have been received by integrators from their users, and perform verification
and authorization for withdrawals from DORA's platform when they are requested. The final authority for withdrawals lie
with the integrators themselves as is any payments taken from, or made to the user.

To accomplish this, DORA have provided deposit and withdrawal endpoints to facilitate the deposit and withdrawal workflow
to and from DORA. For more details of the deposit and withdrawal workflows, please see the [Integrator Deposits and Withdrawals](./integrator-deposits-and-withdrawals.md)
workflow document.

### Assets

An asset is a tradable item on the DORA platform. It can be a currency, a bond, or other financial instrument. Each order book
is associated with two assets: a base asset and a quote asset. The base asset is the asset being traded, while the quote asset
is the currency or equivalent used to price the base asset.

A list of all available assets can be retrieved using the endpoint:

`GET /v1/assets`

If the asset is a bond, it will have additional bond specific information, such as the coupon rate, maturity date,
and other relevant details.

This endpoint also provides a filter allowing you to query for specific asset types, such as currencies or bonds, and
specific properties, such as assets created before or after a certain date.

To retrieve detailed information about a specific asset, you can use the endpoint:

`GET /v1/assets/{asset_id}`

The asset ID is a UUID v7 unique identifier that is automatically generated by the system when the asset is created.

#### Coupons

For assets that are bonds, you can retrieve information about the coupons associated with the bond using the endpoint:

`GET /v1/assets/{asset_id}/coupons`

### Order books

The DORA algorithm operates as a hybrid pool + order book structure. Each order book is a market for trading a specific
pair of assets, such as a bond and a currency. The order book is matched with an underlying liquidity pool, that provides
pricing and liquidity for the order book. The pricing for the liquidity is driven by DORA's internal pricing algorithm.

The pool is the underlying mechanism that guarantees 24/7 liquidity, i.e. it always guarantees that the bonds and a best
price for those bonds is available, even if there are no other market makers making a book. The order book ensures there
are orders above and below the pool price.

All orders are executed against the pool. Market orders are automatically executed against the pool to ensure the best
price for the bonds. Limit orders are added to the order book and matched against the pool when the pool price hits the
best bid or offer.

To retrieve a list of all order books available on the DORA platform, you can use the endpoint:

`GET /v1/orderbooks`

To filter the order books, you can use query parameters such as `base_asset_id` and `quote_asset_id` to filter by
specific asset pairs, or `status` to filter by the status of the order book (e.g., open, closed, suspended).

The best way to get a list of order books that can be traded on is to call `GET /v1/orderbooks?status=OPEN` which
will return all active order books.

To retrieve detailed information about a specific order book, you can use the endpoint:

`GET /v1/orderbooks/{orderbook_id}`

The order book ID is a UUID v7 unique identifier that is automatically generated by the system when the order book
is created.

The API also provides 3 levels of market depth for order books:

- **Level 1 (L1)**: Best bid and ask prices, along with their respective volumes.
- **Level 2 (L2)**: Full order book with all bids and asks, including their prices and volumes.
- **Level 3 (L3)**: Full order book with individual orders, including their prices, volumes, and order IDs.

These can be accessed via the

- `GET /v1/orderbook/{orderbook_id}/L1`
- `GET /v1/orderbook/{orderbook_id}/L2`
- `GET /v1/orderbook/{orderbook_id}/L3`

endpoints. Additionally, you can subscribe to real-time updates for these levels via the streaming endpoints
as described in the "Streaming APIs" section.

A summary of the order book information can be retrieved using the endpoint:

`GET /v1/orderbooks/{orderbook_id}/summary` which provides a high-level overview of the order book,
including the best bid and ask prices, mid price and percentage spread.

### Orders

#### Submitting orders

To place an order on the DORA platform, you can use the endpoint:

`POST /v1/orders`

This endpoint allows you to submit a new order to the specified order book. The create order request looks like this:

```json
{
  "quantity": "100", // number of units to buy/sell expressed as a string
  "inverse_leverage": 1.0, // the inverse leverage for the order, this is a decimal value between 0 and 1.0
  "price": "100.0", // required for limit orders, decimal value expressed as a string
  "kind": "limit", // the kind of order, can be "market" or "limit"
  "side": "buy", // the side of the order, can be "buy" or "sell"
  "from_global_position": true, // whether to use the global position for the order or an isolated position
  "order_book_id": "some-orderbook-id", // this must be a uuid v7 id of the order book you want to place the order on
  "order_modifiers": ["MAX_BUY"], // optional order modifiers, can be used to modify the behavior of the order. Currently MAX_BUY is the only supported modifier.
  "good_till_date": "2024-12-31T23:59:59Z", // optional good till date for the order, expressed in ISO 8601 format
  "client_order_id": "my-custom-id", // optional custom order id from your own system
  "stop_loss_price": "99.0", // optional trigger price for a stop-loss conditional order
  "take_profit_price": "101.0" // optional trigger price for a take-profit conditional order
}
```

For market orders, the `price` field is not required and should be omitted. Setting the `MAX_BUY` modifier allows the order to be
executed at the best available price, up to the specified quantity, without exceeding the user's available balance.

##### Conditional Orders

Conditional orders are orders that will be triggered when the trigger price is reached. Once triggered, the order will be filled
as a market order. These orders can be created to close a position when a desired price is reached after the initial position
has been created, either to profit from a higher price, or limit losses if the price falls below a certain level.

To place a conditional order on DORA, set the `stop_loss_price`, or `take_profit_price`, or both when placing the order that
opens your position. For example, User A wants to buy $1000 of BOND1. The current market price of BOND1 is $0.90. User A
creates an order to BUY $1000 of BOND1, with a `take_profit_price` of $0.92, and a `stop_loss_price` of $0.88.

DORA receives the order and fills the parent order at the market price of $0.90. User A now has a position of $1000 worth
of BOND1 with an average fill price of $0.90. DORA creates 2 child orders linked to the parent order that has been filled.
As the market price of BOND1 moves, DORA continues to check whether if either of these child orders are triggered.

If the market price moves up to $0.92, DORA will automatically trigger the `take_profit` order, and closes the position,
allowing the user to realize their profit. The `stop_loss` order that was created is automatically cancelled as the
`take_profit` has already been triggered. This is commonly known as an OCO (One-Cancels-Other) order.

If the market price instead moved down to $0.88, DIRA will automatically trigger the `stop_loss` order, and closes the position.
This allows the user to limit the loss they make on the position they created. The `take_profit` order that was created
is automaticaaly cancelled as the `stop_loss` has already been triggered.

It is possible for users to create conditional orders with just a `stop_loss_price` in order to limit the losses if the
market moves against them, while leaving it up to them when they want to take profit by closing the position themselves.

> NOTE:
> While it's also possible to create a conditional order with just a `take_profit_price` and no stop loss, it is unlikely
> for any user to want to do this as it creates a position that would limit profits, but allow unlimited losses. DORA does
> not prevent users from doing this, so care should be taken to ensure the correct properties are set when placing
> conditional orders.

###### Adding take profit / stop loss to an open position

Conditional orders can also be attached to a position that is **already open**, using the endpoint:

`POST /v1/orders/conditional`

```json
{
  "price": "0.90", // required: the current market price of the bond; DORA validates the trigger levels against it
  "order_book_id": "some-orderbook-uuid", // required: the order book the position was opened on
  "position_id": "some-position-uuid", // required: the account holding the position (global or isolated)
  "asset_id": "some-bond-asset-uuid", // required: the bond asset of the position
  "stop_loss_price": "0.88", // optional: the stop loss trigger level
  "take_profit_price": "0.92" // optional: the take profit trigger level
}
```

At least one of `stop_loss_price` or `take_profit_price` must be set. The `price` field is the **current market
price** of the bond — DORA uses it as the reference point the trigger levels are validated against, so it should
be the latest price from the price stream or
[price snapshot](#market-data). The levels must sit on the correct side of it for the position's direction:

| Position | `stop_loss_price` | `take_profit_price` |
| -------- | ----------------- | ------------------- |
| Long     | below `price`     | above `price`       |
| Short    | above `price`     | below `price`       |

For example, a take profit of $0.92 on a short position must be **less than** `price` — sending both as the same
level is refused with "take profit price must be less than price for short orders".

Creating a new conditional order **replaces** any existing pending one of the same type on that position: a new
`stop_loss_price` cancels the previous stop loss, and a new `take_profit_price` cancels the previous take profit.
To cancel without replacing, use `DELETE /v1/orders/{order_id}` as usual. The response's `data` field contains the
created order IDs (the response envelope is omitted below):

```json
{
  "stop_loss_order_id": "some-order-uuid",
  "take_profit_order_id": "some-order-uuid"
}
```

When a trigger level was not set in the request, its corresponding order ID is the zero UUID string
`"00000000-0000-0000-0000-000000000000"`, not JSON `null`.

##### Error responses for invalid orders

In addition to the usual badly formed request errors, some of the common reasons why an order can be rejected:

- Order validation
  - Orderbook ID is missing or invalid.
  - Order quantity is missing or 0 value
  - Inverse Leverage is out of range (0.0 - 1.0)
  - Order kind is invalid (market or limit)
  - Order side is invalid (buy or sell)
  - Order price is negative
  - Good till date is in the past
  - Attempting to create a levered order from the global positions account
- Order is placed on an inactive order book.
- Order is placed on an unknown order book, i.e. incorrect order book ID.
- Leverage order is placed on an asset that is not supported for leverage trading.
- Leverage order is placed using `from_global_position` = `true` (leverage is only allowed in an isolated position account)
- Quantity on the order has more decimal places than the asset precision.
- Order price for limit orders has more decimal places than the asset precision.
- The requested leverage exceeds the leverage limit for the isolated position account
  (`effective leverage ... exceeds position leverage limit ...`). The limit is only raised by an accepted
  order that borrows, and it falls back to 1x when nothing is borrowed and no resting leveraged order is pending on that leg.
  Cancel your resting orders and sell any long first, then open the new position. See
  [below](#when-the-leverage-limit-drops-to-1x-with-a-position-still-open)
- The requested leverage exceeds the maximum allowed leverage for the asset. See [below](#maximum-leverage)
- The user does not have enough balance to place the order.
- The Global Account's available USD is below the minimum cash reserve, or the order would push it below the
  requirement its own fees and borrowing create. See [The Global Account cash reserve](#the-global-account-cash-reserve)

#### Cancelling orders

You can cancel an open limit order using the endpoint:

`DELETE /v1/orders/{order_id}`

The order ID is a UUID v7 unique identifier that is automatically generated by the system when the order is created.
Market orders will be automatically executed against the liquidity pool and cannot be cancelled once submitted.

If the order has already been filled, or has already been cancelled, the request will return an error, otherwise it
will return an updated order object showing the final state of the order when it was cancelled.

You can also cancel all your open orders at once with the endpoint:

`DELETE /v1/orders`

This will use the `user_id` from the authentication token to identify the user and cancel all their open orders.

#### Updating orders

It is not currently possible to update an existing order on the DORA platform. If you need to change an order, you must cancel it
and then place a new order with the desired changes. This may change in future iterations
of DORA.

#### Querying orders

To retrieve a list of your orders, you can use the endpoint:

`GET /v1/orders`

This endpoint allows you to filter orders by various parameters, such as `status`, `order_book_id`, `kind`, and `side`.
You can also provide a date range using the `from` and `to` query parameters to filter orders by their creation date.
If only a `from` date is provided, the API will return all orders created after that date. If only a `to` date is provided,
the API will return all orders created before that date. If both dates are provided, the API will return all orders
created within the specified date range.

To retrieve detailed information about a specific order, you can use the endpoint:

`GET /v1/orders/{order_id}`

The order ID is a UUID v7 unique identifier automatically generated by the system when the order is created.

To receive updates on your orders in real-time, you can subscribe to the streaming endpoint:

`GET /v1/user/{user_id}/orders/all/stream?[since=YYYY-MM-DDTHH:mm:ssZZZ]`

This will allow you to receive updates on all your orders, including when they are placed, filled, or cancelled.
It is recommended to use the `since` parameter to specify a starting point for the updates, so you can
catch up on any missed updates since your last connection. Once connected, you will receive real-time updates
on your orders as you place them, and they are processed, filled, or cancelled.

#### Closing positions

Typically, to close an existing position, you would need to place a new order in the opposite direction to offset the
existing position. For example, if you originally bought 100 units of an asset, and have a long open position,
you would need to place a sell order for 100 units to close the position. This can be done using the `POST /v1/orders` endpoint
as described earlier. Your order can be a market order or a limit order, depending on your preference. For example, to close
the position immediately at the best available price, you would place a market sell order for 100 units. Alternatively,
if you want to close the position at a specific price, you would place a limit sell order for 100 units at your desired price.

> **Note: how orders reduce or close a leveraged position.** An opposite-side order in an isolated account first
> closes the existing position: a buy against a short first returns the borrowed bonds, and a sell against a long
> first spends the available bonds. Only any remainder opens a position on the other side, and only that remainder
> is subject to the leverage checks (the requested leverage must still be within the account's leverage limit —
> see [Maximum leverage](#maximum-leverage)). The simplest and safest way to reduce or close a position is to send
> the order with `inverse_leverage: 1` (no leverage).
>
> When a reducing order fills, the proceeds go towards repaying the borrowed amount first; only anything left over
> after the borrow is fully repaid is added to the account's available balance. If the position closes with borrows
> still remaining, that outstanding debt must be repaid before the position is considered closed and the account's
> leverage limit is reset — see
> [Understanding Positions — outstanding USD debt](./understanding-positions.md#outstanding-usd-debt-on-an-isolated-account).

To create a quick market order to close an existing postion, you can use the endpoint `POST /v2/accounts/close`. This
endpoint allows you to specify the id of the isolated account and order book you want to close the position on. DORA will automatically
generate a market order with the correct quantity and side to close the position. The request body looks like this:

```json
{
  "account_id": "some-account-uuid", // the id of the isolated account you want to close
  "order_book_id": "some-orderbook-uuid" // the id of the order book you want to close the position on
}
```

#### Bulk order placement

Bulk order placement is not currently supported in DORA, however we plan to offer this
functionality in future iterations of DORA.

### Ledgers

The DORA platform maintains a ledger for each user, which tracks their accounts, positions, balances, and other relevant information.
To retrieve your ledger, you can use the endpoint:

`GET /v2/ledger/accounts/self`

This returns your full account/position portfolio: your global account plus any isolated accounts, each keyed first by
account ID and then by asset ID, with per-asset `available`, `locked`, `supplied`, and `borrowed` balances.

For the full response shape, a worked example, real-time ledger streaming via
`GET /v1/user/{user_id}/ledger/stream`, and how to calculate your open positions from the snapshot, see
[Understanding Positions](./understanding-positions.md).

To view just a list of your accounts (id, name, and whether each is the global account), you can use the endpoint:

`GET /v2/user/self/accounts`

### Accounts

Asset positions are maintained within accounts, a user on the DORA network will
have one global position account, and may have multiple isolated accounts. In
the current version, the following rules apply:

- When a DORA user account is created by signing up for DORA, a global positions account is created for the user
- Users can trade through the global positions account, and positions for each asset will be created within this account.
- Users cannot use leverage when trading through the global positions account.
- Leverage can only be used within an isolated positions account.
- An isolated positions account can only hold positions in the assets associated with the order book being traded with leverage.
  For example, if a user creates an isolated account by trading BOND1/USD, the isolated account can only hold positions in BOND1 and USD.
- A user can have multiple isolated accounts, each tied to the assets of the order book they created a leveraged order on.
- USD balances can be transferred between any of the user's accounts: global to isolated, isolated to global, and
  between isolated accounts.
- Bond (non-USD) assets can only be transferred between the global account and an isolated account, and the isolated
  account must already hold a position in that asset. Transferring bond assets directly between two isolated accounts
  is not supported.
- Closing a position in an isolated account will automatically repay any borrows.
- Balances transferred to an isolated account will stay in the isolated account until the user chooses to move the money
  to another account.
- The maximum leverage allowed on an isolated account is set by the leverage used on the first order that opens a
  position in it, and is reset when the position is closed. See [Maximum leverage](#maximum-leverage) below.
- Isolated accounts cannot be deleted; they are permanent ledger entries. When you no longer need one, transfer its
  remaining balances to another account instead.

> **Note:** an isolated account can be left with **outstanding USD debt** even after its bond position is gone —
> the USD leg of the account holds `available > 0` and `borrowed > 0` while the bond leg is fully zero. This state
> is mostly reached through API trading, for example when a take-profit order is triggered but not fully filled.
> While any borrowed USD remains, the position is **not** considered closed: the account keeps its original
> leverage limit, so new orders at a higher leverage are refused ("...exceeds position leverage limit... close all
> positions first") even though no position appears open. Clear it by repaying the debt with
> `POST /v1/positions/repay_usd` (the Dora UI shows a **Repay** button for exactly this state). See
> [Understanding Positions — outstanding USD debt](./understanding-positions.md#outstanding-usd-debt-on-an-isolated-account).

For a deeper guide to reading your accounts and balances via the V2 endpoints, including a worked example and real-time
ledger streaming, see [Understanding Positions](./understanding-positions.md). To automate moving funds between your
global account and your isolated accounts, see [Collateral Auto-Rebalance](./collateral-auto-rebalance/README.md).

#### Creating isolated accounts

When placing a new order, if you specify `from_global_position` as `false`, and there is no existing isolated
position for the asset being traded, a new isolated position will be created automatically for you. The required
funds will be transferred from your global position to the new isolated position, and the order will be placed using
the isolated position.

If an isolated position already exists for the asset being traded, and the `from_global_position` is set to `false`,
the order will be placed using the existing isolated position, as long as there are sufficient funds available in the
isolated position. If there are insufficient funds in the isolated position, the order will be rejected. To rectify this,
you need to transfer more funds to the isolated position from your global position or another isolated position using the
`POST /v2/accounts/transfer_balances` endpoint.

When you close a position in an isolated account, any borrowed funds will be automatically repaid, and any remaining
balance will stay in the isolated account until you choose to transfer it to another account. As the USD balance remains
in the isolated account, you can use it to place new orders using leverage without needing to transfer funds from your
global position again, however, your order size will be limited based on the available balance, and the amount of
leverage you are using.

##### Example: first and second trade on the same bond

**First trade — the isolated account is created and funded from your global account:**

1. You have a global account with 5000 USD available for trading, and no isolated account for BOND1/USD.
2. You want to place a leveraged buy order for $100 units of BOND1/USD using 2x leverage.
3. You place a new order using the `POST /v1/orders` endpoint, setting `from_global_position` to `false`.
4. Since there is no existing isolated account for BOND1/USD, a new isolated account is created automatically. The
   required funds (the margin for the order) are transferred from your global account into the new isolated account,
   and the order is funded entirely from the isolated account.
5. The order is placed using the new isolated account.

**Second trade on the same bond — funded from the existing isolated account only:**

1. Later, you want to increase the position with another $100 leveraged buy at 2x. You submit another order with
   `from_global_position` set to `false`.
2. Since the isolated account for BOND1/USD already exists, the order draws its margin from that account only —
   nothing is pulled from your global account this time.
3. As the isolated account only holds sufficient funds for the first order, the order is rejected due to
   insufficient funds.
4. You transfer an additional $100 from your global account to the isolated account using the
   `POST /v2/accounts/transfer_balances` endpoint, then re-submit the order. It is now accepted.

#### The Global Account cash reserve

Every user must keep a minimum amount of USD **available in their Global Account** at all times. The reserve
covers obligations the user has already incurred and might not be able to cover from an isolated account: coupon
payments owed, leverage interest owed, a fraction of outstanding borrowing, and the trading fees on the user's
current volume. It is **sized from activity across all of the user's accounts** but **held on the Global
Account** — trading in an isolated account raises the requirement on the Global Account even though it never
touches its balance.

The requirement is the sum of:

- **Completed PAC** — partially accrued coupon payments owed from finished coupon periods
- **Outstanding LAI** — leverage accrued interest still owed (see [Understanding Positions — detecting the
  state](./understanding-positions.md#outstanding-usd-debt-on-an-isolated-account))
- **Estimated fees** — a small fraction (configured per environment) of the user's traded USD volume since
  00:00:00 UTC, plus the notional of all open orders
- **Borrowed portion** — a small fraction (configured per environment) of the user's total outstanding borrowed
  value in USD, across all accounts

The sum is floored at a configured absolute minimum (currently $1.00) and never goes below zero. A user with no
coupon payments, interest, borrowing, or trading only needs to keep the floor in their Global Account.

> **Note:** while the Global Account's available USD is below the requirement, the user may not submit orders
> from **any** account, open new leveraged positions, transfer assets out of the Global Account, or withdraw —
> even if the order itself would be funded entirely from an isolated account's own balance. Actions that pay USD
> back into the Global Account (deposits, transfers into Global, and sells funded from the Global Account) are
> exempt, so they are always available as the way to restore the reserve.

Every order is also checked against the requirement it would itself create (its own fees and borrowing), so an
order can never spend the USD that its fees or loan will need. Note that open market buy orders on the Global
Account reserve no funds at submission, so their USD still counts as available but is treated as already
committed when the reserve is evaluated.

To check the reserve at any time, use:

`GET /v1/accounts/self/cash_reserve`

```bash
curl -L -H "Authorization: ApiKey $DORA_API_KEY" \
     "$DORA_BASE_URL/v1/accounts/self/cash_reserve"
```

The response returns `available_usd`, `committed_usd` (USD already spoken for by open market buys),
`required_usd`, `satisfied`, a `breakdown` of the four components plus the floor, and the single-axis caps
`max_volume_usd` / `max_borrow_usd` — how much more traded volume or borrowing the user can add before the
reserve stops being covered.

#### Maximum leverage

The maximum leverage available per asset is determined by DORA and can be obtained from the asset data using the endpoint:
`GET /v1/assets/{asset_id}`. This information is provided in the `max_leverage` field of the asset data. This is the maximum
leverage that can be used when trading the asset on the DORA platform.

You can set the leverage on the order when placing a new order using the `inverse_leverage` field in the order request body.
The `inverse_leverage` is a decimal value between 0 and 1.0, where 1.0 represents no leverage (i.e., trading with your own funds),
and lower values represent higher leverage. For example, an `inverse_leverage` of 0.5 represents 2x leverage, while an `inverse_leverage` of 0.25 represents 4x leverage.

> Note: Inverse leverage is calculated as $1/Selected Leverage$ where Selected Leverage is the leverage value set on the order, e.g.
>
> - 2x leverage = $1/2 = 0.5$
> - 3x leverage = $1/3 = 0.3333$
> - 4x leverage = $1/4 = 0.25$

Once you have borrowed in an isolated account, you cannot raise the leverage above the leverage limit that the first
borrowing order set. The limit stays at that level for as long as anything is borrowed or a resting leveraged order is
waiting to borrow on that leg. It is however possible to place additional leveraged orders
using a lower leverage level, as long as there are enough funds in the isolated account to cover the order size.
The lower leverage level set on the order will be used to calculate the required USD amount to cover the order size and affect
how much you need to borrow from the leverage module.

> Note: the limit can also fall back to 1x while you still hold a position, when nothing is borrowed and no resting
> leveraged order is pending on that leg. See
> [When the leverage limit drops to 1x with a position still open](#when-the-leverage-limit-drops-to-1x-with-a-position-still-open).

To change the leverage limit, repay everything borrowed on that leg and cancel the resting leveraged orders that would
borrow. The limit then resets to 1x, and the next order that borrows sets a new limit. Closing the position does this.

A leg's limit only resets once every debt on it has been repaid. An account left with
borrowed USD after its bond position is gone keeps its original leverage limit — see the note on
[outstanding USD debt](#accounts) under Accounts above.

> Note: The leverage constraint set by the first borrowing order is independent of the maximum leverage available for the asset.
> In DORA, this constraint is termed as the `leverage limit`. The leverage limit cannot be more than the maximum leverage available for the asset,
> and the leverage limit cannot be raised while that leg has borrowed or pending-borrow balances. It is reset to 1x once both are zero,
> which can happen while you still hold a position. See
> [When the leverage limit drops to 1x with a position still open](#when-the-leverage-limit-drops-to-1x-with-a-position-still-open).

##### Example: Setting leverage on an order

1. You have a global position with 5000 USD available for trading, and you have no isolated positions.
2. You want to place a leveraged buy order for $200 units of BOND2/USD using 4x leverage.
3. You check the maximum leverage for BOND2 using the `GET /v1/assets/{asset_id}` endpoint, and find that the maximum leverage is 5x.
4. You place a new order using the `POST /v1/orders` endpoint, setting `from_global_position` to `false`, and `inverse_leverage` to `0.25` (which represents 4x leverage).
5. A new isolated account is created automatically for BOND2/USD, and the required USD funds are transferred from your global position account to the new isolated account
   creating a new position for USD in the isolated account.
6. The order is placed using the new isolated position with 4x leverage.
7. The order is filled, the USD balance in the isolated account is reduced and a new position for BOND2 is created in the isolated account.
8. You decide to change your leverage to 3x for the same asset.
9. You close the existing position in the isolated account, which repays any borrowed funds and leaves any remaining balance in the isolated account.
10. You place a new order using the `POST /v1/orders` endpoint, setting `from_global_position` to `false`, and `inverse_leverage` to `0.3333` (which represents 3x leverage).
11. The order is placed using the existing isolated position with 3x leverage.
12. As long as the available funds remaining in your isolated position account for BOND2/USD is sufficient to cover your leveraged order, ou now have a position in
    BOND2/USD with 3x leverage in your isolated account.

##### When the leverage limit drops to 1x with a position still open

An isolated account tracks a leverage limit separately for each of its two legs: the bond leg, which leveraged sells
(shorts) are checked against, and the USD leg, which leveraged buys (longs funded by borrowed USD) are checked
against. A leg's limit rises when an accepted order borrows on that leg at a higher leverage. It falls back to 1x
whenever that leg has nothing borrowed and no resting leveraged order that would borrow (its *impending borrow*).
For the bond leg that means borrowed bonds and resting leveraged sells. For the USD leg it means borrowed USD and
resting leveraged buys. This is expected behaviour, and it can catch market makers who keep resting leveraged orders
on both sides of the book.

The rest of this section uses the bond leg, which is what a short exercises. The USD leg follows the same rules for
leveraged longs.

A leveraged sell is checked against the limit only for the part that has to be borrowed. A sell that is covered by
bonds you already hold needs no borrow, so it is never checked against the limit and never raises it. The limit is
also not checked when the position is a fresh short: the account has nothing borrowed, no bonds locked by resting
sells and no impending borrow. Resting sells that lock a long you hold therefore turn this exception off.

###### Example: a bot that sends every order at 5x

1. The bot is short 897 bonds at 5x (limit 5x) and has one resting 5x sell for 449 bonds, priced far from the market.
   That sell is an impending borrow, so the limit stays at 5x.
2. Resting 5x buys fill and repay the whole short. They buy 1,346 bonds in total, so the account now holds a long of
   about 449 bonds. The resting sell is still on the book, so the limit is still 5x.
3. The bot cancels that sell. Nothing is borrowed and no impending borrow remains, so the limit drops to 1x. The
   bot still holds the long of 449 bonds.
4. The bot keeps placing 5x sells. Each sell the long covers is accepted and is never checked against the limit, so
   the limit stays at 1x. Each resting sell locks part of the long.
5. A 5x sell larger than the long must borrow the difference. The long is locked by resting sells, so the fresh-short
   exception does not apply and the order is checked against 1x. It is refused with:

   `effective leverage 4.29x exceeds position leverage limit 1.00x. To increase the limit, close all positions first`

   The message suggests closing all positions, but cancelling the resting sells and selling the long is enough.

   The same cause can produce `short order would result in effective leverage 28.57x ... which exceeds requested leverage 5x`
   and, on buys, `insufficient quote available balance in the position to cover the order`.
6. Every later 5x sell that borrows is refused the same way, so the limit can never rise, until the account is
   flat again.

###### How to resolve it

You do not need to close the whole position through the API. Get back to a flat bond leg, then open the short:

1. Cancel your resting sells on the order book (`DELETE /v1/orders/{order_id}`, or `DELETE /v1/orders` to cancel all your open orders).
   This releases the locked bonds and removes the impending borrow.
2. Sell the long you hold, or close the position with `POST /v2/accounts/close`.
3. Send the next leveraged sell. It is now a fresh short, so it is accepted at your requested leverage and the limit
   rises to match.

###### How to avoid it

- Cancel resting leveraged sells before you send a buy that repays or flips a short. If you cancel them afterwards,
  you are left with a long and a 1x limit.
- Avoid a single order that crosses zero. Close first, then open the new position.
- When you receive `exceeds position leverage limit`, do not retry the same order. Cancel your resting orders and
  check your position with `GET /v2/ledger/accounts/self`. The leverage limit itself is not returned by the API.
- To reduce or close a position, send the order with `inverse_leverage: 1`.

### Leverage operations

The DORA platform allows users to supply assets to a leverage pool, borrow assets from the pool, and perform other associated operations.
The leverage pool is a shared pool of assets that provides liquidity for leveraged trading, and is separate from the liquidity pool used for
the order book.

To supply assets to the leverage pool, you can use the endpoint:

`POST /v1/leverage/supply`

This will transfer the specified amount of assets from your chosen position to the leverage pool, the balance will be reflected in your position,
and your available balance will be updated accordingly. The request body should look like this:

```json
{
  "position_id": "some-user-uuid", // the user ID of the user supplying the asset
  "asset_id": "some-asset-uuid", // the asset you want to supply
  "amount": "1000.0" // the amount of the asset to supply, expressed as a string
}
```

To withdraw assets from the leverage pool, you can use the endpoint:

`POST /v1/leverage/withdraw`

#### Virtual borrowing

Opening a short position means borrowing bonds from the leverage pool so they can be sold. Normally those bonds
come from other users who have supplied them to the pool. When a bond is newly listed or few users have supplied
it, real supply can be too small to meet borrowing demand — a short in that case would simply be refused for
lack of borrowable bonds.

For assets flagged with **virtual borrowing** (`can_virtual_borrow: true` in the asset data from
`GET /v1/assets/{asset_id}`), DORA can instead make up the shortfall itself and lend the full amount. This is a
deliberate early-stage mechanism so that shorting is not blocked while a bond's lending supply is still growing;
it is not available for every asset.

For you as a borrower, a virtually borrowed position works the same as any other:

- your obligations are unchanged — repay the same number of bonds, plus leverage interest and any coupon
  amounts owed, exactly as with bonds borrowed from real lenders;
- your position, orders, triggers, and account balances behave identically;

with two restrictions on the borrowed bonds themselves: they cannot be withdrawn from the platform, and they
cannot be used as collateral for further borrowing.

Over time, as real lending supply grows, DORA replaces virtually borrowed bonds with real supplied ones. This is
seamless — the number of bonds you owe stays the same, and only the interest rate may change, since it follows
the real supply and demand for the bond.

To see how many of a bond's supplied assets are actually available to borrow (real supply), use:

`GET /v1/ledger/module/{asset_id}`

Use the module snapshot together with the asset's `can_virtual_borrow` flag when investigating an
"insufficient available balance" refusal. Low real supply alone does not imply that borrowing failed: assets
with virtual borrowing enabled can cover that shortfall. Compare the requested borrow amount with available
supply, and check your isolated account's collateral and available balances before attributing the refusal to the pool.

#### Borrowing and repaying

Borrowing is not a separate API call. When you place a leveraged order, DORA borrows what the order needs — bonds
for a short, USD for a leveraged buy — from the leverage pool automatically, and the borrowed amount appears in
the `borrowed` balance of the isolated account. The collateral for the borrow is the isolated account the order
trades from; the global account cannot be borrowed against (see [Accounts](#accounts)).

Repayment is also automatic: orders that reduce or close a position repay the borrowed amount first (see
[Closing positions](#closing-positions)), and `POST /v2/accounts/close` repays any remaining borrows when it
closes a position. If an account is left with borrowed USD and no bond balances, clear it with
`POST /v1/positions/repay_usd` — see
[Understanding Positions — outstanding USD debt](./understanding-positions.md#outstanding-usd-debt-on-an-isolated-account).

#### Leverage accrued interest (LAI)

Borrowed balances accrue interest continuously, reported in USD as **leverage accrued interest (LAI)**. Interest
you have earned (for example on assets you have supplied to the pool) accrues the same way, as a positive amount.
LAI is **not** part of the `borrowed` balance — it is tracked separately, so check it on its own to know what you
owe or have earned in full.

- `GET /v1/leverage/accrued_interest/self` — your current accrued interest per position
- `GET /v1/user/{user_id}/leverage/accrued_interest/stream` — real-time updates of the same values
- `POST /v1/leverage/accrued_interest/pay` — pay the interest owed on one position (body: `position_id`,
  `asset_id`); the interest is paid from your global account
- `POST /v1/leverage/accrued_interest/claim` — claim interest you have earned into your USD balance (body:
  `position_id`, `asset_id`)
- `POST /v1/leverage/accrued_interest/settle` — settle accrued interest in bulk, optionally scoped to one
  `position_id` and/or `asset_id`; settles everything you owe and have earned across your positions

> **Note:** a transfer out of an isolated account can be refused with "position health is negative {value} after
> transfer" when the account has unpaid accrued interest. Pay the interest on the account with
> `POST /v1/leverage/accrued_interest/pay`, then retry the transfer.

### Reporting

DORA provides several endpoints for retrieving information for reporting and analysis purposes. In addition to the
orders API which allows you to retrieve historical information about your orders, you can also retrieve
information about the trades you have executed, and transactions that have occurred on the platform.

#### Trades

To get a list of trades that you have executed on the DORA platform, you can use the endpoint:

`GET /v1/trades`

> TODO: Describe the usage of this endpoint once the implementation has been completed.

#### Transactions

The DORA platform records all transactions, including orders, trades, and leverage operations.
To retrieve a list of transactions, you can use the endpoint:

`GET /v1/transactions`

This endpoint allows you to filter transactions by various parameters, such as `pools`, `user_ids`, `tx_kind`, and date ranges.

To retrieve information about a specific transaction, you can use the endpoint:

`GET /v1/transactions/{transaction_id}`

### Historical Data

DORA provides limited support for retrieving historical trade, order book, and candlestick data from the platform. In addition to the streaming endpoints
described earlier that allows you to fetch historical data before receiving real-time updates, you can also use the following endpoints:

- `GET /v1/trade?[pools=poolid1,poolid2,...]&[user_ids=user_id1,user_id2,...]&[tx_kind=kind1,kind2,...]&[from=YYYY-MM-DDTHH:mm:ssZZZ]&[to=YYYY-MM-DDTHH:mm:ssZZZ]`
- `GET /v1/charts/candle/{orderbook_id}/L3?[start=YYYY-MM-DDTHH:mm:ssZZZ]&[end=YYYY-MM-DDTHH:mm:ssZZZ]&[resolution=XX]`
