# 02 — Game Design Document (GDD)

## Gameplay Loop

```
Design Room → List for Rent → Tenant Moves In → Collect Rent → Expand/Upgrade → Repeat
```

## Systems

### Room System
- Grid-based layout (e.g., 8x8 to 16x16 per room)
- Tile types: wall, floor, door, window, furniture
- Room stats: size, comfort, functionality, aesthetics
- Room types: studio, 1-bedroom, 2-bedroom, luxury

### Tenant System
- Tenant profiles: name, personality traits, job, budget
- Needs: comfort, space, amenities, quiet
- Happiness meter (0-100) affects rent payment and lease renewal
- Tenants may make upgrade requests or complain

### Economy System
- Income: monthly rent from tenants
- Expenses: maintenance, utilities, marketing, upgrades
- Currency: single currency (e.g., coins/gold)
- Progression gated by money and reputation

### UI System
- Main HUD: money, date, tenant count, reputation
- Room editor panel: tile palette, room stats
- Tenant info panel: profile, happiness, requests
- Building overview: floor selector, room list

## Art Style

See `03_ArtDirection.md` for full visual style guide.
