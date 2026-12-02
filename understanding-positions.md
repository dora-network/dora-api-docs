# Obtaining Open Positions

DORA tracks every trader's balances in **accounts** — one **global** account (the main cash balance) plus zero or more **isolated** accounts (created automatically when a leveraged position is opened). An isolated account holds positions in exactly one bond asset and the pair's quote asset; the asset pair corresponds to the order book the leveraged order was placed on (e.g. an order on `GOOGL_5.25_2055-USD` lands in an isolated account with positions in both `GOOGL_5.25_2055` and `USD`). The **global** account cannot use leverage but can hold positions in any bond or currency asset.

> **Note:** the legacy endpoint `GET /v1/ledger/positions/self` is deprecated. Use the V2 endpoints described below. The non-multiplexed ledger stream at `/v1/user/{user_id}/ledger/stream` is the V1 streaming equivalent of the V2 REST snapshot; it is **not** deprecated.

## One-shot snapshot — `GET /v2/ledger/accounts/self`

Returns the full account/position portfolio for the authenticated user. No parameters required.

```bash
curl -L -H "Authorization: ApiKey $DORA_API_KEY" \
     "$DORA_BASE_URL/v2/ledger/accounts/self"
```

Response shape (envelope elided, `data.portfolio` shown):

```json
{
  "user_id": "<user-uuid>",
  "accounts": {
    "<account-uuid>": {
      "<asset-uuid>": {
        "id": "<account-uuid>",
        "asset_id": "<asset-uuid>",
        "seq": 1,
        "is_global": true,
        "available": "5000.0",
        "locked": "0.0",
        "supplied": "2000.0",
        "borrowed": "0.0",
        "impending_borrows": "0.0",
        "avg_entry_price": "0.0",
        "borrow_limit": "0.0",
        "liquidation_threshold": "0.0",
        "created_at": "2026-01-01T00:00:00Z",
        "pending_withdrawal": "0.0",
        "account_name": "global"
      }
    }
  },
  "net_stablecoin_equivalence": {
    "gained": { "USD": "0.0" },
    "lost": { "USD": "0.0" }
  }
}
```

- `accounts` is keyed first by `account_id`, then by `asset_id`. The OpenAPI schema declares both levels as unconstrained `additionalProperties`, so the spec itself does not dictate the key order — this matches the live response shape.

- `is_global: true` marks the single global account. `account_name` is `"global"` for the global account and a generated label for isolated accounts.
- `is_global: false` indicates an isolated account scoped to one bond/quote-asset pair.
- `available` is what you can trade with right now; `locked` is reserved by open orders; `supplied` is the balance lent to the leverage module; `borrowed` is the outstanding debt on the account. On a leveraged order inside an **isolated** account:
  - **Leveraged buy:** the quote asset (e.g. USD) borrowed to fund the purchase is reflected in `borrowed` on the quote-asset position; the bond asset purchased is reflected in full in `available` on the bond-asset position.
  - **Leveraged sell (short):** the bond asset borrowed to cover the short is reflected in `borrowed` on the bond-asset position; the quote asset received from the sale is added to `available` on the quote-asset position.
- For an at-a-glance list of accounts (id, name, global flag) without the per-asset position breakdown, use `GET /v2/user/self/accounts`.

## Real-time updates — `GET /v1/user/{user_id}/ledger/stream`

Opens a WebSocket that first replays the user's positions as a snapshot, then pushes one message per position change. Auth is via the `x-api-key` query parameter.

```bash
WS_URL="${DORA_BASE_URL/https:/wss:}"
wscat -c "$WS_URL/v1/user/<USER_UUID>/ledger/stream?x-api-key=$DORA_API_KEY" \
      -H "User-Agent: DoraAPIClient/1.0"
```

Each message is a JSON array of entries shaped like:

```json
[
  {
    "Val": {
      "id": "<position-uuid>",
      "asset_id": "<asset-uuid>",
      "seq": 1,
      "is_global": true,
      "available": "5000.0",
      "locked": "0.0",
      "supplied": "2000.0",
      "borrowed": "0.0",
      "impending_borrows": "0.0",
      "avg_entry_price": "0.0",
      "borrow_limit": "0.0",
      "liquidation_threshold": "0.0",
      "created_at": "2026-01-01T00:00:00Z",
      "position_name": "global",
      "pending_withdrawal": "0.0"
    },
    "Time": "2026-01-01T00:00:00Z"
  }
]
```

- The stream summary in the OpenAPI spec references fetching updates "since a specific time", but the `parameters` array only documents `user_id` and does not list a `since` query parameter. The spec is ambiguous on this point — treat the behaviour as **not confirmed by the spec** and verify empirically (e.g. by calling the endpoint with `?since=<ISO timestamp>`) before relying on it in production.
- The stream stays open for the life of the connection. On reconnect, re-apply your last-seen `Time` to a fresh `GET /v2/ledger/accounts/self` snapshot and discard any stream entries with `Time` older than that cutoff to de-duplicate.

## Related V2 endpoints

For working with accounts once you have the snapshot:

| Action                                      | Endpoint                              |
| ------------------------------------------- | ------------------------------------- |
| List accounts (id, name, global flag)       | `GET /v2/user/self/accounts`          |
| Get full account/position portfolio         | `GET /v2/ledger/accounts/self`        |
| Transfer balance between accounts           | `POST /v2/accounts/transfer_balances` |
| Close a position (generates a market order) | `POST /v2/accounts/close`             |

Replace any reference to the V1 endpoints `/v1/user/self/position_accounts`, `/v1/positions/transfer_balances`, or `/v1/positions/close` with the V2 equivalents above.

## Outstanding USD debt on an isolated account

An isolated account can be left with borrowed USD after its bond position is gone: the USD leg of the account
holds `available > 0` and `borrowed > 0` while the bond leg is fully zero. This state is reached mostly through
API trading — for example, when a conditional take-profit order is triggered but only partially filled. The Dora
UI marks the state with a **Repay** button and shows the borrowed amount in red. Reducing and closing orders
always repay the borrowed amount first (see
[Getting started — closing positions](./getting-started.md#closing-positions)); this state is what remains when
the proceeds were not enough to clear the borrow.

While any borrowed USD remains, the account's position is **not** considered closed, so:

- the account keeps the leverage limit set when the position was created — new orders at a higher leverage are
  refused with "requested leverage Nx exceeds position leverage limit ... To increase the limit, close all
  positions first", even though no position appears open;
- the account cannot be used normally until the debt is cleared.

### Detecting the state

In the `GET /v2/ledger/accounts/self` snapshot, find the isolated account: the bond-asset entry has
`available = 0`, `locked = 0`, and `borrowed = 0`, while the quote-asset (USD) entry has `available > 0` and
`borrowed > 0`. Note that `borrowed` is principal only — accrued leverage interest is reported separately by
`GET /v1/leverage/accrued_interest/self`.

### Repaying

`POST /v1/positions/repay_usd` repays up to the isolated account's available USD. To clear the principal in full,
first ensure that its available USD covers the borrowed principal; if it does not, transfer the shortfall in
using `POST /v2/accounts/transfer_balances`. After repayment, refresh the account snapshot to confirm that
USD `borrowed` is zero. The request body is:

```json
{
  "position_id": "<isolated-account-uuid>"
}
```

The `position_id` field is the v1 wire name for the isolated account's ID. The endpoint repays
`min(available, borrowed)` USD and then settles accrued leverage interest on both the USD and bond legs; the
interest is paid from the global account on a best-effort basis, so an underfunded global account does not fail
the repayment. The response returns `position_id`, `asset_id`, `repaid`, and `transaction_id`.

The request is rejected (409) when the account is not an isolated account, when the bond leg still has any
available, locked, or borrowed balance, or when either USD `available` or USD `borrowed` is zero.

## Leverage limit, resting orders and open positions

An isolated account tracks a leverage limit separately for each leg of a bond position. Leveraged sells (shorts) are
checked against the bond leg's limit. Leveraged buys (longs funded by borrowed USD) are checked against the USD leg's
limit. A leg's limit rises when an accepted order borrows on that leg at a higher leverage. It falls back to 1x
whenever that leg has nothing borrowed and no resting leveraged order waiting to borrow (the leg's
`impending_borrows`). Because the position and the limit are tracked separately, an account can hold a position while
a limit is 1x. This is expected, and it matters to anyone who keeps resting leveraged orders on both sides of the book.

The table and example below describe the bond leg. The USD leg follows the same rules, with borrowed USD and resting
leveraged buys in place of borrowed bonds and resting leveraged sells.

| Bond leg state | Effect on the limit |
| --- | --- |
| Nothing borrowed and `impending_borrows` is 0 | The limit is 1x |
| A leveraged sell is accepted that borrows | The limit rises to that order's leverage |
| A sell is covered by bonds you hold | No borrow, so the limit is unchanged |
| Nothing borrowed, no bonds locked, `impending_borrows` is 0 | A fresh short is accepted at any leverage up to the asset maximum |
| A long is locked by resting sells and the limit is 1x | A sell that must borrow is checked against 1x and refused |

A long that is locked by resting sells is the usual way an account ends up stuck. The bonds you hold are reserved
by your open sell orders, so the `locked` balance is above zero. A new leveraged short is no longer treated as a fresh
short, and it is checked against the 1x limit. Every such order is then refused, so the limit cannot rise again until the
account is flat.

To check the state, call `GET /v2/ledger/accounts/self` and read the isolated account's bond entry:

- `available` and `locked` show how much of the long is held or reserved by resting sells.
- `borrowed` is the short (on the USD entry, the borrowed USD).
- `impending_borrows` is what resting leveraged orders on that leg are waiting to borrow (where your account feed reports it, such as the multiplexed WebSocket account stream).

The leverage limit itself is not returned by the API. If `borrowed` and `impending_borrows` are both 0 on a leg, treat that leg's limit as 1x.

To recover, cancel your resting sells, sell the long (or call `POST /v2/accounts/close`), and then send the leveraged sell.
The full scenario, with the error messages you will see, is in
[Getting started](./getting-started.md#when-the-leverage-limit-drops-to-1x-with-a-position-still-open).

## Calculating open positions

An **open position** on a bond asset is a non-zero `available` balance (a long position, in either the global account or an isolated account) or a non-zero `borrowed` balance (a short position, in an isolated account only — the global account cannot be borrowed against). Iterate through the accounts returned by the snapshot, look at each per-asset entry, and aggregate the bond-asset `available` (across global + all isolated accounts) and bond-asset `borrowed` (across isolated accounts only) by asset. Quote-asset entries (e.g. USD, USDC) are funding balances, not positions.

The simple rule:

- The bond-asset `available` in an isolated account is the long position held in that account. If the user also has a non-zero `available` for the same asset in their global account, that is an **additional** long position on top of the isolated long.
- The bond-asset `borrowed` in an isolated account is the short position held in that account. (The global account never holds a borrowed bond position — borrowing is only possible inside an isolated account.)
- For the quote asset, `borrowed` inside an isolated account reflects currency borrowed to fund a leveraged buy; `available` after a leveraged sell is the proceeds held inside the isolated account. Neither is a "position" in the directional sense.

### Algorithm

1. `GET /v2/ledger/accounts/self`.
2. Walk `data.portfolio.accounts` — outer key `account_id`, inner key `asset_id`, value `AccountV2`.
3. For each (account, asset) entry, if `available == 0` and `borrowed == 0`, skip — no position there.
4. Otherwise, classify by the `is_global` flag on the parent account:
   - `is_global: true` → this is the main balance. Treat the entry as one source of truth for that asset's long (the global account cannot be borrowed against for a directional position).
   - `is_global: false` → isolated account scoped to one bond/quote pair. Aggregate `available` and `borrowed` for the bond leg of the pair to that account's contribution to the user's position.
5. Sum across all accounts by asset_id.
6. For each asset where the user has any non-zero `available` or `borrowed`, the open position is: `long = sum(available)`, `short = sum(borrowed, isolated only)`, `net = long - short`.

### Worked example

Consider a user with the following account state. The example numbers are synthetic (not from a live account) and chosen so the math is easy to verify by hand.

```json
{
  "data": {
    "portfolio": {
      "accounts": {
        "<global-acct>": {
          "<USD-asset>": {
            "is_global": true,
            "available": "5000",
            "borrowed": "0"
          },
          "<GOOGL-asset>": {
            "is_global": true,
            "available": "100",
            "borrowed": "0"
          }
        },
        "<isol-GOOGL-acct>": {
          "<USD-asset>": {
            "is_global": false,
            "available": "250",
            "borrowed": "750"
          },
          "<GOOGL-asset>": {
            "is_global": false,
            "available": "1000",
            "borrowed": "0"
          }
        },
        "<isol-TSLA-acct>": {
          "<USD-asset>": {
            "is_global": false,
            "available": "500",
            "borrowed": "0"
          },
          "<TSLA-asset>": {
            "is_global": false,
            "available": "0",
            "borrowed": "2000"
          }
        }
      }
    }
  }
}
```

The leveraged-short account holds the user's own USD as collateral: the user supplies $500 USD into the isolated account and, with 4× leverage on that collateral, the system lends them $2000 worth of TSLA bonds (2000 bonds at $1 each) to short. The user does not borrow USD for the short — the USD leg is the user's own balance, sitting in the isolated account as collateral. The leveraged-long account uses the same model in mirror image: the user supplies $250 of their own USD, the system lends $750 USD to top it up, and the $1000 total buys 1000 GOOGL at $1 each.

Walking each non-zero entry:

| Account        | Asset | is_global | available | borrowed | What it means                                                                                        |
| -------------- | ----- | --------- | --------- | -------- | ---------------------------------------------------------------------------------------------------- |
| global         | USD   | true      | 5000      | 0        | Cash balance — not a position.                                                                       |
| global         | GOOGL | true      | 100       | 0        | Long 100 GOOGL held in the main balance.                                                             |
| isolated GOOGL | USD   | false     | 250       | 750      | User's $250 USD + $750 system-lent (4× leverage on the collateral), used to fund the leveraged long. |
| isolated GOOGL | GOOGL | false     | 1000      | 0        | Long 1000 GOOGL held in the isolated account.                                                        |
| isolated TSLA  | USD   | false     | 500       | 0        | User-supplied USD collateral in the isolated account.                                                |
| isolated TSLA  | TSLA  | false     | 0         | 2000     | Short 2000 TSLA (borrowed via 4× leverage on the $500 collateral).                                   |

Aggregating per bond asset:

| Asset                                                                                                                          | Long (sum available)                  | Short (sum borrowed, isolated only) | Net position   |
| ------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------- | ----------------------------------- | -------------- |
| GOOGL                                                                                                                          | 100 (global) + 1000 (isolated) = 1100 | 0                                   | **long 1100**  |
| TSLA                                                                                                                           | 0                                     | 2000 (isolated)                     | **short 2000** |
| These are tracked as separate per-account entries in the API response; the combined net is derived by summing across accounts. |

When placing an order, DORA validates the balance of only **one** account at a time — the global account or a specific isolated account. Balances are not pooled across accounts. For example, with 100 GOOGL in the global account and 1000 GOOGL in an isolated account, a single sell of 1100 GOOGL will be rejected. Instead, create separate orders via `POST /v1/orders`, setting the `from_global_position` field to `true` for the global account or `false` for an isolated account.

### Runnable examples

Working scripts in Go, Python, and TypeScript live at [`examples/calculating_open_positions/`](./examples/calculating_open_positions/). Each one fetches the snapshot, walks the accounts, and prints one row per (account, asset) entry with a non-zero balance — the same iteration this section describes, just done for you. Copy [`examples/calculating_open_positions/example.env`](./examples/calculating_open_positions/example.env) to `.env` inside the example folder, set `DORA_BASE_URL` and `DORA_API_KEY`, then follow the per-language README to run it.
