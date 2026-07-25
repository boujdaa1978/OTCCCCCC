# BOUJDAA OTC TRADE PRO

Commercial-ready foundation for a manual-execution OTC signal application.

## Safety baseline

- Pocket Option OTC is the primary platform.
- Quotex OTC is the secondary platform.
- No automatic order execution or account credentials.
- No synthetic candles, random prices, or fake signals.
- Platform-window frames are processed locally and are not uploaded.
- Exact trade expiry is restricted to 1, 2, 3, 4, or 5 minutes.
- The OTC currency catalog includes majors, crosses, and selected exotics.
- AUTO-DETECT is the preferred mode because platform availability and labels
  can change by platform and session.
- Entry and expiry must be synchronized to the visible platform clock; if clock
  verification fails, the engine returns WAIT.
- The browser build requires the user to approve window sharing. The future
  Windows/Electron build will use an explicit local capture selector.
- BUY/SELL remains locked until reliable platform candle extraction is implemented and verified.

## Run locally

```bash
npm install
npm run dev
```

## Build

```bash
npm run build
```

## Next engineering milestone

Implement and validate a local screen-capture candle extraction pipeline. The engine must fail closed whenever the chart, timeframe, asset, or candle boundaries cannot be read reliably.
