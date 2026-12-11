# RH wallets

- Updated JST: 2026-12-12T07:38:44.825219+09:00
- Watchlist wallets.jsonl: **3765**
- On-chain wallets_onchain.jsonl: **55813**
- New on-chain merges this run: **0** (touched existing: 0)
- Merge-to-watch: **False** (floor=500.0)
- Source: Robinhood Blockscout `https://robinhoodchain.blockscout.com/api/v2` (+ etherscan-compat if allowed)
- Notes: Blockscout /api etherscan-compat reachable; v2 /token-transfers → http=500 "Internal server error"; tokentx 0xcec185eb http=500; tokentx 0x5d3a1ff2 http=500; tokentx 0xf177d86a http=429; tokentx 0xce24439f http=429; tokentx 0x00000000 http=429; watch_merge=off (wallets_onchain only; set RH_ONCHAIN_MERGE_TO_WATCH=1 after vet)
