# Troubleshooting

## Problem: App does not open

Possible fixes:

- Extract the ZIP first.
- Keep the EXE and `_internal` folder together.
- Do not run from inside the ZIP.
- Check antivirus quarantine.
- Try running as administrator.

## Problem: Binance order rejected

Possible causes:

- Min notional too low.
- Invalid price precision.
- Invalid quantity precision.
- Insufficient balance.
- Wrong API permissions.
- Invalid symbol.

## Problem: API error

Possible causes:

- Wrong API key.
- Wrong secret.
- Trading permission disabled.
- IP restriction mismatch.
- Binance maintenance.

## Problem: Too many levels

Fix:

- Increase step size.
- Narrow the price range.
- Reduce ladder complexity.

## Problem: Simulation works but Live Mode fails

Simulation Mode does not guarantee Live Mode behavior. Binance account rules, balances, permissions, symbol filters, market conditions, and exchange validation affect live execution.
