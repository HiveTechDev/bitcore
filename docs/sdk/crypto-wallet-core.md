# crypto-wallet-core (CWC)

Utility SDK for derivation, validation, and transaction building.

## Modules and key exports
- `DeriverProxy` — derive addresses/keys across chains
- `ValidationProxy` — address and URI validators per chain
- `TransactionsProxy` — create/sign/get hash/apply signature for chain-specific transactions
- `Paths` — derivation base paths per chain/network

Chains supported: BTC, BCH, ETH, XRP, DOGE, LTC, MATIC (and ERC20/MULTISIG variants via providers)

## Derivation
```ts
import Deriver from 'crypto-wallet-core/dist/derivation';

const xpub = 'xpub...';
const address = Deriver.deriveAddress('BTC', 'livenet', xpub, 0, false);

const xpriv = 'xprv...';
const { privKey, pubKey, address: ethAddr } = Deriver.derivePrivateKey(
  'ETH', 'livenet', xpriv, 0, false
);
```

## Validation
```ts
import Validation from 'crypto-wallet-core/dist/validation';

const ok = Validation.validateAddress('BTC', 'mainnet', '12c6DSiU4Rq3P4Zx...');
const validUri = Validation.validateUri('ETH', 'ethereum:0xabc...?value=1e18');
```

## Transactions
```ts
import Tx from 'crypto-wallet-core/dist/transactions';

// Create a BTC tx
const btcHex = Tx.create({
  chain: 'BTC',
  inputs: [{ txid: '...', vout: 0, script: '...', satoshis: 10000 }],
  outputs: [{ toAddress: '1abc...', satoshis: 9000 }],
  change: { address: '1chg...' }
});

// Sign EVM tx
const sig = Tx.getSignature({
  chain: 'ETH',
  tx: '0x02f8...',
  key: { privKey: '<hex>', pubKey: '<hex>' }
});
```

Notes:
- For ERC20/MULTISIG/MATIC variants, set `chain` to the appropriate key listed in `transactions/index.ts`.
- Address derivation base paths are exposed via `Deriver.pathFor(chain, network, account)`.
