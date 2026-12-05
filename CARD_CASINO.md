# 🃏 Card Casino Šamorín — cash game tracker

Reads [Card Casino's live cash-game list](https://www.cardcasino.sk/en/cashgames/) together with King's, about every 10 minutes. All times are **Czech time** (same as Poland and Slovakia). Back to [King's](README.md).

**Last check:** 2026-12-05 01:00 — ⚠️ error: Card Casino's site didn't answer — details in `debug/cardcasino_page.json`  
**Last 24 h:** 125 of 145 checks OK, longest gap 0 h 11 min · **Collecting since:** 2026-10-10 (6979 good checks)

## Tables running at 2026-12-05 00:40

```
NLH  €1/2     6/8 players
NLH  €1/2     5/8 players
```
**NLH:** 11 players at 2 tables

## Festivals and schedule

- No festivals listed for this room in `calendar.csv`.

No Omaha tournaments on the schedule in the next 14 days.

**Public holidays in the next 30 days** where most players come from (Slovakia, Austria, Hungary): Tue 8 Dec: Immaculate Conception (Austria) · Thu 24 Dec: Christmas Eve (Slovakia, Hungary) · Fri 25 Dec: Christmas Day (Slovakia, Austria, Hungary) · Sat 26 Dec: Second Day of Christmas (Slovakia, Hungary); Saint Stephen's Day (Austria) · Fri 1 Jan: Day of the Establishment of the Slovak Republic (Slovakia); New Year's Day (Austria, Hungary).

## Busiest times so far

*Normal days only: 2018 checks during festivals, cash-game events or public holidays are compared separately in “Festivals, holidays and normal days” below.*

Day, hour and average seated players (only day-hour slots seen on at least 2 different dates).

- **NLH:** Sat 01:00 (21) · Sun 00:00 (21) · Sat 00:00 (21)
- **PLO:** Tue 02:00 (9) · Tue 00:00 (9) · Tue 01:00 (8)

## Average players by hour

Seated players at each game's tables. 0 = that game wasn't running.

### No-Limit Hold'em (NLH)

| Hour | Mon | Tue | Wed | Thu | Fri | Sat | Sun | All days |
|:--|--:|--:|--:|--:|--:|--:|--:|--:|
| 00:00 | 10 | 6 | 5 | 6 | 6 | 21 | 21 | 10 |
| 01:00 | 7 | 3 | 3 | 6 | 6 | 21 | 15 | 8 |
| 02:00 | 4 | 3 | 2 | 3 | 4 | 16 | 16 | 6 |
| 03:00 | 3 | 3 | 2 | 2 | 4 | 11 | 15 | 5 |
| 04:00 | 2 | 1 | 2 | 1 | 2 | 6 | 12 | 3 |
| 05:00 | 2 | 2 | 1 | 0 | 1 | 5 | 7 | 2 |
| 06:00 | 1 | 0 | 1 | 0 | 1 | 3 | 5 | 2 |
| 07:00 | 1 | 0 | 1 | 0 | 0 | 2 | 2 | 1 |
| 08:00 | 0 | 0 | 1 | 0 | 0 | 1 | 2 | 1 |
| 09:00 | 0 | 0 | 0 | 0 | 0 | 1 | 1 | 0 |
| 10:00 | 0 | 0 | 0 | 0 | 0 | 1 | 0 | 0 |
| 11:00 | 0 | 0 | 0 | 0 | 0 | 1 | 0 | 0 |
| 12:00 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 13:00 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 14:00 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 15:00 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 16:00 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 0 |
| 17:00 | 0 | 0 | 0 | 0 | 0 | 4 | 2 | 1 |
| 18:00 | 0 | 0 | 1 | 0 | 4 | 6 | 2 | 2 |
| 19:00 | 0 | 2 | 2 | 1 | 11 | 11 | 8 | 5 |
| 20:00 | 2 | 6 | 5 | 4 | 16 | 15 | 11 | 8 |
| 21:00 | 4 | 7 | 5 | 6 | 18 | 16 | 11 | 9 |
| 22:00 | 5 | 6 | 6 | 6 | 19 | 16 | 12 | 10 |
| 23:00 | 5 | 5 | 6 | 6 | 20 | 18 | 12 | 10 |

### Pot-Limit Omaha (PLO)

| Hour | Mon | Tue | Wed | Thu | Fri | Sat | Sun | All days |
|:--|--:|--:|--:|--:|--:|--:|--:|--:|
| 00:00 | 1 | 9 | 1 | 2 | 2 | 4 | 5 | 3 |
| 01:00 | 1 | 8 | 1 | 2 | 1 | 5 | 4 | 3 |
| 02:00 | 1 | 9 | 1 | 1 | 1 | 4 | 2 | 3 |
| 03:00 | 1 | 8 | 0 | 1 | 1 | 4 | 0 | 2 |
| 04:00 | 1 | 6 | 0 | 1 | 0 | 3 | 0 | 2 |
| 05:00 | 1 | 5 | 0 | 0 | 0 | 2 | 0 | 1 |
| 06:00 | 1 | 4 | 0 | 0 | 0 | 0 | 0 | 1 |
| 07:00 | 1 | 4 | 0 | 0 | 0 | 0 | 0 | 1 |
| 08:00 | 1 | 4 | 0 | 0 | 0 | 0 | 0 | 1 |
| 09:00 | 1 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 10:00 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 11:00 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 12:00 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 13:00 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 14:00 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 15:00 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 0 |
| 16:00 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 17:00 | 0 | 0 | 0 | 0 | 0 | 1 | 0 | 0 |
| 18:00 | 0 | 0 | 0 | 0 | 0 | 1 | 1 | 0 |
| 19:00 | 3 | 0 | 0 | 0 | 0 | 2 | 1 | 1 |
| 20:00 | 6 | 1 | 0 | 1 | 0 | 2 | 1 | 2 |
| 21:00 | 8 | 1 | 1 | 2 | 1 | 3 | 0 | 2 |
| 22:00 | 7 | 1 | 1 | 1 | 2 | 3 | 0 | 2 |
| 23:00 | 8 | 1 | 1 | 2 | 3 | 4 | 0 | 3 |

## How often each game was running, by hour (all days)

🟩 most of the time · 🟨 sometimes · 🟥 rarely

| Hour | NLH €1/2 | NLH €1/3 | NLH €2/5 | PLO €2/2 | PLO €5/5 | PLO €5/10 | PLO €10/10 | DCH €1/2 | Checks |
|:--|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| 00:00 | 🟨 66% | 🟥 18% | 🟥 6% | 🟥 15% | 🟥 20% | 🟥 3% | 🟥 6% | 🟥 2% | 199 |
| 01:00 | 🟨 52% | 🟥 17% | 🟥 4% | 🟥 16% | 🟥 18% | 🟥 2% | 🟥 6% | 🟥 3% | 197 |
| 02:00 | 🟨 42% | 🟥 15% | 🟥 2% | 🟥 15% | 🟥 18% | 🟥 3% | 🟥 6% | 🟥 3% | 210 |
| 03:00 | 🟨 40% | 🟥 14% | 🟥 3% | 🟥 11% | 🟥 15% | 🟥 3% | 🟥 4% | 🟥 2% | 205 |
| 04:00 | 🟨 28% | 🟥 12% | 🟥 2% | 🟥 8% | 🟥 13% | 🟥 2% | 🟥 5% | 🟥 2% | 200 |
| 05:00 | 🟥 19% | 🟥 10% | 🟥 2% | 🟥 5% | 🟥 10% | 🟥 3% | 🟥 2% | 🟥 2% | 208 |
| 06:00 | 🟥 10% | 🟥 10% | 🟥 3% | 🟥 0% | 🟥 8% | 🟥 3% | 🟥 2% | 🟥 3% | 208 |
| 07:00 | 🟥 5% | 🟥 8% | 🟥 0% | 🟥 0% | 🟥 8% | 🟥 3% | 🟥 2% | 🟥 2% | 204 |
| 08:00 | 🟥 3% | 🟥 6% | 🟥 0% | 🟥 0% | 🟥 9% | 🟥 3% | 🟥 3% | 🟥 3% | 208 |
| 09:00 | 🟥 1% | 🟥 3% | 🟥 0% | 🟥 0% | 🟥 6% | 🟥 0% | 🟥 3% | 🟥 2% | 215 |
| 10:00 | 🟥 0% | 🟥 2% | 🟥 0% | 🟥 0% | 🟥 5% | 🟥 0% | 🟥 0% | 🟥 2% | 205 |
| 11:00 | 🟥 0% | 🟥 2% | 🟥 0% | 🟥 0% | 🟥 4% | 🟥 0% | 🟥 0% | 🟥 3% | 213 |
| 12:00 | 🟥 0% | 🟥 0% | 🟥 0% | 🟥 0% | 🟥 2% | 🟥 0% | 🟥 0% | 🟥 3% | 206 |
| 13:00 | 🟥 0% | 🟥 0% | 🟥 0% | 🟥 0% | 🟥 2% | 🟥 0% | 🟥 0% | 🟥 1% | 201 |
| 14:00 | 🟥 0% | 🟥 0% | 🟥 0% | 🟥 0% | 🟥 2% | 🟥 0% | 🟥 0% | 🟥 2% | 215 |
| 15:00 | 🟥 0% | 🟥 0% | 🟥 0% | 🟥 2% | 🟥 2% | 🟥 0% | 🟥 0% | 🟥 2% | 200 |
| 16:00 | 🟥 0% | 🟥 2% | 🟥 0% | 🟥 0% | 🟥 3% | 🟥 0% | 🟥 0% | 🟥 2% | 209 |
| 17:00 | 🟥 5% | 🟥 7% | 🟥 0% | 🟥 4% | 🟥 2% | 🟥 0% | 🟥 0% | 🟥 3% | 214 |
| 18:00 | 🟥 17% | 🟥 10% | 🟥 0% | 🟥 4% | 🟥 0% | 🟥 0% | 🟥 0% | 🟥 2% | 212 |
| 19:00 | 🟨 35% | 🟥 15% | 🟥 0% | 🟥 6% | 🟥 6% | 🟥 0% | 🟥 2% | 🟥 0% | 209 |
| 20:00 | 🟨 62% | 🟥 17% | 🟥 0% | 🟥 10% | 🟥 13% | 🟥 0% | 🟥 2% | 🟥 0% | 210 |
| 21:00 | 🟨 70% | 🟥 17% | 🟥 3% | 🟥 9% | 🟥 18% | 🟥 3% | 🟥 2% | 🟥 0% | 206 |
| 22:00 | 🟨 71% | 🟥 16% | 🟥 5% | 🟥 9% | 🟥 20% | 🟥 2% | 🟥 3% | 🟥 2% | 209 |
| 23:00 | 🟨 68% | 🟥 15% | 🟥 5% | 🟥 12% | 🟥 20% | 🟥 3% | 🟥 3% | 🟥 3% | 198 |

## Festivals, holidays and normal days

Average seated players per check on each kind of day, in total and for NLH and Omaha games. “vs normal” compares every check with normal days at the same hour, so days that happened to be checked mostly in the evening don't look busier just because evenings are. Festival dates: `calendar.csv`; public holidays: those of the countries most players come from (Slovakia, Austria, Hungary).

| Days | Dates | Checks | Players | NLH | Omaha | vs normal, same hour |
|:--|:--|--:|--:|--:|--:|--:|
| Normal days | 12 Oct – 5 Dec (41 days) | 4961 | 4.7 | 3.4 | 1.1 | +0.0 |
| 💵 Cash game days: NLH/PLO/PLO5 from €10/20 | 10–11 Oct (2 days) | 240 | 11.9 | 6.2 | 5.7 | +7.6 |
| 🎪 Main Event week | 20–25 Oct (6 days) | 771 | 8.5 | 7.0 | 1.4 | +3.7 |
| 💵 Cash game days: NLH/PLO €5/5 | 26 Nov – 1 Dec (6 days) | 750 | 7.5 | 5.8 | 1.4 | +2.7 |
| 📅 Public holidays | 26 Oct – 1 Nov (2 days) | 257 | 5.9 | 4.2 | 1.7 | +1.2 |

## All games seen

| Game | Running in | Most often | Last seen |
|:--|--:|:--|:--|
| NLH €1/2 | 22% of checks | Fri around 20:00 | 2026-12-05 00:40 |
| NLH €1/3 | 14% of checks | Sun around 02:00 | 2026-11-23 08:20 |
| NLH €2/5 | 1% of checks | Thu around 23:00 | 2026-11-21 01:10 |
| NLH €5/5 | 4% of checks | Thu around 21:00 | 2026-12-01 06:30 |
| PLO €2/2 | 6% of checks | Sun around 01:00 | 2026-11-29 05:00 |
| PLO €5/5 | 9% of checks | Mon around 21:00 | 2026-11-30 22:40 |
| PLO €5/10 | 1% of checks | Tue around 02:00 | 2026-12-01 04:00 |
| PLO €10/10 | 4% of checks | Sat around 03:00 | 2026-11-30 22:40 |
| PLO €10/25 | 0% of checks | Mon around 23:00 | 2026-12-01 01:40 |
| PLO €100/100 | 1% of checks | Sat around 14:00 | 2026-10-10 20:40 |
| PLO €100/200 | 1% of checks | Sat around 21:00 | 2026-10-11 05:10 |
| DCH €1/2 | 2% of checks | Wed around 06:00 | 2026-10-14 18:30 |
| DCH €2/2 | 1% of checks | Sat around 00:00 | 2026-11-28 04:00 |
| DCH €5/5 | 0% of checks | Mon around 01:00 | 2026-11-30 01:20 |

---
Raw data: `data/cardcasino` (one CSV file per month). Card Casino lists seated players per table; it doesn't show waiting lists.
