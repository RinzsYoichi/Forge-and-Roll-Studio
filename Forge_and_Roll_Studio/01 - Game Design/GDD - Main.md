# Forge & Roll — Game Design Document
**Version:** 1.0  
**Status:** Baseline design. Values marked as balance defaults can be tuned after playtesting.

## 1. Vision
A Roblox simulator where players improve crates through forging, roll for collectible slimes, then escape a pursuing guard to secure their prize. Slimes generate Coins per Second (CPS) on a personal plot.

**Pillars:** satisfying progression, exciting reveals, meaningful risk, collectible variety, fair economy.

## 2. Core loop
Lobby → choose unlocked biome → find crate → Forge or Roll → guard chase → secure slime at Safe Zone → place slime on plot → earn Coins → upgrade → unlock next biome.

## 3. World
A blacksmith-themed lobby faces ten biome gates. Each biome has distinct terrain, lighting, crate appearance, guard styling, spawn points, and slime collection.

| # | Biome | Slime species |
|---:|---|---:|
| 1 | Greenlands | 5 |
| 2 | Desert | 6 |
| 3 | Frozen Peaks | 7 |
| 4 | Dark Forest | 8 |
| 5 | Volcanic | 9 |
| 6 | Crystal Cave | 10 |
| 7 | Toxic Swamp | 11 |
| 8 | Cyber Dimension | 12 |
| 9 | Void Realm | 13 |
| 10 | Celestial Realm | 14 |
| | **Total** | **95** |

**Unlock defaults:** biome 1 is free. Each later biome requires the previous biome's completion badge and a Coin fee. Starting fee: 1,000 Coins; each next gate costs 2.5× the previous fee. Tune after playtesting. Do not make later biomes accessible by client-side checks.

## 4. Crates and spawning
- Each biome has a configured maximum of active crates and approved spawn points.
- Spawn points must be reachable, above ground, and outside blocked/building areas.
- Crates respawn after being consumed or destroyed, after a configured delay.
- Each crate has a unique server ID, biome ID, Luck, status, and optional reservation.
- Default crate Luck starts at 1.0.
- Tapping a crate opens a focused interaction view and camera lock. Closing the view before an action releases the interaction.
- Server validates distance, crate status, ownership/reservation, and action cooldown.

## 5. Forge
- Player chooses Forge from the crate interaction UI.
- Each successful forge raises that crate's Luck by +0.25.
- Success chance starts at 70%; each successful forge reduces the next chance by 5 percentage points, down to a 35% floor.
- Failure destroys the crate and grants no reward.
- Hammer and skill upgrades may add up to +10 percentage points to forge chance; final chance is capped at 85%.
- All rolls and crate changes happen on the server. Values live in configuration.

## 6. Roll and reveal
- Server reserves the crate and generates the result using server-side weighted RNG.
- Result is fixed before the reveal animation begins.
- Reveal sequence: dark silhouette → odds (`1 in X`) → name and rarity → full slime reveal.
- Crate is consumed when the server confirms the roll transaction; animation completion is visual only. If a player disconnects, the already-created reward is safely delivered or queued once. This avoids reroll exploits.
- The displayed odds must match the actual configured probability.
- After a successful roll, the guard chase starts.

## 7. Rarity
Order from common to rarest:
1. Common
2. Uncommon
3. Rare
4. Epic
5. Legendary
6. Mythic
7. Cosmic
8. Secret
9. Celestial
10. Divine
11. Omega
12. Spectral
13. Galaxy
14. Sovereign

**Default roll weighting:** use a per-biome weighted table. Early biomes mainly use lower tiers; rare tiers unlock progressively. Sovereign is an ultra-rare global chase tier. Do not show a tier in a biome if its weight is zero. Exact weights are in `Rarity Configuration.md`.

## 8. Slimes, mutations and size
- 95 base species, unique models per biome.
- Detailed stud voxel or low-poly body, clean dark outline, expressive face.
- Idle animation: gentle bounce.
- Collection Book records first discovery; first discovery grants a small one-time Coin reward.
- Favorite and Lock protect a slime from accidental sale.
- Mutations: Shiny, Gold, Diamond, Rainbow; event mutations: Hacker, Void, Thunder.
- Size tiers: Normal, Large, Huge, Colossal, Titanic.
- Mutation and size are rolled independently after species selection, using configured probabilities.
- Size and mutation affect CPS; neither changes ownership rules.
- Two rarest species in each biome receive unique reveal sequences (20 total).

## 9. Guard and Safe Zone
- After Roll, a biome guard pursues the player carrying the unbanked slime.
- If the guard catches the player, apply a short knockback and drop the unbanked slime.
- The original player and other players may pick it up. A server-side atomic claim ensures only one player succeeds.
- Crossing the Safe Zone boundary banks the slime into the player's inventory.
- Dropped slime despawns after 90 seconds. If nobody picks it up, it returns to the original owner's pending reward mailbox; if the owner is unavailable, it is safely retained for their next join.
- Guard movement and hit checks are server-controlled and rate-limited.

## 10. Plot and slime placement
- Each player receives one unoccupied plot on join; no plot can have two owners.
- Plot is released on leave; slime placement is saved to the owner's data.
- Starting capacity: 6. Maximum: 20. Each upgrade adds 2 slots; costs increase by 2× each upgrade.
- Plot uses a fenced enclosure, stud/voxel ground, and clear boundaries.
- Slimes bounce gently and generate CPS.
- Plot sign: profile image, player name, Like button, and CPS.
- Like actions are rate-limited and each player can like a plot once per cooldown window (24 hours).

## 11. CPS and economy
`CPS = BaseCPS × RarityMultiplier × MutationMultiplier × SizeMultiplier`

Biome progression is already reflected in each species' BaseCPS; do not apply a second biome multiplier.

**Default multipliers**
- Rarity: Common 1×, Uncommon 1.4×, Rare 2×, Epic 3×, Legendary 5×, Mythic 8×, Cosmic 13×, Secret 22×, Celestial 38×, Divine 65×, Omega 110×, Spectral 190×, Galaxy 330×, Sovereign 600×.
- Mutation: Shiny 1.5×, Gold 2×, Diamond 3×, Rainbow 4×, Hacker 5×, Void 6×, Thunder 4.5×.
- Size: Normal 1×, Large 1.25×, Huge 1.6×, Colossal 2.1×, Titanic 2.8×.

Coins are earned from placed slimes and offline earnings. Coins buy hammer upgrades, skill upgrades, plot slots, and biome access. Server validates all purchases and balances.

## 12. Offline earnings and selling
- Offline reward is calculated from saved CPS and last-save timestamp.
- Default cap: 4 hours. Reward = eligible saved CPS × elapsed capped seconds.
- Claim UI shows offline duration, amount, and Claim button. Reward is granted once by server transaction.
- Auto Sell is optional and OFF by default. If enabled, it only sells unlocked, non-favorite slimes that meet the player's selected filter.
- Manual Sell supports highest CPS and rarest-first sorting. Rare slime sale requires confirmation.

## 13. Progression
- Hammer upgrades improve Forge performance and have unique low-poly visuals.
- Skill Tree upgrades Luck, Forge chance, Coin income, and utility stats.
- All upgrades have max levels, clear costs, and server-side validation.
- No Rebirth system.

## 14. Weather and events
- Global server weather event begins every 30 minutes.
- Default event duration: 5 minutes.
- Countdown UI and environmental changes: lighting, particles, ambient audio.
- Event mutations may appear only while the matching event is active.
- Weather state and mutation eligibility are decided by the server.

## 15. Shops and UI
- Shop opens when player enters the blacksmith shop area; sells hammer upgrades.
- Sell area uses a slime-herder theme.
- Only two NPC styles: Noob and Bacon.
- Shop uses horizontal scrolling cards, hammer preview, price, Luck stats, and upgrade button.
- Core screens: HUD, Forge, Roll, Reveal, Inventory, Shop, Sell, Skill Tree, Collection Book, Bestiary, Weather, Offline Claim, Settings, Plot info, Leaderboards.
- Palette: Forge Black `#17191F`, Charcoal `#252A33`, Forge Orange `#F28A32`, Crystal Cyan `#39C9E8`, Metal White `#F4F5F7`, Muted Gray `#9299A5`.
- Mobile-first, large touch targets, readable text, uncluttered layout.

## 16. Leaderboards
1. Highest CPS
2. Rarest slime rolled
3. Longest play time

Rarest slime score uses rarity tier first, then mutation tier, then size tier, then acquisition timestamp as tie-break. Server records the result.

## 17. Security and reliability
- Server owns all money, inventory, roll outcomes, crate Luck, pickups, plot assignments, offline claims, sales, and upgrades.
- Validate every RemoteEvent: type, range, ownership, distance, cooldown, state, and affordability.
- Use transaction locks and unique IDs to prevent duplicate rewards.
- Admin grants require permission and create an audit record with actor, target, item, amount, timestamp, and reason.
- Never silently alter player economy.
- Trading is not part of v1.0.
- Use safe save retries and preserve data if a save fails.

## 18. Audio and polish
Use original or properly licensed Creator Store audio: lobby ambience, forge, swing/impact, success/failure, crate, roll, reveal, guard, safe zone, weather, UI, and slime idle.

## 19. Release requirements
- All core systems tested on mobile.
- No known duplication or free-currency exploit.
- Data persistence tested across rejoin.
- UI readable on small screens.
- Performance checked with multiple players, slimes, crates, and effects.
- All shipped features match this GDD or have a documented approved change.
