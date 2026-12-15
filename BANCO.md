# 🃏 Banco Casino Bratislava — cash game tracker

Checks [its website](https://bancocasino.sk/ba/en) together with King's, about every 10 minutes. All times are **Czech time** (same as Poland and Slovakia). Back to [King's](README.md).

**Last check:** 2026-12-15 20:00 — ⚠️ error: HTTPError: HTTP Error 429: Too Many Requests  
**Checks so far:** 9033 successful out of 9620 (since 2026-10-10)

## Tables running at 2026-12-15 19:50

```
NLH      €1/3     6 players
PLO 4/5  €2/2     8 players
```
**NLH:** 6 players at 1 table · **PLO 4/5:** 8 players at 1 table

*The whole list (Banco also shows its Košice casino; the numbers above are Bratislava only):* Bratislava: NLH €1/3 6 players (buy-in €100), PLO 4/5 €2/2 8 players (buy-in €100) Košice: NLH €1/2 4 players (buy-in €50)  
**Tournaments running:** 1 Supersatellite to EvBets ME (10x Ticket GTD): 14/43 players, level 9, blinds 1000/1500, buy-in €70, €3500 GTD 2 EvBets Live Main Event Day 1/A: 37/44 players, level 4, blinds 400/800, buy-in €350, €300000 GTD 3 EvBets PLO Championship (8-max): 2/2 players, starts at 21:00, buy-in €200

**Note:** Since 13 Oct the tracker reads Banco's cash list and its live tournaments straight from where its page gets them; before that, its page's scripts didn't run in the tracker's browser, so those checks show as errors.

## Festivals and schedule

- No festivals listed for this room in `calendar.csv`.

No Omaha tournaments on the schedule in the next 14 days.

**Public holidays in the next 30 days** where most players come from (Slovakia, Austria, Hungary): Thu 24 Dec: Christmas Eve (Slovakia, Hungary) · Fri 25 Dec: Christmas Day (Slovakia, Austria, Hungary) · Sat 26 Dec: Second Day of Christmas (Slovakia, Hungary); Saint Stephen's Day (Austria) · Fri 1 Jan: Day of the Establishment of the Slovak Republic (Slovakia); New Year's Day (Austria, Hungary) · Wed 6 Jan: Epiphany (Three Kings' Day and Orthodox Christmas) (Slovakia); Epiphany (Austria).

## Busiest times so far

*Normal days only: 3408 checks during festivals, cash-game events or public holidays are compared separately in “Festivals, holidays and normal days” below.*

Day, hour and average seated players (only day-hour slots seen on at least 2 different dates).

- **NLH:** Sun 02:00 (12) · Sun 00:00 (11) · Sun 01:00 (10)
- **PLO 4/5:** Tue 19:00 (6) · Mon 21:00 (6) · Wed 21:00 (6)

## Average players by hour

Seated players at each game's tables. 0 = that game wasn't running.

### No-Limit Hold'em (NLH)

| Hour | Mon | Tue | Wed | Thu | Fri | Sat | Sun | All days |
|:--|--:|--:|--:|--:|--:|--:|--:|--:|
| 00:00 | 3 | 7 | 5 | 6 | 3 | 6 | 11 | 6 |
| 01:00 | 3 | 8 | 4 | 8 | 3 | 9 | 10 | 6 |
| 02:00 | 1 | 6 | 3 | 7 | 2 | 9 | 12 | 6 |
| 03:00 | 1 | 4 | 3 | 5 | 1 | 8 | 10 | 5 |
| 04:00 | 2 | 3 | 1 | 4 | 0 | 6 | 9 | 3 |
| 05:00 | 1 | 0 | 1 | 3 | 0 | 5 | 7 | 2 |
| 06:00 | 1 | 0 | 1 | 2 | 0 | 3 | 6 | 2 |
| 07:00 | 1 | 0 | 1 | 1 | 0 | 2 | 5 | 1 |
| 08:00 | 0 | 0 | 0 | 0 | 0 | 0 | 4 | 1 |
| 09:00 | 0 | 0 | 0 | 0 | 0 | 0 | 2 | 0 |
| 10:00 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 11:00 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 12:00 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 13:00 | 0 | 3 | 0 | 0 | 0 | 0 | 0 | 1 |
| 14:00 | 1 | 4 | 1 | 1 | 0 | 0 | 0 | 1 |
| 15:00 | 1 | 2 | 1 | 0 | 0 | 0 | 0 | 1 |
| 16:00 | 1 | 2 | 1 | 0 | 1 | 1 | 0 | 1 |
| 17:00 | 3 | 2 | 2 | 1 | 2 | 0 | 0 | 1 |
| 18:00 | 4 | 2 | 3 | 1 | 2 | 0 | 1 | 2 |
| 19:00 | 5 | 2 | 2 | 2 | 4 | 1 | 2 | 2 |
| 20:00 | 5 | 2 | 2 | 2 | 3 | 3 | 3 | 3 |
| 21:00 | 6 | 2 | 3 | 2 | 4 | 4 | 5 | 4 |
| 22:00 | 8 | 4 | 4 | 3 | 4 | 4 | 5 | 5 |
| 23:00 | 9 | 4 | 5 | 1 | 5 | 6 | 5 | 5 |

### PLO 4/5

| Hour | Mon | Tue | Wed | Thu | Fri | Sat | Sun | All days |
|:--|--:|--:|--:|--:|--:|--:|--:|--:|
| 00:00 | 2 | 1 | 1 | 3 | 4 | 3 | 2 | 2 |
| 01:00 | 2 | 1 | 1 | 3 | 4 | 1 | 3 | 2 |
| 02:00 | 1 | 1 | 1 | 3 | 3 | 1 | 2 | 2 |
| 03:00 | 1 | 1 | 2 | 3 | 3 | 2 | 4 | 2 |
| 04:00 | 1 | 1 | 1 | 1 | 2 | 2 | 3 | 2 |
| 05:00 | 0 | 1 | 1 | 0 | 2 | 2 | 2 | 1 |
| 06:00 | 0 | 1 | 0 | 0 | 1 | 2 | 2 | 1 |
| 07:00 | 0 | 0 | 0 | 0 | 1 | 0 | 2 | 0 |
| 08:00 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 0 |
| 09:00 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 10:00 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 11:00 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 12:00 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 13:00 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 14:00 | 1 | 4 | 1 | 2 | 3 | 0 | 0 | 1 |
| 15:00 | 1 | 4 | 2 | 2 | 4 | 0 | 0 | 2 |
| 16:00 | 4 | 5 | 5 | 4 | 4 | 0 | 0 | 3 |
| 17:00 | 5 | 5 | 5 | 6 | 4 | 0 | 1 | 4 |
| 18:00 | 4 | 5 | 5 | 6 | 3 | 1 | 1 | 4 |
| 19:00 | 4 | 6 | 6 | 5 | 4 | 1 | 2 | 4 |
| 20:00 | 5 | 5 | 5 | 5 | 4 | 1 | 2 | 4 |
| 21:00 | 6 | 5 | 6 | 5 | 4 | 1 | 2 | 4 |
| 22:00 | 4 | 3 | 4 | 5 | 5 | 1 | 2 | 3 |
| 23:00 | 3 | 2 | 4 | 3 | 3 | 1 | 1 | 3 |

## How often each game was running, by hour (all days)

🟩 most of the time · 🟨 sometimes · 🟥 rarely

| Hour | NLH €1/3 | NLH €2/5 | PLO 4/5 €2/2 | PLO 5/6 €5/5 | PLO €25/50 | Dealer's Choice €2/2 | Checks |
|:--|--:|--:|--:|--:|--:|--:|--:|
| 00:00 | 🟨 58% | 🟥 5% | 🟨 33% | 🟥 0% | 🟥 3% | 🟥 12% | 232 |
| 01:00 | 🟨 61% | 🟥 5% | 🟨 31% | 🟥 0% | 🟥 3% | 🟥 10% | 233 |
| 02:00 | 🟨 57% | 🟥 3% | 🟨 30% | 🟥 0% | 🟥 3% | 🟥 9% | 238 |
| 03:00 | 🟨 50% | 🟥 3% | 🟨 37% | 🟥 0% | 🟥 3% | 🟥 7% | 235 |
| 04:00 | 🟨 43% | 🟥 3% | 🟨 32% | 🟥 0% | 🟥 3% | 🟥 3% | 231 |
| 05:00 | 🟨 33% | 🟥 3% | 🟥 22% | 🟥 0% | 🟥 3% | 🟥 2% | 233 |
| 06:00 | 🟨 25% | 🟥 4% | 🟥 14% | 🟥 0% | 🟥 3% | 🟥 0% | 232 |
| 07:00 | 🟥 18% | 🟥 5% | 🟥 9% | 🟥 0% | 🟥 2% | 🟥 0% | 233 |
| 08:00 | 🟥 9% | 🟥 0% | 🟥 3% | 🟥 0% | 🟥 0% | 🟥 0% | 234 |
| 09:00 | 🟥 4% | 🟥 0% | 🟥 0% | 🟥 0% | 🟥 0% | 🟥 0% | 232 |
| 10:00 | 🟥 0% | 🟥 0% | 🟥 0% | 🟥 0% | 🟥 0% | 🟥 0% | 232 |
| 11:00 | 🟥 1% | 🟥 0% | 🟥 1% | 🟥 0% | 🟥 0% | 🟥 0% | 232 |
| 12:00 | 🟥 3% | 🟥 0% | 🟥 3% | 🟥 0% | 🟥 0% | 🟥 0% | 240 |
| 13:00 | 🟥 3% | 🟥 0% | 🟥 3% | 🟥 0% | 🟥 0% | 🟥 0% | 239 |
| 14:00 | 🟥 14% | 🟥 0% | 🟨 30% | 🟥 0% | 🟥 0% | 🟥 6% | 238 |
| 15:00 | 🟥 14% | 🟥 0% | 🟨 31% | 🟥 0% | 🟥 0% | 🟥 13% | 237 |
| 16:00 | 🟥 17% | 🟥 0% | 🟨 46% | 🟥 0% | 🟥 0% | 🟥 16% | 239 |
| 17:00 | 🟥 23% | 🟥 0% | 🟨 54% | 🟥 0% | 🟥 0% | 🟥 18% | 234 |
| 18:00 | 🟨 29% | 🟥 0% | 🟨 53% | 🟥 0% | 🟥 0% | 🟥 19% | 239 |
| 19:00 | 🟨 33% | 🟥 0% | 🟨 57% | 🟥 0% | 🟥 0% | 🟥 18% | 236 |
| 20:00 | 🟨 38% | 🟥 0% | 🟨 55% | 🟥 0% | 🟥 3% | 🟥 18% | 231 |
| 21:00 | 🟨 49% | 🟥 3% | 🟨 56% | 🟥 0% | 🟥 3% | 🟥 21% | 234 |
| 22:00 | 🟨 54% | 🟥 3% | 🟨 51% | 🟥 0% | 🟥 3% | 🟥 17% | 230 |
| 23:00 | 🟨 55% | 🟥 3% | 🟨 40% | 🟥 1% | 🟥 3% | 🟥 16% | 231 |

## Festivals, holidays and normal days

Average seated players per check on each kind of day, in total and for NLH and Omaha games. “vs normal” compares every check with normal days at the same hour, so days that happened to be checked mostly in the evening don't look busier just because evenings are. Festival dates: `calendar.csv`; public holidays: those of the countries most players come from (Slovakia, Austria, Hungary).

| Days | Dates | Checks | Players | NLH | Omaha | vs normal, same hour |
|:--|:--|--:|--:|--:|--:|--:|
| Normal days | 13 Oct – 15 Dec (40 days) | 5625 | 4.9 | 2.4 | 2.0 | -0.0 |
| 🎪 PPC festival | 4–16 Nov (13 days) | 1846 | 16.1 | 12.0 | 4.0 | +11.1 |
| 🎪 Masters festival | 1–7 Dec (7 days) | 990 | 16.9 | 9.7 | 7.2 | +11.9 |
| 📅 Public holidays | 23 Oct – 8 Dec (4 days) | 572 | 4.2 | 2.1 | 1.9 | -0.7 |

## All games seen

| Game | Running in | Most often | Last seen |
|:--|--:|:--|:--|
| NLH €1/3 | 44% of checks | Sat around 02:00 | 2026-12-15 19:50 |
| NLH €2/5 | 3% of checks | Sat around 07:00 | 2026-11-11 18:10 |
| PLO €2/2 | 0% of checks | Thu around 02:00 | 2026-11-05 03:30 |
| PLO 4/5 €2/2 | 35% of checks | Tue around 19:00 | 2026-12-15 19:50 |
| PLO €2/5 | 0% of checks | Sun around 23:00 | 2026-11-09 03:30 |
| PLO 4/5 €5/5 | 2% of checks | Mon around 07:00 | 2026-12-04 09:00 |
| PLO 5/6 €5/5 | 2% of checks | Tue around 00:00 | 2026-12-06 14:30 |
| PLO 5/6 €10/10 | 0% of checks | Tue around 01:00 | 2026-12-06 08:10 |
| PLO €25/50 | 1% of checks | Thu around 20:00 | 2026-11-12 06:40 |
| Dealer's Choice €2/2 | 5% of checks | Sun around 17:00 | 2026-12-13 03:20 |

---
The numbers count Bratislava only (Banco's list also shows Košice, kept in words above). Banco shows no seat counts, so tables show players only.
Raw data: `data/banco` (one CSV file per month).
