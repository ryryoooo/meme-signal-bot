# On-chain wallet collect summary

- JST: 2026-12-12T09:16:16.649413+09:00
- UTC: 2026-12-12T00:16:16.649413+00:00
- Keeper floors: Arc=0.01 RH_onchain=500.0

## Arc

- **ok**: True
- **mode**: inline
- **total**: 301
- **added**: 0
- **refreshed**: 0
- **transfers_scanned**: 0
- **accounts_scanned**: 0
- notes: arcscan /v1/chain failed http=530

- file wallets_quality.jsonl rows: **301**
- file wallets.jsonl rows: **301**

## Robinhood

- **ok**: True
- **watchlist_n**: 3765
- **onchain_n**: 55858
- **added**: 0
- **touched**: 0
- **merge_to_watch**: False
- **xfers_scanned**: 300
- **addrs_scanned**: 150
- **etherscan_xfers**: 419
- notes: Blockscout /api etherscan-compat reachable; tokentx 0xcec185eb http=500; tokentx 0x5d3a1ff2 http=500; tokentx 0x5fc5360d http=500; tokentx 0xf177d86a http=429; tokentx 0xce24439f http=429; tokentx 0x00000000 http=429; watch_merge=off (wallets_onchain only; set RH_ONCHAIN_MERGE_TO_WATCH=1 after vet)

- file wallets.jsonl rows: **3765**
- file wallets_onchain.jsonl rows: **55858**

## Credit policy

- No Nansen Super / FOMO / paid refresh in this job
- Arc GMGN skipped when `--skip-gmgn` (default for scheduled runs)
- Kick via GitHub Actions + free cron-job.org dispatch

