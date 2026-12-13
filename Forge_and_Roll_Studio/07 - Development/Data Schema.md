# Data Schema
Suggested player record:
- SchemaVersion
- Coins
- Inventory: secured slime records
- PlacedSlimes: plot slot → slime ID
- Upgrades: hammer level, skill levels, plot capacity
- Collection: discovered species IDs
- Favorites/Locks
- LastSaveTimestamp
- PlayTime
- PendingRewards

Each slime record: unique slime ID, species ID, rarity, mutation, size, base CPS snapshot or config key, acquisition timestamp, favorite, locked.

Use versioned migrations and safe defaults. Do not save temporary crate reservations as permanent inventory.
