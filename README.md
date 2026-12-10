# Anime Pixel Legends Data Reference (UPD 3.2)

Open, machine-readable JSON datasets and quick Markdown tables for the Roblox idle RPG **Anime Pixel Legends** by FairsGames (`Place ID: 127888232241302`, `Universe ID: 10774764208`).

> Maintained in sync with the live browser guide and interactive filter at **[Anime Pixel Legends Tier List](https://animepixellegends.com/tier-list)** and **[Anime Pixel Legends Wiki](https://animepixellegends.com/)**.

## Included Datasets (`data/`)

| File | Contents | Last Verified |
|---|---|---|
| `data/tier-list.json` | 90 base heroes (`S`–`C`), 40 awakened forms, and 18 pets (`S`–`D`) with roles, elements, and skills | Dec 2026 (UPD 3.2) |
| `data/codes.json` | 7 active level-gated CCU codes + 15 archived expired codes | Dec 10, 2026 |
| `data/game-passes.json` | All 7 active Robux game passes (`1,243 R$` total) + off-sale `Hatch All` note | Dec 10, 2026 |

---

## Active Codes & Level Gates (Verified Dec 10, 2026)

Many players think newer CCU codes are expired when they actually have a **player level requirement**. Redeem inside Roblox via **More (left sidebar) → Rewards → Codes**:

| Code | Gems | Ore | Crest Tokens | Level Requirement |
|---|---:|---:|---:|---|
| `310KCCU` | 450,000 | 100,000 | 1,500 | Lv. 55+ |
| `200KCCU` | 150,000 | 50,000 | 500 | Lv. 50+ |
| `150KCCU` | 300,000 | 50,000 | 500 | Lv. 50+ |
| `100KCCU` | 300,000 | 50,000 | 500 | Lv. 40+ |
| `50KCCU` | 200,000 | 50,000 | 500 | Lv. 30+ |
| `60KCCU` | 100,000 | 30,000 | 150 | Lv. 15+ |
| `40KCCU` | 100,000 | 20,000 | 400 | None listed |

- **Combined Total:** `1,600,000` Gems · `350,000` Ore · `4,050` Crest Tokens
- **Browser Checklist & Troubleshooting:** [Anime Pixel Legends Codes Tracker](https://animepixellegends.com/codes)

---

## Top S-Tier Heroes & Awakening Snapshot (UPD 3.2)

- **Divine:** `Soul King` (Ranged Light DPS — Team Time Stop + `+35%` Boss/Elite DMG)
- **Secret (4):** `Number One Hero`, `Final Moon Fang`, `Crimson Lioness`, `Absolute Despair`
- **Top Mythic / Legendary Anchors:** `Wind Spirit Mage` (`→ Spirit Saint`), `Pure-White Devil` (`→ Guardian Overseer`), `Phantom Knight` (`→ Thousand Blades Knight`), `White Hawk` (`→ Wing of Darkness`), `Stone World Scientist` (`→ Chief of the Kingdom of Science`)
- **Top A → S Awakenings:** `Masked Flame Swordswoman` → `Conqueror of Flames`, `Sorcerer King` → `Overlord of Death`, `Hero Hunter` → `Cosmic Fear Monster`, `Hairpin Healer` → `Rejection Princess`
- **Top S-Tier Pets:** `Wish Dragon` (Support), `Ten-Tails` (Attack)

Browse all 90 heroes, 40 awakened forms, and 18 pets with instant filters on the **[Anime Pixel Legends Tier List](https://animepixellegends.com/tier-list)** or compare Robux priorities in the **[Game Passes Breakdown](https://animepixellegends.com/game-passes)**.

---

## Quick Usage (Python)

```python
import json

with open("data/tier-list.json", "r", encoding="utf-8") as f:
    db = json.load(f)

s_tier = [h["n"] for h in db["heroes"] if h["t"] == "S"]
print("S-Tier Base Heroes:", s_tier)
```

## License & Disclaimer

- Data tables are licensed under the **MIT License** for community spreadsheets, Discord bots, and fan tools.
- *Unofficial independent fan resource for Anime Pixel Legends on Roblox. Not affiliated with FairsGames or Roblox Corporation. Contains zero Roblox scripts, exploits, or third-party automation.*
