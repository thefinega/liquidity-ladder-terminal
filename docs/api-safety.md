# API Safety

Use a Binance API key created specifically for Liquidity Ladder Terminal.

## Recommended Binance API Permissions

- Reading: ON
- Spot & Margin Trading: ON if using Live Mode
- Withdrawals: OFF

## Strong Warning

Never enable withdrawals.

Do not use an API key with withdrawal permission in any trading tool. Withdrawal permission is not required for Liquidity Ladder Terminal.

## Key Management

Create a dedicated API key for this tool. Delete the key if you stop using the tool or if you believe the key may have been exposed.

Never share API keys, secrets, screenshots containing keys, or files that may contain saved credentials.

Use IP restrictions only if you understand Binance API IP restrictions and can keep your IP configuration stable.
