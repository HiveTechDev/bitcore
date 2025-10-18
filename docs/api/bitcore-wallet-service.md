# Bitcore Wallet Service (BWS) API

Base URL: `/bws/api`
Auth: Most endpoints require headers `x-identity`, `x-signature`, optional `x-session`. See client SDK for signing.

## Common headers
- `x-client-version`: client version string
- `User-Agent`: propagated to service

## Version and Status
- GET `/v1/version/` — service version
- GET `/latest-version` — latest Copay/Wallet app version (cached)

## Wallet lifecycle
- POST `/v2/wallets/` — create wallet
- POST `/v2/wallets/:id/copayers/` — join wallet
- GET `/v3/wallets/` — get status for current wallet
- GET `/v1/wallets/all/` — batch status for multiple identities (header `x-identities`)
- GET `/v1/wallets/:identifier/` — support-staff lookup

Example create wallet:
```bash
curl -X POST "$BWS/v2/wallets/" \
  -H 'Content-Type: application/json' \
  -H "x-identity: <pubkey>" -H "x-signature: <sig>" \
  -d '{"name":"My Wallet","m":1,"n":1,"network":"livenet","coin":"btc"}'
```

## Preferences
- GET `/v1/preferences/`
- PUT `/v1/preferences`

## Addresses
- POST `/v4/addresses/` — create address
- GET `/v1/addresses/` — list addresses (`limit`, `reverse`)
- POST `/v1/addresses/scan/` — start gap-limit scan

## Balance and UTXOs
- GET `/v1/balance/` — optional `coin`, `tokenAddress`, `multisigContractAddress`, `twoStep`
- GET `/v1/utxos/` — optional `addresses=comma,separated`
- GET `/v1/txcoins/` — `txId`
- GET `/v1/sendmaxinfo/` — compute send-max with fee options

## Fee levels and gas
- GET `/v2/feelevels/` — `coin|chain`, `network`
- POST `/v3/estimateGas/` — EVM gas estimation via wallet context

## Tx proposals (TXPs)
- POST `/v3/txproposals/` — create txp
- POST `/v2/txproposals/:id/publish/`
- POST `/v1/txproposals/:id/signatures/` — deprecated
- POST `/v2/txproposals/:id/signatures/` — sign (supports BCH Schnorr)
- POST `/v1/txproposals/:id/broadcast/`
- DELETE `/v1/txproposals/:id/`
- GET `/v1/txproposals/:id/`
- GET `/v2/txproposals/` — pending txps
- GET `/v1/txhistory/` — history (`skip`, `limit`, `tokenAddress`, `multisigContractAddress`, `includeExtendedInfo`)
- POST `/v1/broadcast_raw/` — broadcast raw tx

Example create+sign+publish (flow outline):
```bash
# 1) create
curl -X POST "$BWS/v3/txproposals/" -H "x-identity: ..." -H "x-signature: ..." \
  -H 'Content-Type: application/json' -d '{"toAddress":"...","amount":10000,"coin":"btc","message":"test"}'
# 2) sign (client generates signatures and posts)
curl -X POST "$BWS/v2/txproposals/<txpId>/signatures/" -H "x-identity: ..." -H "x-signature: ..." \
  -H 'Content-Type: application/json' -d '{"signatures":["<hex>"],"maxTxpVersion":3,"supportBchSchnorr":true}'
# 3) publish/broadcast
curl -X POST "$BWS/v1/txproposals/<txpId>/publish/" -H "x-identity: ..." -H "x-signature: ..."
```

## Notifications and notes
- GET `/v1/notifications/` — poll with `timeSpan`, `notificationId`
- GET `/v1/txnotes/:txid`
- PUT `/v1/txnotes/:txid/`
- GET `/v1/txnotes/` — optional `minTs`

## Auth and sessions
- POST `/v1/login/`
- POST `/v1/logout/`

## Rates
- GET `/v1/fiatrates/:code/`
- GET `/v2/fiatrates/:code/`
- GET `/v3/fiatrates/`
- GET `/v3/fiatrates/:coin/`

## Utilities
- GET `/v1/nonce/:address` — EVM nonce
- POST `/v1/clearcache/`

## Third-party services
- OneInch DEX: GET `/v1/service/oneInch/getReferrerFee`, POST `/v1/service/oneInch/getSwap/:chain?`, GET `/v1/service/oneInch/getTokens/:chain?`
- Moonpay: POST `/v1/service/moonpay/*`
- Ramp: POST `/v1/service/ramp/*`
- Simplex: POST `/v1/service/simplex/*`, GET `/v1/service/simplex/events`
- Wyre: POST `/v1/service/wyre/*`
- Changelly: POST `/v1/service/changelly/*`
- PayId: GET `/v1/service/payId/:payId`
- DEX spender whitelist: GET `/v1/services/dex/getSpenderApprovalWhitelist`
- Services data: GET `/v1/services`
- Availability: POST `/v1/service/checkAvailability`

## Advertisements (staff)
- POST `/v1/advertisements/`
- GET `/v1/advertisements/`
- GET `/v1/advertisements/:adId/`
- GET `/v1/advertisements/country/:country`
- POST `/v1/advertisements/:adId/activate`
- POST `/v1/advertisements/:adId/deactivate`
- DELETE `/v1/advertisements/:adId/`

## Deprecated endpoints
Numerous v1/v2 routes are retained for legacy clients (e.g., `/v1/feelevels/`, `/v1/addresses/`, `/v1/txproposals/`). Prefer the v2/v3 variants above.

Notes:
- All authenticated requests must be signed (see client SDK for `x-signature` message format).
- Rate limiting applies to some endpoints (wallet creation, fee levels).
