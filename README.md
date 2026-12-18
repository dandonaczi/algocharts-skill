# Algoros for Claude

Ask Claude about Bitcoin on-chain data, and let it set up your open AlgoCharts chart.

- "Are short-term holders in profit right now?"
- "How does Bitcoin's MVRV compare with the last four years?"
- "Open BTC on the daily chart and add a 200-day moving average."

The on-chain values are computed from Algoros' own Bitcoin node and updated daily.

## What you need

- A free AlgoCharts account. It covers on-chain metrics (up to 100 calls per day) and chart control.
- For chart control: AlgoCharts open in your browser, signed in.
- For order book walls, liquidation zones, flow and the market overview: Premium.

## Install

**Claude app**

1. Open Plugins, choose "Add" and enter this address as a marketplace: `https://github.com/dandonaczi/algocharts-skill`
2. Install the `algoros` plugin.
3. Open the installed plugin, go to "Connectors" and click "Connect" next to the `algoros` server.
4. AlgoCharts opens in your browser. Sign in, tick what Claude is allowed to do and confirm.
5. Start a new conversation and ask a question, for example one from the top of this page.

The buttons may have slightly different names in your version of the app. The search on the Plugins page does not find
Algoros until you have added the marketplace.

**Claude Code**

Run this, then enter `/mcp`, choose `algoros` and sign in.

```
/plugin install algoros --marketplace dandonaczi/algocharts-skill
```

**Only the skill, without the plugin**

Connect the Algoros server as described at https://algoros.ai/your-ai/. Then download `algocharts.skill` from the
[releases](https://github.com/dandonaczi/algocharts-skill/releases) and add it where you manage your skills. The same page
explains how to connect ChatGPT and Cursor, which work without the skill.

## What is in here

- `skills/algocharts`: instructions that tell Claude which metric fits a question and how to read it. Text only, no code.
- `.mcp.json`: the address of the Algoros server, `https://charts.algoros.ai/mcp`. You sign in through your browser and
  choose which rights Claude gets. You can revoke them at any time in your account.

If you have already connected the Algoros server yourself, the skill folder alone is enough.

## Good to know

Claude reads data and changes the chart view. It cannot trade or access exchange accounts, and it can only propose alerts,
which you confirm with a click. The answers describe the market and are not investment advice.

Setup for each app: https://algoros.ai/your-ai/ · Terms: https://algoros.ai/terms/ · Privacy: https://algoros.ai/privacy/

## License

The text in this repository is under the [MIT License](LICENSE). The license does not cover the Algoros name and logo or
the data of the Algoros server. The data is subject to the [terms of use](https://algoros.ai/terms/).
