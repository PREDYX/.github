<p align="center"><img src="assets/banner.png" alt="Predyx: prediction markets on Bitcoin and Lightning" width="100%"></p>

<p align="center">
  <a href="https://predyx.com"><b>predyx.com</b></a> ·
  <a href="https://partners.predyx.com"><b>Partner platform</b></a> ·
  <a href="https://partners.predyx.com/docs"><b>Docs</b></a> ·
  <a href="https://status.predyx.com"><b>Status</b></a> ·
  <a href="https://x.com/predyx_markets"><b>X</b></a>
</p>

Predyx is a prediction market platform built for Bitcoin. Anyone can turn a question about elections, Bitcoin, sports, AI or culture into a market in minutes; people trade Yes and No shares in sats, deposit and withdraw over Lightning, and winning shares pay out when the market resolves.

The same engine is also infrastructure: with the **Predyx Partner Platform**, other sites run their own prediction markets on Predyx under their own brand.

## The Predyx app

<table>
<tr>
<td width="50%"><img src="assets/predyx-home.jpg" alt="Predyx home: create a market in minutes, featured markets"></td>
<td width="50%"><img src="assets/predyx-market.jpg" alt="A Predyx market: live chart, Yes and No prices, trade ticket"></td>
</tr>
<tr>
<td align="center">Create a market from a question, browse featured markets</td>
<td align="center">Live chart, Yes / No prices and a trade ticket in sats</td>
</tr>
</table>

- **Markets in minutes:** binary Yes / No or several outcomes, with automatic prices (LMSR) or an order book.
- **Bitcoin native:** every amount is in sats; deposits and withdrawals go over Lightning.
- **Trading:** market, limit and stop orders, live prices and charts, a portfolio with profit and loss.
- **Exact settlement:** a double-entry ledger records every sat; winners are paid when a market resolves.

## Predyx Partner Platform

Run prediction markets on your own site, under your own brand. Your users trade on your pages and never create a Predyx login. Predyx runs the markets, order matching, ledger and settlement; you keep your users and your trading fees. In short, you rent our prediction market infrastructure instead of building an exchange. Bitcoin moves only on deposit and withdrawal; everything in between is a ledger entry you can reconcile at any time.

<table>
<tr>
<td width="50%"><img src="assets/partners-site.jpg" alt="partners.predyx.com"></td>
<td width="50%"><img src="assets/demo-markets.jpg" alt="A partner site built with the UI kit: market list"></td>
</tr>
<tr>
<td align="center"><a href="https://partners.predyx.com">partners.predyx.com</a>: docs and the application</td>
<td align="center">A partner site built with the UI kit (demo, test mode)</td>
</tr>
</table>

| Part | What it gives you |
| --- | --- |
| **Partner API** | `https://bridge.predyx.com/v1`: signed requests (Ed25519), IP allowlist, idempotent money moves, events by feed, webhook and live stream |
| **SDK** | [`@predyxcom/partner-sdk`](https://www.npmjs.com/package/@predyxcom/partner-sdk): typed client, request signing, webhook verification, and a test mode that needs no account and no money · [source](https://github.com/PREDYX/predyx-partner-sdk) |
| **UI kit** | [`@predyxcom/partner-ui-kit`](https://www.npmjs.com/package/@predyxcom/partner-ui-kit) (web components) and [`@predyxcom/partner-ui-kit-react`](https://www.npmjs.com/package/@predyxcom/partner-ui-kit-react): markets, live charts, trading, portfolio · [source](https://github.com/PREDYX/predyx-partner-ui-kit) |
| **Partner panel** | Money, markets, users, API keys, webhooks, events and an emergency stop, for your team |
| **Demo site** | A complete partner site on the SDK and the UI kit, to read and run locally in test mode · [source](https://github.com/PREDYX/predyx-partner-demo) |

<p align="center"><img src="assets/demo-market.jpg" alt="A market page on a partner site: chart, outcomes and trade ticket from the UI kit" width="85%"></p>

### Start building

```sh
npm install @predyxcom/partner-sdk
```

Build against test mode first, no account needed: [quick start](https://partners.predyx.com/docs). When you are ready to go live, [apply](https://partners.predyx.com).

## Contact

Questions, integration help and security reports: [support@predyx.com](mailto:support@predyx.com)
