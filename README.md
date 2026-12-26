# Gundam Card CSVs: Every Set Released in CSV Format

Clean, auto-updated CSV checklists for every Gundam Card Game set (**27 sets**, **1,858 cards**).

**Browse the full [Gundam Card Database](https://gundam.tradingcarddex.com/database)** with high-res card art, 3D card viewer, set statistics, and filters, completely free.

Maintained by **[Trading Card Dex](https://tradingcarddex.com)**: Trading Card Dex (TCD) is a free card database and collection app for 17+ trading card games.

---

## What's Inside

This repository contains CSV files for every Gundam Card Game set. Each set CSV includes four columns:

| Field | Description |
|---|---|
| `Name` | Card name |
| `Number` | Collector / serial number within the set |
| `Rarity` | Official card rarity |
| `URL` | Direct link to the card page on [Trading Card Dex](https://gundam.tradingcarddex.com/database) (images, text, variants & market prices) |

Updated automatically every week when new sets release.

---

## Quick Start

### Download a Single Set

```bash
curl -O "https://raw.githubusercontent.com/tradingcarddex/Gundam-Card-CSV/main/sets/Gundam-Edition-Beta.csv"
```

### Use in Google Sheets (No Coding Required)

Paste this formula into any cell to import a set directly into your spreadsheet:

```
=IMPORTDATA("https://raw.githubusercontent.com/tradingcarddex/Gundam-Card-CSV/main/sets/Gundam-Edition-Beta.csv")
```

### Use in Python

```python
import pandas as pd

df = pd.read_csv("https://raw.githubusercontent.com/tradingcarddex/Gundam-Card-CSV/main/sets/Gundam-Edition-Beta.csv")
print(df.head())
```

### Use in JavaScript

```javascript
const response = await fetch("https://raw.githubusercontent.com/tradingcarddex/Gundam-Card-CSV/main/sets/Gundam-Edition-Beta.csv");
const csv = await response.text();
```

---

## Who Uses This

- **Collectors** building personal checklists and tracking their collections
- **Content creators** referencing card data for articles, videos, and guides
- **Data enthusiasts** analyzing rarity distributions and set compositions

---

## About Trading Card Dex

Trading Card Dex (TCD) is a free card database and collection app for 17+ trading card games. The [Gundam Card Database](https://gundam.tradingcarddex.com/database) covers every Gundam Card Game set with high-res card art, 3D card viewer, rarity, market prices, and full-text search. Track live TCG prices and historical price charts on [Cardlytics](https://cardlytics.app).

### Connect

- 🌐 [Trading Card Dex](https://tradingcarddex.com)
- 🎴 [Gundam Card Database](https://gundam.tradingcarddex.com/database)
- 📈 [Cardlytics (TCG Prices & History)](https://cardlytics.app)
- 📊 [Live TCG Market Dashboard (Notion)](https://tradingcarddex.notion.site/Live-Trading-Card-Market-Dashboard-43aca9362910806ea169f8fbe1ac4956)
- 🤗 [Hugging Face Datasets (17 Games)](https://huggingface.co/tradingcarddex)
- 📉 [Kaggle Datasets](https://www.kaggle.com/tradingcarddex)
- 📌 [Pinterest](https://www.pinterest.com/tradingcarddex/)
- 𝕏 [Twitter / X](https://x.com/tradingcard_dex)
- 📘 [Facebook](https://www.facebook.com/tradingcarddex)
- ⚙️ [GitHub](https://github.com/tradingcarddex)
- ▶️ [YouTube](https://www.youtube.com/@tradingcarddex)
- 🔍 [Google](https://share.google/29KhJqD7Ubp6fCCMZ)
- 📄 [Scribd](https://www.scribd.com/user/949762294/Trading-Card-Dex)
- 🔖 [Substack](https://tradingcarddex.substack.com/)

---

# Gundam Card CSV Index

**Total: 27 sets (1,858 cards)**

## Sets

| Set Name | Cards | CSV File |
|---|---:|---|
| [Deck Build Box Freedom Ascension](https://gundam.tradingcarddex.com/sets/deck-build-box-freedom-ascension-card-list) | 48 | [`sets/Gundam-Deck-Build-Box-Freedom-Ascension.csv`](sets/Gundam-Deck-Build-Box-Freedom-Ascension.csv) |
| [Dual Impact](https://gundam.tradingcarddex.com/sets/dual-impact-card-list) | 187 | [`sets/Gundam-Dual-Impact.csv`](sets/Gundam-Dual-Impact.csv) |
| [Edition Beta](https://gundam.tradingcarddex.com/sets/edition-beta-card-list) | 83 | [`sets/Gundam-Edition-Beta.csv`](sets/Gundam-Edition-Beta.csv) |
| [Eternal Nexus](https://gundam.tradingcarddex.com/sets/eternal-nexus-card-list) | 109 | [`sets/Gundam-Eternal-Nexus.csv`](sets/Gundam-Eternal-Nexus.csv) |
| [Freedom Ascension](https://gundam.tradingcarddex.com/sets/freedom-ascension-card-list) | 197 | [`sets/Gundam-Freedom-Ascension.csv`](sets/Gundam-Freedom-Ascension.csv) |
| [Gundam Promotional Cards](https://gundam.tradingcarddex.com/sets/gundam-promotional-cards-card-list) | 24 | [`sets/Gundam-Gundam-Promotional-Cards.csv`](sets/Gundam-Gundam-Promotional-Cards.csv) |
| [Newtype Rising](https://gundam.tradingcarddex.com/sets/newtype-rising-card-list) | 192 | [`sets/Gundam-Newtype-Rising.csv`](sets/Gundam-Newtype-Rising.csv) |
| [Phantom Aria](https://gundam.tradingcarddex.com/sets/phantom-aria-card-list) | 198 | [`sets/Gundam-Phantom-Aria.csv`](sets/Gundam-Phantom-Aria.csv) |
| [Promotional EX Base Tokens](https://gundam.tradingcarddex.com/sets/promotional-ex-base-tokens-card-list) | 3 | [`sets/Gundam-Promotional-EX-Base-Tokens.csv`](sets/Gundam-Promotional-EX-Base-Tokens.csv) |
| [Promotional EX Resource Tokens](https://gundam.tradingcarddex.com/sets/promotional-ex-resource-tokens-card-list) | 2 | [`sets/Gundam-Promotional-EX-Resource-Tokens.csv`](sets/Gundam-Promotional-EX-Resource-Tokens.csv) |
| [Promotional Resource Tokens](https://gundam.tradingcarddex.com/sets/promotional-resource-tokens-card-list) | 15 | [`sets/Gundam-Promotional-Resource-Tokens.csv`](sets/Gundam-Promotional-Resource-Tokens.csv) |
| [Stardust Trails](https://gundam.tradingcarddex.com/sets/stardust-trails-card-list) | 138 | [`sets/Gundam-Stardust-Trails.csv`](sets/Gundam-Stardust-Trails.csv) |
| [Starter Deck 01: Heroic Beginnings](https://gundam.tradingcarddex.com/sets/starter-deck-01-heroic-beginnings-card-list) | 32 | [`sets/Gundam-Starter-Deck-01-Heroic-Beginnings.csv`](sets/Gundam-Starter-Deck-01-Heroic-Beginnings.csv) |
| [Starter Deck 02: Wings of Advance](https://gundam.tradingcarddex.com/sets/starter-deck-02-wings-of-advance-card-list) | 32 | [`sets/Gundam-Starter-Deck-02-Wings-of-Advance.csv`](sets/Gundam-Starter-Deck-02-Wings-of-Advance.csv) |
| [Starter Deck 03: Zeon's Rush](https://gundam.tradingcarddex.com/sets/starter-deck-03-zeon-s-rush-card-list) | 32 | [`sets/Gundam-Starter-Deck-03-Zeons-Rush.csv`](sets/Gundam-Starter-Deck-03-Zeons-Rush.csv) |
| [Starter Deck 04: SEED Strike](https://gundam.tradingcarddex.com/sets/starter-deck-04-seed-strike-card-list) | 32 | [`sets/Gundam-Starter-Deck-04-SEED-Strike.csv`](sets/Gundam-Starter-Deck-04-SEED-Strike.csv) |
| [Starter Deck 05: Iron Bloom](https://gundam.tradingcarddex.com/sets/starter-deck-05-iron-bloom-card-list) | 32 | [`sets/Gundam-Starter-Deck-05-Iron-Bloom.csv`](sets/Gundam-Starter-Deck-05-Iron-Bloom.csv) |
| [Starter Deck 06: Clan Unity](https://gundam.tradingcarddex.com/sets/starter-deck-06-clan-unity-card-list) | 95 | [`sets/Gundam-Starter-Deck-06-Clan-Unity.csv`](sets/Gundam-Starter-Deck-06-Clan-Unity.csv) |
| [Starter Deck 07: Celestial Drive](https://gundam.tradingcarddex.com/sets/starter-deck-07-celestial-drive-card-list) | 32 | [`sets/Gundam-Starter-Deck-07-Celestial-Drive.csv`](sets/Gundam-Starter-Deck-07-Celestial-Drive.csv) |
| [Starter Deck 08: Flash of Radiance](https://gundam.tradingcarddex.com/sets/starter-deck-08-flash-of-radiance-card-list) | 32 | [`sets/Gundam-Starter-Deck-08-Flash-of-Radiance.csv`](sets/Gundam-Starter-Deck-08-Flash-of-Radiance.csv) |
| [Starter Deck 09: Destiny Ignition](https://gundam.tradingcarddex.com/sets/starter-deck-09-destiny-ignition-card-list) | 39 | [`sets/Gundam-Starter-Deck-09-Destiny-Ignition.csv`](sets/Gundam-Starter-Deck-09-Destiny-Ignition.csv) |
| [Starter Deck 10: Generation Pulse](https://gundam.tradingcarddex.com/sets/starter-deck-10-generation-pulse-card-list) | 35 | [`sets/Gundam-Starter-Deck-10-Generation-Pulse.csv`](sets/Gundam-Starter-Deck-10-Generation-Pulse.csv) |
| [Starter Deck 11: Aquatic Assault](https://gundam.tradingcarddex.com/sets/starter-deck-11-aquatic-assault-card-list) | 33 | [`sets/Gundam-Starter-Deck-11-Aquatic-Assault.csv`](sets/Gundam-Starter-Deck-11-Aquatic-Assault.csv) |
| [Starter Deck 12: Raging Onslaught](https://gundam.tradingcarddex.com/sets/starter-deck-12-raging-onslaught-card-list) | 32 | [`sets/Gundam-Starter-Deck-12-Raging-Onslaught.csv`](sets/Gundam-Starter-Deck-12-Raging-Onslaught.csv) |
| [Starter Deck 13: Silent Barrage](https://gundam.tradingcarddex.com/sets/starter-deck-13-silent-barrage-card-list) | 33 | [`sets/Gundam-Starter-Deck-13-Silent-Barrage.csv`](sets/Gundam-Starter-Deck-13-Silent-Barrage.csv) |
| [Starter Deck 14: Heavy Dominion](https://gundam.tradingcarddex.com/sets/starter-deck-14-heavy-dominion-card-list) | 32 | [`sets/Gundam-Starter-Deck-14-Heavy-Dominion.csv`](sets/Gundam-Starter-Deck-14-Heavy-Dominion.csv) |
| [Steel Requiem](https://gundam.tradingcarddex.com/sets/steel-requiem-card-list) | 139 | [`sets/Gundam-Steel-Requiem.csv`](sets/Gundam-Steel-Requiem.csv) |

---

## License

Licensed under **[CC BY 4.0](LICENSE)** (Creative Commons Attribution 4.0 International).
Free to use in spreadsheets, apps, videos, and commercial projects with attribution to **[Trading Card Dex](https://tradingcarddex.com)**.
