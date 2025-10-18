# Insight UI Components

Public React components/pages exported by `packages/insight`.

## Pages
- `pages/index.tsx` — Home
- `pages/search.tsx` — Search results
- `pages/address.tsx` — Address view
- `pages/block.tsx` — Block view
- `pages/blocks.tsx` — Recent blocks
- `pages/transaction.tsx` — Transaction view

Usage (React Router example):
```tsx
<Route path=":" element={<Layout />}> {/* layout wrapper */}
  <Route index element={<Home />} />
  <Route path=":currency/:network/address/:address" element={<Address />} />
  <Route path=":currency/:network/block/:block" element={<Block />} />
  <Route path=":currency/:network/tx/:txid" element={<TransactionHash />} />
</Route>
```

## Components
- Layout: default export `components/layout.tsx` (wraps header/footer, parallax background)
- BlockDetails: default export `components/block-details.tsx`
  - Props: `{ currency: string; network: string; block: string }`
- TransactionDetails: default export `components/transaction-details.tsx`
  - Props: `{ transaction: Transaction; currency: string; network: string; refTxid?: string; refVout?: number }`
- EthBlockDetails, TransactionDetailsEth — ETH-specific views
- Header, Footer, Body, Search, Info, ThemeChanger
- Utility components: CopyText, InfiniteScrollLoadSpinner, Coin, CoinList, TransactionSummary

Notes:
- Data is fetched from Bitcore Node API via `packages/insight/src/api/api.ts` fetcher (axios + SWR patterns).
- Styled components in `assets/styles/*` provide theming (light/dark) and layout primitives.
