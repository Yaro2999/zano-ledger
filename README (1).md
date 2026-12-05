# Zano Ledger

Turn your Zano wallet history into totals, monthly reports and CSV files, entirely in your browser.

Zano hides amounts and counterparties from everyone except the wallet owner, so no block explorer or third-party service can rebuild your history for accounting or a tax return. Zano Ledger does it locally: nothing is uploaded, and the page cannot make network requests (see its Content Security Policy in `index.html`).

**Live page:** https://yaro2999.github.io/zano-ledger/

## What it does

- Loads history from **Zano Companion** (`REQUEST_ACCESS` with `general`, `balance` and `history`, then `GET_WALLET_DATA`) or from a pasted/dropped JSON file: either the Companion response or a wallet RPC `get_recent_txs_and_info3` result.
- Classifies every transaction (receive, send, swap, staking/mining reward, fee) and separates fees from amounts.
- Shows totals per asset and year, a month-by-month table and the full transaction list.
- **Balance check:** adds up the whole history and compares it with the wallet balance, so you know when history is incomplete. It also detects whether the wallet's outgoing amounts already include the fee.
- Exports a ledger CSV and a tax-tool style CSV (sent / received / fee columns). Text fields that start with a formula character are neutralised.
- English and Russian.

## Limits

- No fiat prices: the net-worth columns are empty. Tax value depends on prices at transaction time and on local rules.
- Not tax or accounting advice.
- Companion field names come from the official docs, which show placeholder values only. Check your first export against your wallet. Unconfirmed transactions are left out.

## Getting the JSON without Companion

With your own wallet running in RPC mode:

```
curl -s http://127.0.0.1:11211/json_rpc -d '{"jsonrpc":"2.0","id":0,"method":"get_recent_txs_and_info3","params":{"count":1000,"offset":0,"order":"FROM_END_TO_BEGIN","exclude_mining_txs":false,"exclude_unconfirmed":true,"update_provision_info":true}}'
```

The result contains no keys or seed, but it lists your transaction hashes and balances, so treat it as private. Never paste a seed phrase anywhere.

## Development

Single file, no build step, no dependencies. The core logic sits between the `CORE-START` and `CORE-END` markers and is covered by tests (random histories always reconcile with the balance, CSV escaping, both input formats, EN/RU parity).

Unofficial community tool, not affiliated with the Zano project. MIT license.
