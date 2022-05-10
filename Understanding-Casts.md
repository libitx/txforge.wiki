A Bitcoin transaction consists of two sides: inputs and outputs.

An output contains a locking script which locks a number of satoshis to a puzzle. An input contains an unlocking script which provides the solution to a previous output's puzzle.

These puzzles, the locking and unlocking scripts, are defined using Bitcoin's scripting language. A Cast is very simply a JavaScript class with an API for defining locking and unlocking scripts. A Cast is therefore a script template, and using a Cast is a case of calling a function and passing a few paramters. This is where TxForge excels and takes a lot of pain away for developers.

## Built-in casts

TxForge ships with the following Casts, supporting some very common transaction templates:

- [P2PKH - Pay to Public Key Hash](#p2pkh---pay-to-public-key-hash) (or pay to an address)
- [P2PK - Pay to Public Key](#p2pk---pay-to-public-key)
- [P2MS - Pay to Multi Sig](#p2ms---pay-to-multi-sig)
- [P2RPH - Pay to R-Puzzle Hash](#p2rph---pay-to-r-puzzle-hash)
- [OpReturn - A non-spendable data output]()

These Casts can be accessed:

```js
import { casts } from 'txforge'

const { P2PKH, P2PK, P2MS, P2RPH, OpReturn } = casts
```

### P2PKH - Pay to Public Key Hash

This is by far the most common transaction type in Bitcoin land. It locks satoshis to the hash of a public key (an address). The satoshis can be unlocked by signing with the corresponding private key.

```js
import { foregeTx, getUTXO, casts } from 'txforge'
import nimble from '@runonbitcoin/nimble'

const { P2PKH } = casts

const privkey = nimble.PrivateKey.fromStr(wif)
const address = privkey.toAddress()

const tx1 = forgeTx({
  inputs: [...],
  outputs: [
    P2PKH.lock(10000, { address })
  ]
})

const utxo = getUTXO(tx1, 0)

const tx2 = forgeTx({
  inputs: [
    P2PKH.unlock(utxo, { privkey })
  ],
  outputs: [...]
})
```

### P2PK - Pay to Public Key

P2PK scripts are simpler and smaller than their P2PKH cousins, but seen far less frequently. It locks satoshis to a public key. The satoshis can be unlocked by signing with the corresponding private key.

```js
import { foregeTx, casts } from 'txforge'
import nimble from '@runonbitcoin/nimble'

const { P2PK } = casts

const privkey = nimble.PrivateKey.fromStr(wif)
const pubkey = privkey.toPublicKey()

const tx1 = forgeTx({
  inputs: [...],
  outputs: [
    P2PK.lock(10000, { pubkey })
  ]
})

const utxo = getUTXO(tx1, 0)

const tx2 = forgeTx({
  inputs: [
    P2PK.unlock(utxo, { privkey })
  ],
  outputs: [...]
})
```

### P2MS - Pay to Multi Sig

P2MS scripts allow for satoshis to be locked to a threhold of a number of public keys. The satoshis can be unlocked by signing with the freshold of corresponding private keys. For example, if the coin is locked 3 public keys with a threshold of 2, then it requires two valid signatures to spend the coin.

```js
import { foregeTx, casts } from 'txforge'
import nimble from '@runonbitcoin/nimble'

const { P2MS } = casts

const privkeys = [pk1, pk2, pk3]
const pubkeys = privkeys.map(pk => pk.toPublicKey())

const tx1 = forgeTx({
  inputs: [...],
  outputs: [
    P2PK.lock(10000, { pubkeys, threshold: 2 })
  ]
})

const utxo = getUTXO(tx1, 0)

const tx2 = forgeTx({
  inputs: [
    P2PK.unlock(utxo, { privkeys.slice(0, 2) })
  ],
  outputs: [...]
})
```

### P2RPH - Pay to R-Puzzle Hash

TODO