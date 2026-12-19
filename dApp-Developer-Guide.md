Poqum injects a wallet provider as `window.poqum` on HTTPS pages and local development pages at `http://localhost` and `http://127.0.0.1`. Public HTTP pages are not supported. No npm package is needed to call the injected provider.

## Discover the provider

Prefer the explicit `window.poqum` provider. It exposes `isPoqum` for identification and dispatches `poqum#initialized` when it is installed in the page.

```js
function getPoqum() {
  if (window.poqum?.isPoqum) return Promise.resolve(window.poqum);

  return new Promise((resolve) => {
    const onInitialized = () => {
      clearTimeout(timeout);
      resolve(window.poqum?.isPoqum ? window.poqum : null);
    };
    const timeout = setTimeout(() => {
      window.removeEventListener('poqum#initialized', onInitialized);
      resolve(null);
    }, 2000);
    window.addEventListener('poqum#initialized', onInitialized, { once: true });
  });
}
```

## Connect

Call `requestAccounts()` from a user action, such as a Connect button. Poqum asks the user to approve the site. Until approval, the site receives no address.

```js
const poqum = await getPoqum();
if (!poqum) throw new Error('Poqum Wallet is not installed.');

const [address] = await poqum.requestAccounts();
console.log('Connected address:', address);
```

Connection approval shares one fresh receiving address for the network selected in Poqum. A user must separately approve each message-signing or payment request.

## Read connection state and listen for changes

`getAccounts()` returns the currently shared addresses. `getNetwork()` returns `livenet` for Mainnet or `testnet` for Testnet 4. The `testnet` value is retained for UniSat-compatible naming; it means Testnet 4 in Poqum.

```js
const accounts = await poqum.getAccounts();
const network = await poqum.getNetwork();

function onAccountsChanged(accounts) {
  console.log('Accounts:', accounts);
}
function onNetworkChanged(network) {
  console.log('Network:', network);
}

poqum.on('accountsChanged', onAccountsChanged);
poqum.on('networkChanged', onNetworkChanged);
// Later, when your app no longer needs the listeners:
poqum.removeListener('accountsChanged', onAccountsChanged);
poqum.removeListener('networkChanged', onNetworkChanged);
```

A disconnect clears the page's cached account. Listen for `accountsChanged` with an empty array and the `disconnect` event to update your UI. The provider also supports `disconnect()`.

## Sign a message

Message signing requires an active connection and user approval. Poqum currently supports the `ecdsa` message-signature format. The returned value is a signature string.

```js
const signature = await poqum.signMessage('Sign in to Example App');
```

## Request a payment

Amounts are positive whole satoshis. A payment request opens Poqum's review and signing flow; after approval, the promise resolves with a transaction ID and signed transaction hex. Poqum does not broadcast dApp payments, so the dApp is responsible for broadcasting the returned signed transaction.

```js
const payment = await poqum.sendBitcoin(
  'tb1q…',
  '50000',
  { idempotencyKey: `invoice-${invoice.id}` }
);

console.log(payment.txid, payment.signedTransactionHex);
```

Use a stable, unique `idempotencyKey` for each payment intent and reuse it when retrying that same intent. This lets Poqum recover the same signed transaction after a timeout or restart. Never reuse a key for a different recipient, amount, or network.

The request uses the currently connected network. Testnet 4 SegWit addresses must be valid; all-uppercase addresses are accepted and canonicalized, while mixed-case addresses are rejected.

### UniSat-compatible transfer request

Poqum also accepts one-recipient `sendTransfer` requests through `request()`:

```js
const payment = await poqum.request('sendTransfer', {
  senderAddress: address,
  network: { type: 'Testnet4' },
  recipients: [{ address: 'tb1q…', amountSats: '50000' }],
  idempotencyKey: `invoice-${invoice.id}`,
});
```

Supported network types are `Mainnet`, `Testnet`, and `Testnet4`; when supplied, the requested network must match the connected wallet network. `senderAddress` must match the connected address. It identifies the requesting account and does not choose which vaults fund the payment.

## Errors and unsupported signing

Provider methods return promises and reject when a request is declined, invalid, unsupported, or made without the required connection. Handle errors around each user-triggered request and show an actionable message.

Poqum blocks blind-signing methods, including `signPsbt`, `signTransaction`, and raw-transaction signing. dApps cannot use the provider to sign arbitrary PSBTs or raw transaction data.

## Try the integration locally

The repository includes a dApp connection lab with working examples and request buttons. Follow [dapp/README.md](https://github.com/poqum-wallet/Poqum/blob/main/dapp/README.md) to run it with the unpacked extension.