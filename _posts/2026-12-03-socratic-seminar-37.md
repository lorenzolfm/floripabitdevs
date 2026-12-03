---
layout: post
type: socratic
title: "Seminário Socrático #37"
meetup: https://app.evento.so/e/evt_dqrHFwuc4oNPgujH
---

## Avisos

- Entrem no grupo do Whatsapp [Floripa Bitdevs](https://chat.whatsapp.com/FCQNp71ayTv4U1LNDDowXh)!
- Entrem no [discord da Vinteum](https://discord.gg/wfXJ5ySb)
- Os meetups nunca são gravados. Queremos todos a vontade para participar e discutir os assuntos programados, de forma anônima se assim o desejarem.

## Agradecimentos

- Agradecemos à Vinteum pelo local, comidas e bebidas.

## Cronograma

### Aquecimento

* [Hashpool: guess the next block hash over Lightning, closest guess takes the pot](https://hashpool.lorenzo.sh)
* [Binance warns of worse_query, an iOS bug that lets malicious apps read other apps' files, seed phrases included](https://x.com/binance/status/2120093246399430770)
* [Block: the state of bitcoin payments on Square, 72.3% from food and drink, median payment ~$13](https://block.xyz/bitcoin/payments-report)
* [Testnet5 is live: genesis committed to mainnet block 975,744, enforces BIP54 from block 1](https://groups.google.com/g/bitcoindev/c/DmFiHeo-xRw/m/YI3cpl5vAQAJ)

### Quantum

* NSA urges immediate move to post-quantum crypto for national security systems: [The Hacker News](https://thehackernews.com/2026/12/nsa-urges-immediate-post-quantum.html), [The Quantum Insider](https://thequantuminsider.com/2026/12/02/nsa-faster-post-quantum-cryptography-migration/), [what it means for bitcoin](https://finance.yahoo.com/markets/crypto/articles/nsa-encryption-warning-means-bitcoin-123906891.html)
* What to do with unmigrated coins, alternatives to burning: [QSAVE escrows them (five draft BIPs)](https://groups.google.com/g/bitcoindev/c/5G38b3JL9fA), [proof-of-decay lets them lose value over time](https://delvingbitcoin.org/t/a-novel-post-quantum-approach-proof-of-decay-cryptographic-half-life-for-unmigrated-dormant-utxos/2970)

### Bitcoin

* CISA BIPs merged: [BIP458 half-aggregation](https://github.com/bitcoin/bips/blob/master/bip-0458.mediawiki), [BIP459 DahLIAS full aggregation](https://github.com/bitcoin/bips/blob/master/bip-0459.mediawiki), [BIP460 CISA for witness v2 keypath spends](https://github.com/bitcoin/bips/blob/master/bip-0460.mediawiki)
* [BIP54 consensus cleanup: state of the proposal, activation maybe in H2 2027](https://groups.google.com/g/bitcoindev/c/TBBakeBK8_E)
* [Great Script Restoration update: five proposals forming tapleaf 0xc2](https://insider.btcpp.dev/p/cisas-bips-have-been-merged-last)

### Mining

* Stratum v2 adoption: MARA mines its first SV2 block, Foundry starts testing, [sv2blocks.com](https://sv2blocks.com) tracks it
* [13 EH/s hijacked from Luxor and redirected to Ocean](https://insider.btcpp.dev/p/a-new-testnet-last-week-in-bitcoin)

### Segurança

* Bitcoin Core disclosures: [orphan inv stall DoS (fixed in 30.5, 31.3, 32.1)](https://bitcoincore.org/en/2026/11/20/disclose-orphan-inv-stall/), [TRUC eviction halts block templates](https://bitcoincore.org/en/2026/11/10/disclose-cve-2025-62861/), [inbound Tor gets -whitelist permissions](https://bitcoincore.org/en/2026/11/10/disclose-cve-2025-62860/), [compact block stall via witness malleation](https://bitcoincore.org/en/2026/11/10/disclose-cve-2025-62859/)
* [Fake Electrum servers serving fake transactions to trick users into RBF](https://insider.btcpp.dev/p/fake-electrum-servers-last-week-in)
* Lightning implementations: [CLN DoS via two v1 channels with the same channel_id](https://delvingbitcoin.org/t/disclosure-dos-vulnerability-fixed-in-core-lightning-v26-06-8/3072), [Eclair memory exhaustion via batch_size = 0](https://delvingbitcoin.org/t/disclosure-memory-exhaustion-dos-in-eclair-0-14-0/3057), [LND disables MPTCP over a Linux kernel RCE](https://github.com/lightningnetwork/lnd/pull/11456)

### Privacy

* Privacy in wallets: [Bull Bitcoin makes payjoin the default for exchange orders](https://www.bullbitcoin.com/blog/payjoin-trading); silent payments spreading to [Bull Bitcoin Mobile](https://github.com/SatoshiPortal/bullbitcoin-mobile/releases/tag/v6.14.0), [Breez SDK](https://github.com/breez/spark-sdk/releases/tag/0.28.0), [Electrum scanner](https://delvingbitcoin.org/t/silent-payments-for-electrum/3078)
