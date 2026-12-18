# Walls, liquidation zones, flow, market overview

These tools need Premium. They cover the current situation; on-chain metrics cover the longer view.

| Question | Tool |
| --- | --- |
| Where are large resting orders? | `get_orderbook_walls` |
| Where would leveraged positions be liquidated? | `get_liquidation_zones` |
| Who is more active, buyers or sellers? How is the market positioned? | `get_flow_and_positioning` |
| How does Bitcoin look overall today? | `get_market_overview` |

For "how does Bitcoin look?" `get_market_overview` is usually enough on its own. Add one of the others only if the user
asks for levels or short-term activity.

## Order book walls

- A wall is a resting order that can be cancelled at any time. It is not a floor or a ceiling.
- Compare `now` with `persistent`. A wall that appears in both has been there for a while. One that only appears in `now`
  may be gone in a minute.
- `x_median` says how much larger a wall is than its surroundings. That means more than the dollar amount alone.
- The data covers one exchange per call and only the range in `coverage_now`. Outside it, nothing is known. That is
  different from "no walls".

## Liquidation zones

- These are estimates from a model of open interest, prices and typical leverage, not measured positions. Say "estimated".
- Zones below the price are longs, zones above are shorts.
- A large zone does not mean that the price will go there.

## Flow and positioning

- The data comes from one exchange and one contract type, Binance perpetuals. Do not present it as the whole market.
- Every trade has a buyer and a seller. "More buying" means that more buyers traded at market price.
- Shares close to 50 % are balanced. Say so instead of looking for a tendency.

## Market overview

- It is rebuilt once per day. Quote `data_day`.
- Zones and positions compare today with recent years. They describe and are not a tested signal.

## Citing levels

Give the price, the distance from the current price in percent, the source and the time: "bid wall around 58,400, 2.1 %
below the price, Binance perpetual order book, 14:05 UTC". Levels age quickly, so fetch them again if the conversation
continues later.

If the user wants the levels in the chart, draw them with `draw` and write the source in the label. Two or three levels
are readable, ten are not.
