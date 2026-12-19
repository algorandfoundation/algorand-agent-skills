# Falcon (post-quantum) accounts

Since consensus v42 (algod v5.0.0), an Algorand account can sign with Falcon-1024 instead of Ed25519.
Pera Quantum Accounts use Falcon-1024. They connect through use-wallet like any other account, but a
dApp written for Ed25519 alone rejects or mishandles what they sign, and Pera warns its users that some
dApps don't support these accounts yet.

Tested with algosdk 3.9.0, @algorandfoundation/falcon-wasm 1.0.1 and @txnlab/use-wallet 5.4.3.

## What changes

- **Fee:** a Falcon-signed transaction needs 3,000 µAlgo (the base fee plus 2× the base fee), not 1,000.
  See [Transaction fees](https://dev.algorand.co/concepts/transactions/fees/).
- **Signature:** the signed transaction carries `pqsig` (scheme, salt, a 1,793-byte public key and a
  signature of ~1,280 bytes, at most 1,462) instead of `sig`. That adds ~4,300 characters of base64.
- **Address:** a 32-byte hash derived from the scheme, salt and public key. It looks like any other
  address, so you cannot detect Falcon from the address string. An existing account can also be
  rekeyed to a Falcon key. See [Post-quantum accounts](https://dev.algorand.co/concepts/accounts/post-quantum).

## Detect the account before you build

```ts
import { decodeEmptySignature } from '@txnlab/use-wallet'

export function isFalconAccount(emptySignature: string | undefined): boolean {
  if (emptySignature === undefined) return false
  try {
    const f = decodeEmptySignature(emptySignature)
    return f.pqsig !== undefined || f.lsig?.pqsig !== undefined
  } catch {
    return false
  }
}

// const { activeAccount } = useWallet()
// const falcon = isFalconAccount(activeAccount?.emptySignature)
```

## Rules

1. **Add the Falcon fee when building, lone or grouped:** 2,000 µAlgo per Falcon-signed transaction,
   on top of the base fee and any inner-transaction fees. In a group it can go on the Falcon-signed
   transaction or on the one that pays the pooled fee. Do it before `assignGroupID` and before anyone
   signs: changing a fee afterwards changes the group id.
2. **Handle a Falcon account you did not detect:** a wallet may not report it. A group built without
   the extra fee is rejected by the network; tell the client to build it again with the fee.
3. **Wallet fee raises on lone transactions:** Pera may raise the fee of a lone transaction before
   signing it. If your backend checks that the wallet signed what you built, allow only this: no
   group, the sender is the user who signs, a Falcon signature, only the fee raised, by a capped amount
   (e.g. 10,000 µAlgo), every other field byte-identical. Then wait for and show `signed.txn.txID()`,
   not the id of what you built.
4. **Sign-in or votes signed as a transaction:** an ungrouped 0 ALGO self-payment with fee 0 cannot
   enter a block on its own. Pera may set a 3,000 µAlgo fee on it for a Falcon account, so a strict
   `fee === 0` check rejects every Falcon sign-in. If you accept a small capped fee, accept it only with
   a Falcon signature and no other signature field, keep checking every field (type, amount 0, receiver
   = sender, no group, no rekey, no close-to, genesis hash, a single-use nonce in the note), keep the
   validity window as short as your users can sign within, never store or log signed sign-ins, and
   publish a signed vote that carries a fee only once the chain is past its `lastValid`.
5. **Verify `pqsig` on the server:** reject a transaction with more than one signature field (`sig`,
   `pqsig`, `msig`, `lsig`). Then check that `pqsig.sch` equals `algosdk.FALCON_1024_SCHEME`, that
   `algosdk.addressFromPQSig(pqsig)` (it throws on a non-canonical salt) equals the account's signer
   (`authAddr` from algod if the account is rekeyed; refuse if algod cannot answer), and that
   `falcon1024.verifyCompressed(pqsig.pk, pqsig.sig, txn.bytesToSign())` from
   `@algorandfoundation/falcon-wasm` is true. Multisig and Falcon-delegated logic signatures
   (`lsig.pqsig`) need their own handling.
6. **Size limits:** request body limits and database columns sized for Ed25519 reject a Falcon
   signature. Allow 6,000 to 8,000 characters of base64, more if you accept full 1 KB notes or large
   app arguments.

## Testing without a wallet

```ts
import algosdk from 'algosdk'
import { falcon1024 } from '@algorandfoundation/falcon-wasm'

const { publicKey, privateKey } = falcon1024.generateKey()
const acct = algosdk.addressWithSignersFromRawFalcon1024Signer({
  falcon1024PublicKey: publicKey,
  falcon1024Signer: async (m: Uint8Array) => falcon1024.signCompressed(privateKey, m),
})
// acct.addr and acct.txnSigner work like any other account. On LocalNet, Falcon signatures need
// algod 5.0.0 or later.
```
