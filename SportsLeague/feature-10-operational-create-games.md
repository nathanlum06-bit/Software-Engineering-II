**Feature ID:** 10
**Branch pattern:** `feature-10-operational-create-games`  
**Status:** Draft  
**Created:** 2026-10-23
**Input:** Generate games for a season within a league associated with a sport.
**Related:** feature-1-maintain-sport, feature-2-maintain-league, feature-3-maintain-season, feature-4-maintain-team, feature-5-maintain-game, feature-6-maintain-player,

---

## Functional Requirements

- **FR-001:** The system MUST generate a schedule of games for a season using the SportID, LeagueID, SeasonID, StartDate, EndDate, participating TeamIDs, GamesPerDay, GameDays, and available LocationIDs. The system MUST assign each game a GameID, HomeTeamID, AwayTeamID, GameDate, and GameTime.
- **FR-002:** The system MUST only generate a schedule when the associated Sport, League, and Season are active.
- **FR-003:** Adding 
---

## Key Entities

---

## Initial Data Model

| Entity | Attribute | Type |
|---|---|---|
| Sport | SportID | INT |
| League | LeagueID | INT |
| Season | SeasonID | INT |
| Season | StartDate | DATE |
| Season | EndDate | DATE |
| Teams | TeamID | INT |
| Create Games | GamesPerDay | INT |
| Create Games | GameDays | VARCHAR(255) |
| Location | LocationID | INT |
| Game | GameID | INT |
| Game | HomeTeamID | INT |
| Game | AwayTeamID | INT |
| Game | GameDate | DATE |
| Game | GameTime | TIME |

## Assumptions

---

## Gherkin AC


