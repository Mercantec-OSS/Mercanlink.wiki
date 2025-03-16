# Teknisk Information

## Komponenter

- **DiscordBotService**: Håndterer Discord-integration
- **XPService**: Styrer XP-tildeling og -sporing
- **LevelSystem**: Beregner levels og XP-krav
- **UserService**: Håndterer brugerdata
- **CleanupJob**: Automatisk dataoprydning

## Datamodeller

- **User**: Brugerinformation, XP og level
- **UserDailyActivity**: Daglig aktivitetsstatistik

## Konfiguration

XP-systemet konfigureres via `xp-config.json`:

```json
{
  "ActivityRewards": { "Message": 10, "Reaction": 5, ... },
  "ActivityCooldowns": { "Message": 60, "Reaction": 30, ... },
  "DailyLimits": { "Message": 100, "Reaction": 50, ... },
  "BaseXP": 100,
  "LevelMultiplier": 1.5
}
```

## Optimering

- Aktivitetsdata aggregeres dagligt
- Automatisk oprydning af data ældre end 7 dage
- Cooldowns og grænser forhindrer misbrug