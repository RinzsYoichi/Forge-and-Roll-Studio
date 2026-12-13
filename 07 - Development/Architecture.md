# Architecture
## Principles
- Server-authoritative gameplay.
- Modular Luau; separate server logic, client UI, shared configuration.
- Central configuration for balance.
- Validate every client request.
- Never trust client-supplied currency, rarity, reward, or ownership.

## Suggested service boundaries
- PlayerDataService
- CrateService
- ForgeService
- RollService
- GuardService
- InventoryService
- PlotService
- EconomyService
- UpgradeService
- WeatherService
- LeaderboardService

Do not create all services at once. Implement only what the current sprint needs.
