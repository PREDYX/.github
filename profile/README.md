# Predyx

Prediction markets on Bitcoin and Lightning. People trade Yes and No shares in sats and are paid when a market resolves.

**[predyx.com](https://predyx.com)** · **[Partner platform](https://partners.predyx.com)** · **[Docs](https://partners.predyx.com/docs)** · **[Status](https://status.predyx.com)** · **[X](https://x.com/predyx_markets)**

## Predyx Partner Platform

Run prediction markets on your own site, under your own brand. Your users trade on your pages and never create a Predyx login; Predyx runs the markets, order matching, ledger and settlement, and you keep your users and your trading fees. Bitcoin moves only on deposit and withdrawal; everything in between is a ledger entry you can reconcile at any time.

| Part | What it gives you |
| --- | --- |
| **Partner API** | `https://bridge.predyx.com/v1`: signed requests (Ed25519), IP allowlist, idempotent money moves, events by feed, webhook and live stream |
| **SDK** | [`@predyxcom/partner-sdk`](https://www.npmjs.com/package/@predyxcom/partner-sdk): typed client, request signing, webhook verification, and a test mode that needs no account and no money · [source](https://github.com/PREDYX/predyx-partner-sdk) |
| **UI kit** | [`@predyxcom/partner-ui-kit`](https://www.npmjs.com/package/@predyxcom/partner-ui-kit) (web components) and [`@predyxcom/partner-ui-kit-react`](https://www.npmjs.com/package/@predyxcom/partner-ui-kit-react): markets, live charts, trading, portfolio · [source](https://github.com/PREDYX/predyx-partner-ui-kit) |
| **Demo site** | A complete partner site built on the SDK and the UI kit, to read and run locally in test mode · [source](https://github.com/PREDYX/predyx-partner-demo) |
| **Markets** | Automatic prices (LMSR) or an order book; binary or multiple outcome; market, limit and stop orders |

Start in test mode:

```sh
npm install @predyxcom/partner-sdk
```

Then read the [quick start](https://partners.predyx.com/docs) and [apply](https://partners.predyx.com) when you are ready to go live.

## Contact

Questions, integration help and security reports: [support@predyx.com](mailto:support@predyx.com)
