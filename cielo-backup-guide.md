# Back up your Cielo tracked-wallet CSV before Jan 20, 2027

Original guide: [https://svel.ratingplay.cc/cielo-backup-guide](https://svel.ratingplay.cc/cielo-backup-guide)

> Press dates: [Cointelegraph](https://cointelegraph.com/news/crypto-wallet-cielo-shut-down-months-after-trading-bot-acquisition) (Dec 23, 2026) and [DropsTab News](https://news.dropstab.com/latest/cielo-wallet-tracker-shutdown) both cite Cielo's Dec 23, 2026 X post stating tracking and trading phase out Dec 31, 2026 and the withdrawal/export deadline is Jan 20, 2027. Official Cielo app notice was not viewed directly (`app.cielo.finance` returned HTTP 429 on 2027-01-02; stopped without retrying).

## Safe backup checklist
1. Sign in to Cielo via your normal bookmark.
2. Export your tracked-wallet CSV and keep the original untouched. (Exact in-app menu/button labels are unconfirmed.)
3. Never upload private keys, recovery phrases, or trading-wallet exports anywhere.

## Local CSV cleanup (no server upload)
Use [Svel /cielo-import](https://svel.ratingplay.cc/cielo-import?src=gh-cielo-jan20) on a **copy** of your file (max 1 MB, up to 200 preview rows):
- Splits `0x` Hyperliquid and Base58 Solana addresses
- Flags unsupported rows (e.g., `.eth`, `.sol`)
- Deduplicates addresses case-insensitively
- Exports a clean `address,label` CSV

## Limitations
- **No Solana analysis** (Solana rows are preserved in the exported CSV only).
- **Unconfirmed Cielo CSV headers** (falls back to scanning cells for `0x` / Base58 addresses if headers differ).
- Modeled Hyperliquid copy-cost labels are estimates from past snapshots, not financial advice, return guarantees, or trader ratings.
