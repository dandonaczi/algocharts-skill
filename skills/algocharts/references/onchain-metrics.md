# On-chain metrics: which one answers the question

Short-term holders (STH) are coins that last moved less than 155 days ago, long-term holders (LTH) are coins unmoved for
155 days or more. The age belongs to the coin, not to a person.

"Realized" means: every coin counts at the price of the hour in which it last moved. That is a good approximation of what
its holder paid, but not a purchase receipt.

## Contents

- Is Bitcoin high or low compared with what holders paid?
- Are holders in profit or at a loss?
- Is anyone selling, and at a profit or a loss?
- What are long-term holders doing?
- What are large holders doing?
- How are the miners doing?
- How busy is the network?
- Earlier bear markets
- Traps

## Is Bitcoin high or low compared with what holders paid?

| Metric | Reading |
| --- | --- |
| `BTC_MVRV` | Market value divided by realized value. 1 = the average holder breaks even, 2 = coins are worth twice what was paid. The peaks have become lower from cycle to cycle, so an old peak value is not a target. |
| `BTC_MVRV_Z` | The same gap in relation to its usual fluctuation. Better for comparing distant years. |
| `BTC_REALIZED_PRICE` | Average cost of all coins in USD. |
| `BTC_STH_REALIZED_PRICE`, `BTC_LTH_REALIZED_PRICE` | Average cost of the two groups in USD. |
| `BTC_STH_MVRV`, `BTC_LTH_MVRV` | Position of each group: above 1 in profit, below 1 at a loss. |

The tools return no BTC price. You do not need one to say whether the price is above or below a cost basis: the matching
MVRV says it. `BTC_STH_MVRV` below 1 means that the price is below the short-term holders' cost, and 0.9 means 10 % below.

## Are holders in profit or at a loss?

| Metric | Reading |
| --- | --- |
| `BTC_SUPPLY_IN_PROFIT` | Share of coins that last moved at a lower price, in percent. |
| `BTC_STH_SUPPLY_IN_PROFIT`, `BTC_LTH_SUPPLY_IN_PROFIT` | The same for each group. |
| `BTC_NUPL` | Unrealized profit as a share of market value. Computed from MVRV (1 − 1 / MVRV), so it is not a second, independent confirmation. |

`BTC_SUPPLY_IN_PROFIT` counts coins, `BTC_MVRV` weighs them by amount of profit. They can diverge: many coins slightly at
a loss and a few with large gains give a low share in profit and an MVRV above 1.

## Is anyone selling, and at a profit or a loss?

| Metric | Reading |
| --- | --- |
| `BTC_SOPR` | Coins moved that day: value now divided by value when they last moved. Above 1 moved at a profit on average, below 1 at a loss. |
| `BTC_ASOPR` | SOPR without coins younger than one hour, so less noise. Usually the better choice. |
| `BTC_STH_ASOPR`, `BTC_LTH_SOPR` | The same for each group. `BTC_STH_SOPR` also exists and includes coins younger than one hour. |
| `BTC_REALIZED_PROFIT`, `BTC_REALIZED_LOSS` | Realized profit and loss in USD per day. The loss is a positive number. |
| `BTC_NRPL` | Realized profit minus realized loss, USD per day. |

These values jump from day to day. Judge them by a stretch of several days or weeks, not by the last point. USD amounts
grow with the price, so a record in dollars is not automatically a record in relation to the size of the market.

## What are long-term holders doing?

| Metric | Reading |
| --- | --- |
| `BTC_LTH_SUPPLY`, `BTC_STH_SUPPLY` | Amount held by each group in BTC. |
| `BTC_ACTIVE1Y` | Coins unmoved for more than a year, in BTC. Despite its id it measures inactive coins. |
| `BTC_BDD` | Coin days destroyed: moved coins times the days they had rested. Jumps when old coins move. |
| `BTC_LTH_SPENT` | BTC moved per day by long-term holders. |
| `BTC_REVIVED_5Y`, `BTC_REVIVED_10Y` | Moved coins that had rested for at least that long. |

A coin enters the long-term group by waiting. Rising `BTC_LTH_SUPPLY` therefore reflects purchases from about five months
ago that were not moved since, not purchases today.

## What are large holders doing?

| Metric | Reading |
| --- | --- |
| `BTC_WHALE_TX_1M`, `BTC_WHALE_VOLUME_1M_USD` | Transactions of at least 1 million USD per day: number and volume. |
| `BTC_ACCUMULATION_BALANCE` | Coins on addresses with at least 10 BTC that have never spent anything. Includes exchange cold wallets and lost coins. |
| `BTC_TOP_100_HOLDERS` | Balance of the 100 largest addresses, exchange wallets included. |

By address size: `BTC_ADDR_SUPPLY_1K_10K` and `BTC_ADDR_SUPPLY_10KPLUS` hold the BTC on addresses of that size, and a search
for `addr_supply` lists the other sizes. `BTC_ADDR_BAL_1K` counts addresses with at least 1,000 BTC.

An address is not a person: one holder can have
thousands, and one exchange address can hold the coins of millions of customers. When an exchange reorganizes its
wallets, these series move without a change of ownership.

## How are the miners doing?

| Metric | Reading |
| --- | --- |
| `BTC_MINER_REVENUE` | Subsidy plus fees, USD per day. |
| `BTC_HASHPRICE` | Revenue per unit of computing power and day. |
| `BTC_MINING_COST_RATIO` | Electricity cost per new coin divided by the price, from a model at a fixed electricity price. Above 1 the electricity costs more than the coin is worth. A model of the whole network, not a statement about a particular company. |
| `BTC_MINER_NETFLOW_BTC` | Inflow minus outflow of miner addresses. Negative: more leaves than arrives. |
| `BTC_HASHRATE_BMP` | Computing power in TH/s (divide by 1,000,000 for the usual EH/s), estimated from the blocks found. Fluctuates by chance from day to day, so compare longer stretches. |

## How busy is the network?

| Metric | Reading |
| --- | --- |
| `BTC_TX_COUNT` | Transactions per day. |
| `BTC_ACTIVE_ADDRESSES` | Addresses that sent or received that day. |
| `BTC_TRANSFER_VOLUME_USD` | Value transferred per day. |
| `BTC_FEE_RATE_P50` | Typical fee rate in sat/vB on that day. A daily value, not a fee recommendation for a payment right now. |

## Earlier bear markets

Price lows for choosing comparison windows: January 2015, December 2018, November 2022. March 2020 was a short crash, not
the end of a long decline. Three cases show what happened before, not what has to happen next.

## Traps

- **`change_in_window_pct`** compares the first and last day. It is meaningless for values that cross zero, such as NUPL
  or `BTC_NRPL`, and for percentages it is a relative change, not percentage points.
- **Thinned points** can skip a peak. Take extremes from the summary, not from the points.
- **Early years**: before 2012 there was little trading and few holders. Leave these years out of comparisons unless the
  user asks for them.
- **Old coins moving** often has a technical reason, such as an exchange changing its wallets or holders switching to new
  address types. Check whether a single day makes up most of a total. If so, give the figure with and without that day and
  look at `BTC_REVIVED_5Y` for the same date: one huge block of very old coins points to a move between wallets.
- **Moved coins change group**: after any transfer, even to the owner's own wallet, a coin counts as short-term. The
  long-term supply therefore also falls when nothing was sold.
- **Two names, one idea**: agreement between MVRV, NUPL and supply in profit is expected and does not make a finding
  three times as certain. For a real second view, combine valuation (MVRV) with behaviour (SOPR, long-term holders).
- `BTC_MARKET_CAP` needs Premium. All other metrics here work with a free account.
- Each metric has a public page with definition and history: https://algoros.ai/metrics/
