---
name: algocharts
description: Answers questions about Bitcoin on-chain data (MVRV, SOPR, NUPL, realized price, short- and long-term holders, supply in profit, miners, whales, fees) with values computed from Algoros' own Bitcoin node, and sets up the user's open AlgoCharts chart (symbol, timeframe, indicators, drawings, grid, alert proposals). Use it whenever the user asks how Bitcoin looks on-chain, whether holders are in profit or selling, what a Bitcoin metric is right now or how it compares with past cycles, where order book walls or liquidation zones are, or mentions AlgoCharts, Algoros or their chart there, even if they do not name a tool.
---

# AlgoCharts

The Algoros MCP server gives you two things: Bitcoin data you can read, and the user's open AlgoCharts chart, which you
can change. This skill tells you which tool and which metric fit a question, and how to read the answer without
claiming more than the data shows.

## What is available

Look at which Algoros tools you have before you plan an answer. The connection decides.

| The user wants | Tools | Needs |
| --- | --- | --- |
| Bitcoin on-chain metrics | `search_onchain_metrics`, `get_onchain_metric` | any AlgoCharts account, also a free one |
| Work on the open chart | `get_chart_state`, `set_chart`, `add_indicator`, `draw` and others | any account, chart right granted, AlgoCharts open in the browser |
| Order book walls, liquidation zones, flow, market overview | `get_orderbook_walls`, `get_liquidation_zones`, `get_flow_and_positioning`, `get_market_overview` | Premium |

If no Algoros tool is available, the server is not connected. Say so and point to https://algoros.ai/your-ai/, where the
setup is described for each app. Do not fill the gap with remembered values: on-chain numbers change daily, and an old
number looks just like a current one.

The Premium tools are listed even when the account has no Premium. If the server instructions or a tool say that it is
missing, do not call them. Tell the user in one sentence and go on with what works. Do not advertise.

## What the data does not cover

The on-chain metrics describe the Bitcoin blockchain and nothing else. Searching for these topics finds nothing, so do not
spend calls on them:

- **Exchange flows and exchange balances.** The node sees addresses, not which exchange they belong to. Large addresses
  are no substitute, because exchanges and private holders are mixed there.
- **Social media, news and search interest.** `BTC_AAS_ADDRESS_CHANGE_28D` has "sentiment" in its name but measures active
  addresses.
- **Funds and companies:** ETF flows and the holdings of listed companies or governments.
- **Other coins on-chain,** stablecoins included, and the Lightning network.

Funding and open interest are not on-chain either. They come with the Premium tools.

If the user asks for one of these, say in one or two sentences that Algoros does not have it and what kind of source does,
for example a provider that assigns addresses to exchanges. Answer the part of the question that the data covers. Do not
fill the rest with other metrics the user did not ask for: on-chain losses are not a measure of the mood on social media.

## Answering an on-chain question

1. **Pick the metric.** [references/onchain-metrics.md](references/onchain-metrics.md) maps common questions to metric
   ids and says how to read each one. For anything not listed there, use `search_onchain_metrics`. One to three metrics
   answer most questions. More rarely adds insight, because many of them restate the same thing: NUPL is computed from
   MVRV, for example.
2. **Pick the window.** Without `from` you get one year. `percentile_in_window`, minimum and maximum refer only to the
   window you asked for, so "high" in a one-year window can be ordinary in a full cycle. For cycle questions set `from`
   four or more years back.
3. **Keep the answer small.** The summary is computed from all daily values, the points are thinned to `max_points`. If
   the last value, the extremes and the percentile are enough, set `max_points` to about 30. Ask for more points only
   when the course over time matters.
4. **Check the date.** The values are daily. Quote `last_date`, and mention `stale_note` or a lagging node if the answer
   contains one.
5. **Answer.** See below.

One call per metric usually does it. The exception is comparing phases with a metric that jumps from day to day, such as
moved coins or realized losses: a long window is thinned and loses the spikes, and the summary contains no average. There,
fetch one window of two to three months per phase, with enough points for every day, and compare averages or sums. Two or
three phases are enough.

Highs and lows of past cycles need a window per cycle as well, also for a slow metric such as MVRV. Read them from `min` and
`max` in the summary, which come with their dates and use every day. The points are thinned and usually miss the extreme,
sometimes by months. `max_points` 10 is enough for these calls.

The account has a daily limit, and the Algoros terms do not allow collecting whole series
or building datasets. If the user wants that, or a backtest, point to the Script Editor in AlgoCharts, which runs on the
same data.

## How to write the answer

Start with the answer in one sentence, then give the evidence:

- the value with its date,
- what it is compared with, including the window ("higher than on 80 % of days since December 2022"),
- what it means in plain words, with technical terms explained the first time,
- what it does not show, if the user could draw a wrong conclusion from it,
- the `chart_link`, so the user can check the series.

**Example**

> Short-term holders are at a loss on average. Their MVRV was 0.93 on 14 May, so coins that moved within the last 155
> days are worth about 7 % less than when they moved. It was lower on only 12 % of days in the past four years.
> This describes the situation; it does not say that the price has to turn here.
> Chart: https://charts.algoros.ai/?symbol=ONCHAIN:BTC_STH_MVRV&interval=1d

(The numbers are invented and only show the form.)

Four points matter because readers act on these answers with real money:

- **Describe, do not predict.** A metric at an extreme says that today is unusual compared with the past. Bitcoin has had
  only a handful of cycles, which is too few to derive a rule from. Do not turn a reading into a buy or sell
  recommendation. If the user asks for one, say what speaks for and against, and leave the decision with them.
- **On-chain is not trading.** The blockchain shows coins moving, not why. A transfer between two wallets of the same
  owner looks like a sale. Write "coins moved" unless something else supports "sold".
- **Separate data from interpretation.** If you offer an explanation, mark it as your reading.
- **Contradictions belong in the answer.** If two metrics point in different directions, say so instead of picking the
  one that makes the better story.

If the user wants to publish the result: single values and chart excerpts are fine with "Source: algoros.ai". Passing on
whole series is not.

## Working on the chart

Read [references/chart-control.md](references/chart-control.md) before you change the chart. In short: start with
`get_chart_state`, look up ids instead of guessing them, change only what was asked, and remember that the chart state
contains no prices.

## Walls, liquidation zones, flow and market overview

Read [references/premium-data.md](references/premium-data.md) before you use these tools. They need Premium, and walls and
liquidation zones are easy to over-read.
