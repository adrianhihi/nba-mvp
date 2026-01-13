# NBA Prediction System  
## Data Contract v1 (Phase 1 – Pre-game Baseline)

**Owner:** Engineering  
**Audience:** Data Engineering / ML Engineering / Research  
**Scope:** NBA 2005–06 Season (Phase 1 Baseline)

---

## 0. Purpose & Principles

This document defines the **authoritative data contract** for the NBA pre-game prediction system.

### Goals
- Prevent data leakage
- Eliminate ambiguity in dataset usage
- Enable reproducible ML training
- Provide a stable foundation for future real-time models

### Core Principles
1. Every dataset belongs to **exactly one layer**
2. **Per-game data > season aggregates**
3. All features must be **strictly available before game time**
4. Season-end aggregates are **forbidden** in Phase 1 training

---

## 1. System Data Layers

All datasets must belong to one of the following layers:

```
Layer 1: Game Labels        (What happened?)
Layer 2: Pre-game Features (What was known before?)
Layer 3: Derived ML Views  (What models train on?)
```

Any dataset crossing layers is considered a **data governance violation**.

---

## 2. Required CSV Files (Phase 1)

### Mandatory
1. games_2005_06.csv  
2. team_game_stats_2005_06.csv  
3. schedule_context_2005_06.csv  

### Recommended
4. team_lookup.csv  

---

## 3. games_2005_06.csv  
**Layer:** 1 – Game Labels  
**Granularity:** 1 row = 1 game  
**Primary Key:** game_id

### Purpose
- Defines training samples
- Provides labels (home_win)
- Acts as the temporal anchor (game_date)

### Schema

| field | type | required | description |
|---|---|---|---|
| game_id | string | yes | Unique ID |
| season | string | yes | "2005-06" |
| game_date | date | yes | YYYY-MM-DD |
| home_team_id | string | yes | Canonical team id |
| away_team_id | string | yes | Canonical team id |
| home_team_name | string | yes | Display only |
| away_team_name | string | yes | Display only |
| home_score | int | yes | Final score |
| away_score | int | yes | Final score |
| home_win | bool | yes | Label |
| is_playoff | bool | optional | Default false |

### Explicitly Forbidden
- Using this table as feature input
- Computing rolling stats from this table
- Joining season aggregates to this table

---

## 4. team_game_stats_2005_06.csv  
**Layer:** 2 – Pre-game Feature Source  
**Granularity:** 1 row = 1 team × 1 game  
**Primary Key:** (game_id, team_id)

### Schema

| field | type | required |
|---|---|---|
| game_id | string | yes |
| game_date | date | yes |
| season | string | yes |
| team_id | string | yes |
| team_name | string | optional |
| opponent_team_id | string | yes |
| is_home | bool | yes |
| points | int | yes |
| fgm | int | yes |
| fga | int | yes |
| fg3m | int | optional |
| fg3a | int | optional |
| ftm | int | optional |
| fta | int | optional |
| oreb | int | optional |
| dreb | int | optional |
| reb | int | yes |
| ast | int | yes |
| tov | int | yes |
| stl | int | optional |
| blk | int | optional |
| pf | int | optional |

---

## 5. schedule_context_2005_06.csv  
**Layer:** 2 – Pre-game Feature Source  
**Granularity:** 1 row = 1 team × 1 game  
**Primary Key:** (game_id, team_id)

### Schema

| field | type | required |
|---|---|---|
| game_id | string | yes |
| game_date | date | yes |
| season | string | yes |
| team_id | string | yes |
| opponent_team_id | string | yes |
| is_home | bool | yes |
| days_rest | int | yes |
| is_back_to_back | bool | yes |
| games_last_7d | int | yes |
| games_last_14d | int | optional |
| travel_km | float | optional |

---

## 6. team_lookup.csv  
**Layer:** Reference  
**Granularity:** 1 row = 1 team  
**Primary Key:** team_id

### Schema

| field | type | required |
|---|---|---|
| team_id | string | yes |
| team_name | string | yes |
| abbreviation | string | optional |
| city | string | optional |
| nickname | string | optional |
| active_from | int | optional |
| active_to | int | optional |

---

## 7. Forbidden Datasets (Phase 1)

The following datasets must not enter the ML training pipeline:

- team_stats_2005_06.csv (team × season aggregates)
- player_stats_2005_06.csv (player × season aggregates)
- Post-season summaries
- Betting odds or market prices

Using these datasets for training introduces **data leakage**.

---

## 8. ML Training View (Layer 3)

ML engineers will derive training views with:

- One row per game
- Features computed as-of game_date - 1
- Home-away differential representation

---

## 9. Ownership & Enforcement

- Engineering owns schema, time alignment, and data correctness
- ML Engineering owns feature engineering and models
- Any deviation requires explicit approval

---

## 10. Success Criteria

- No future information leakage
- ~65% baseline accuracy on 2005–06 season
- Clean extension to multi-season and real-time models
- No schema refactor required for Phase 2
