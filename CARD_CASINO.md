# 🃏 Card Casino Šamorín — cash game tracker

Reads [Card Casino's live cash-game list](https://www.cardcasino.sk/en/cashgames/) together with King's, about every 10 minutes. All times are **Czech time** (same as Poland and Slovakia). Back to [King's](README.md).

**Last check:** 2026-12-07 00:00 — ⚠️ error: Card Casino's site didn't answer — details in `debug/cardcasino_page.json`  
**Last 24 h:** 114 of 145 checks OK, longest gap 0 h 10 min · **Collecting since:** 2026-10-10 (7201 good checks)

## Tables running at 2026-12-06 23:50

```
NLH  €1/2     7/8 players
```
**NLH:** 7 players at 1 table

## Festivals and schedule

- No festivals listed for this room in `calendar.csv`.

No Omaha tournaments on the schedule in the next 14 days.

**Public holidays in the next 30 days** where most players come from (Slovakia, Austria, Hungary): Tue 8 Dec: Immaculate Conception (Austria) · Thu 24 Dec: Christmas Eve (Slovakia, Hungary) · Fri 25 Dec: Christmas Day (Slovakia, Austria, Hungary) · Sat 26 Dec: Second Day of Christmas (Slovakia, Hungary); Saint Stephen's Day (Austria) · Fri 1 Jan: Day of the Establishment of the Slovak Republic (Slovakia); New Year's Day (Austria, Hungary) · Wed 6 Jan: Epiphany (Three Kings' Day and Orthodox Christmas) (Slovakia); Epiphany (Austria).

## Busiest times so far

*Normal days only: 2018 checks during festivals, cash-game events or public holidays are compared separately in “Festivals, holidays and normal days” below.*

Day, hour and average seated players (only day-hour slots seen on at least 2 different dates).

- **NLH:** Sat 00:00 (21) · Fri 23:00 (20) · Sun 00:00 (19)
- **PLO:** Tue 02:00 (9) · Tue 00:00 (9) · Tue 01:00 (8)

## Average players by hour

Seated players at each game's tables. 0 = that game wasn't running.

### No-Limit Hold'em (NLH)

| Hour | Mon | Tue | Wed | Thu | Fri | Sat | Sun | All days |
|:--|--:|--:|--:|--:|--:|--:|--:|--:|
| 00:00 | 10 | 6 | 5 | 6 | 6 | 21 | 19 | 10 |
| 01:00 | 7 | 3 | 3 | 6 | 6 | 19 | 14 | 8 |
| 02:00 | 4 | 3 | 2 | 3 | 4 | 15 | 14 | 7 |
| 03:00 | 3 | 3 | 2 | 2 | 4 | 10 | 14 | 5 |
| 04:00 | 2 | 1 | 2 | 1 | 2 | 6 | 11 | 3 |
| 05:00 | 2 | 2 | 1 | 0 | 1 | 4 | 7 | 2 |
| 06:00 | 1 | 0 | 1 | 0 | 1 | 2 | 4 | 2 |
| 07:00 | 1 | 0 | 1 | 0 | 0 | 2 | 2 | 1 |
| 08:00 | 0 | 0 | 1 | 0 | 0 | 1 | 1 | 1 |
| 09:00 | 0 | 0 | 0 | 0 | 0 | 1 | 0 | 0 |
| 10:00 | 0 | 0 | 0 | 0 | 0 | 1 | 0 | 0 |
| 11:00 | 0 | 0 | 0 | 0 | 0 | 1 | 0 | 0 |
| 12:00 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 13:00 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 14:00 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 15:00 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 16:00 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 0 |
| 17:00 | 0 | 0 | 0 | 0 | 0 | 3 | 1 | 1 |
| 18:00 | 0 | 0 | 1 | 0 | 4 | 5 | 2 | 2 |
| 19:00 | 0 | 2 | 2 | 1 | 11 | 10 | 7 | 5 |
| 20:00 | 2 | 6 | 5 | 4 | 16 | 14 | 9 | 8 |
| 21:00 | 4 | 7 | 5 | 6 | 18 | 15 | 10 | 9 |
| 22:00 | 5 | 6 | 6 | 6 | 19 | 16 | 11 | 10 |
| 23:00 | 5 | 5 | 6 | 6 | 20 | 17 | 11 | 10 |

### Pot-Limit Omaha (PLO)

| Hour | Mon | Tue | Wed | Thu | Fri | Sat | Sun | All days |
|:--|--:|--:|--:|--:|--:|--:|--:|--:|
| 00:00 | 1 | 9 | 1 | 2 | 2 | 4 | 4 | 3 |
| 01:00 | 1 | 8 | 1 | 2 | 1 | 4 | 3 | 3 |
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
| 15:00 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 16:00 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 17:00 | 0 | 0 | 0 | 0 | 0 | 1 | 0 | 0 |
| 18:00 | 0 | 0 | 0 | 0 | 0 | 1 | 1 | 0 |
| 19:00 | 3 | 0 | 0 | 0 | 0 | 1 | 1 | 1 |
| 20:00 | 6 | 1 | 0 | 1 | 0 | 2 | 0 | 1 |
| 21:00 | 8 | 1 | 1 | 2 | 1 | 3 | 0 | 2 |
| 22:00 | 7 | 1 | 1 | 1 | 2 | 3 | 0 | 2 |
| 23:00 | 8 | 1 | 1 | 2 | 3 | 3 | 0 | 3 |

## How often each game was running, by hour (all days)

🟩 most of the time · 🟨 sometimes · 🟥 rarely

| Hour | NLH €1/2 | NLH €1/3 | NLH €2/5 | PLO €2/2 | PLO €5/5 | PLO €5/10 | PLO €10/10 | DCH €1/2 | Checks |
|:--|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| 00:00 | 🟨 67% | 🟥 18% | 🟥 5% | 🟥 15% | 🟥 19% | 🟥 2% | 🟥 6% | 🟥 2% | 204 |
| 01:00 | 🟨 54% | 🟥 16% | 🟥 3% | 🟥 15% | 🟥 17% | 🟥 2% | 🟥 5% | 🟥 3% | 207 |
| 02:00 | 🟨 45% | 🟥 14% | 🟥 2% | 🟥 14% | 🟥 17% | 🟥 3% | 🟥 5% | 🟥 3% | 220 |
| 03:00 | 🟨 42% | 🟥 14% | 🟥 3% | 🟥 10% | 🟥 15% | 🟥 3% | 🟥 4% | 🟥 2% | 212 |
| 04:00 | 🟨 32% | 🟥 12% | 🟥 1% | 🟥 8% | 🟥 12% | 🟥 2% | 🟥 5% | 🟥 2% | 209 |
| 05:00 | 🟥 20% | 🟥 10% | 🟥 2% | 🟥 5% | 🟥 10% | 🟥 3% | 🟥 2% | 🟥 2% | 220 |
| 06:00 | 🟥 10% | 🟥 9% | 🟥 3% | 🟥 0% | 🟥 8% | 🟥 3% | 🟥 2% | 🟥 3% | 215 |
| 07:00 | 🟥 5% | 🟥 8% | 🟥 0% | 🟥 0% | 🟥 8% | 🟥 3% | 🟥 2% | 🟥 2% | 212 |
| 08:00 | 🟥 3% | 🟥 6% | 🟥 0% | 🟥 0% | 🟥 8% | 🟥 3% | 🟥 3% | 🟥 3% | 218 |
| 09:00 | 🟥 1% | 🟥 3% | 🟥 0% | 🟥 0% | 🟥 5% | 🟥 0% | 🟥 3% | 🟥 2% | 226 |
| 10:00 | 🟥 0% | 🟥 2% | 🟥 0% | 🟥 0% | 🟥 5% | 🟥 0% | 🟥 0% | 🟥 2% | 214 |
| 11:00 | 🟥 0% | 🟥 2% | 🟥 0% | 🟥 0% | 🟥 4% | 🟥 0% | 🟥 0% | 🟥 3% | 222 |
| 12:00 | 🟥 0% | 🟥 0% | 🟥 0% | 🟥 0% | 🟥 2% | 🟥 0% | 🟥 0% | 🟥 3% | 216 |
| 13:00 | 🟥 0% | 🟥 0% | 🟥 0% | 🟥 0% | 🟥 2% | 🟥 0% | 🟥 0% | 🟥 1% | 211 |
| 14:00 | 🟥 0% | 🟥 0% | 🟥 0% | 🟥 0% | 🟥 2% | 🟥 0% | 🟥 0% | 🟥 2% | 223 |
| 15:00 | 🟥 0% | 🟥 0% | 🟥 0% | 🟥 2% | 🟥 1% | 🟥 0% | 🟥 0% | 🟥 2% | 209 |
| 16:00 | 🟥 0% | 🟥 2% | 🟥 0% | 🟥 0% | 🟥 3% | 🟥 0% | 🟥 0% | 🟥 2% | 219 |
| 17:00 | 🟥 5% | 🟥 7% | 🟥 0% | 🟥 4% | 🟥 2% | 🟥 0% | 🟥 0% | 🟥 3% | 223 |
| 18:00 | 🟥 16% | 🟥 10% | 🟥 0% | 🟥 4% | 🟥 0% | 🟥 0% | 🟥 0% | 🟥 2% | 220 |
| 19:00 | 🟨 37% | 🟥 14% | 🟥 0% | 🟥 6% | 🟥 6% | 🟥 0% | 🟥 2% | 🟥 0% | 218 |
| 20:00 | 🟨 64% | 🟥 16% | 🟥 0% | 🟥 10% | 🟥 12% | 🟥 0% | 🟥 2% | 🟥 0% | 221 |
| 21:00 | 🟨 72% | 🟥 16% | 🟥 3% | 🟥 9% | 🟥 17% | 🟥 3% | 🟥 2% | 🟥 0% | 217 |
| 22:00 | 🟨 72% | 🟥 15% | 🟥 5% | 🟥 8% | 🟥 19% | 🟥 2% | 🟥 3% | 🟥 2% | 219 |
| 23:00 | 🟨 70% | 🟥 14% | 🟥 5% | 🟥 11% | 🟥 19% | 🟥 3% | 🟥 2% | 🟥 3% | 208 |

## Festivals, holidays and normal days

Average seated players per check on each kind of day, in total and for NLH and Omaha games. “vs normal” compares every check with normal days at the same hour, so days that happened to be checked mostly in the evening don't look busier just because evenings are. Festival dates: `calendar.csv`; public holidays: those of the countries most players come from (Slovakia, Austria, Hungary).

| Days | Dates | Checks | Players | NLH | Omaha | vs normal, same hour |
|:--|:--|--:|--:|--:|--:|--:|
| Normal days | 12 Oct – 6 Dec (42 days) | 5183 | 4.7 | 3.4 | 1.1 | -0.0 |
| 💵 Cash game days: NLH/PLO/PLO5 from €10/20 | 10–11 Oct (2 days) | 240 | 11.9 | 6.2 | 5.7 | +7.7 |
| 🎪 Main Event week | 20–25 Oct (6 days) | 771 | 8.5 | 7.0 | 1.4 | +3.7 |
| 💵 Cash game days: NLH/PLO €5/5 | 26 Nov – 1 Dec (6 days) | 750 | 7.5 | 5.8 | 1.4 | +2.8 |
| 📅 Public holidays | 26 Oct – 1 Nov (2 days) | 257 | 5.9 | 4.2 | 1.7 | +1.2 |

## All games seen

| Game | Running in | Most often | Last seen |
|:--|--:|:--|:--|
| NLH €1/2 | 23% of checks | Fri around 20:00 | 2026-12-06 23:50 |
| NLH €1/3 | 13% of checks | Sun around 02:00 | 2026-11-23 08:20 |
| NLH €2/5 | 1% of checks | Thu around 23:00 | 2026-11-21 01:10 |
| NLH €5/5 | 4% of checks | Thu around 21:00 | 2026-12-01 06:30 |
| PLO €2/2 | 6% of checks | Sun around 01:00 | 2026-11-29 05:00 |
| PLO €5/5 | 9% of checks | Mon around 21:00 | 2026-11-30 22:40 |
| PLO €5/10 | 1% of checks | Tue around 02:00 | 2026-12-01 04:00 |
| PLO €10/10 | 4% of checks | Sat around 03:00 | 2026-11-30 22:40 |
| PLO €10/25 | 0% of checks | Mon around 23:00 | 2026-12-01 01:40 |
| PLO €100/100 | 1% of checks | Sat around 14:00 | 2026-10-10 20:40 |
| PLO €100/200 | 1% of checks | Sat around 21:00 | 2026-10-11 05:10 |
| DCH €1/2 | 1% of checks | Wed around 06:00 | 2026-10-14 18:30 |
| DCH €2/2 | 1% of checks | Sat around 00:00 | 2026-11-28 04:00 |
| DCH €5/5 | 0% of checks | Mon around 01:00 | 2026-11-30 01:20 |

---
Raw data: `data/cardcasino` (one CSV file per month). Card Casino lists seated players per table; it doesn't show waiting lists.
