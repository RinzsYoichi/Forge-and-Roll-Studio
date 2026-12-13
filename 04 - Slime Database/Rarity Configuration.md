# Rarity Configuration
Order: Common, Uncommon, Rare, Epic, Legendary, Mythic, Cosmic, Secret, Celestial, Divine, Omega, Spectral, Galaxy, Sovereign.

## Baseline weighting
Use these as starting weights in a global rarity table; biome tables can exclude tiers or shift weight upward as progression advances. Normalize weights to calculate odds.

| Rarity | Weight |
|---|---:|
| Common | 500000 |
| Uncommon | 250000 |
| Rare | 125000 |
| Epic | 65000 |
| Legendary | 30000 |
| Mythic | 15000 |
| Cosmic | 8000 |
| Secret | 4000 |
| Celestial | 2000 |
| Divine | 1000 |
| Omega | 500 |
| Spectral | 250 |
| Galaxy | 100 |
| Sovereign | 25 |

**Important:** these are initial tuning weights, not promises of final balance. Show `1 in X` using the exact normalized server probability after biome filters and modifiers. Never calculate displayed odds separately from the actual roll table.
