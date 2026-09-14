# Import performance

How long it takes to import **ChessBase Megabase** (about 11 million games) into an
LPDO database that already holds the free reference set, measured step by step on
two machines. Use it to plan an import, and to see which steps take the time.

## The test

- **Starting database:** about 7.19 million games from the free reference set
  (Ajedrez + TWIC + Lichess Broadcasts), as set up by the wizard: 7,191,995 on the
  laptop and 7,185,615 on the home server. That small difference is why some
  counts below differ slightly between the two machines.
- **Imported** with *+ Add games* into a collection called *Megabase*:
  - `MegaPGN.zip`, 11,146,340 games (3,038 skipped: Chess960 and fragments);
  - `Updates2025.pgn`, 344,655 games (1 skipped).
- **Version:** LPDO 0.16.1 on both machines (the same code as v0.17.0).

After an import LPDO prepares the database by itself (the same pass as
*Maintenance → Database → Prepare database*): it updates the FIDE list, fetches
missing FIDE IDs, normalises names, merges duplicate players, removes duplicate
games and indexes the new positions. All of those steps are timed below.

| | Laptop | Home server |
|---|---|---|
| CPU | Intel Core Ultra 7 165H (22 threads) | AMD Ryzen AI Max+ 395 (16 cores / 32 threads) |
| RAM available to Linux | 46 GiB | 31 GiB (128 GB shared memory: 96 GiB is reserved for the integrated graphics in the firmware) |
| Disk | WD_BLACK SN850X 1 TB (NVMe) | Samsung 990 PRO 2 TB (NVMe) |
| OS | Linux | Ubuntu 24.04 (Linux) |

LPDO's database engine sets its memory limit to 80% of the RAM Linux reports, so the
figure that counts is the one Linux can use, not the installed total.

## Timings

| Step | Result | Laptop | Home server |
|---|---|---|---|
| Import `MegaPGN.zip` | 11,146,340 games imported | 5m 25s | 4m 21s |
| Import `Updates2025.pgn` | 344,655 games imported | 1m 29s | 57s |
| Update FIDE player list | already current, nothing to do | 0s | 0s |
| Fetch missing FIDE IDs | about 7,300 players given a FIDE ID | 2s | 1s |
| Normalise player names | about 176,000 names normalised | 11s | 7s |
| Merge duplicate players | about 4,100–4,300 duplicate records merged | 15s | 10s |
| Remove duplicate games | about 4.81 million duplicates deleted | 1m 58s | 1m 39s |
| Build position index | about 11.07 million games indexed | 4m 55s | 3m 47s |
| **Total** | | **14m 15s** | **11m 02s** |
| Database file afterwards | about 13.87 million games | 30.2 GB | 30.7 GB |

## What the numbers show

- **The home server is about 1.3× faster overall**, and between 1.2× and 1.6×
  faster in every step.
- **Throughput:**

  | | Laptop | Home server |
  |---|---|---|
  | Importing `MegaPGN.zip` | about 34,000 games/s | about 42,700 games/s |
  | Indexing positions (excluding the step's setup) | about 42,500 games/s | about 53,200 games/s |

- **The two imports and the position index take over 80% of the time** on both
  machines. Everything else together (FIDE list, names, players, duplicates) takes
  under 2½ minutes.
- **More cores don't make it proportionally faster.** The home server has 32
  threads against the laptop's 22 but finishes only about 1.3× sooner. That fits how
  LPDO works: most of the work runs in the database engine, which LPDO runs with 4
  threads, so the speed of each core matters more than how many there are.

## What this means for you

- **Plan for 10–15 minutes** for a full Megabase import on a recent computer with an
  NVMe SSD. LPDO stays usable while it runs, and the activity panel shows each
  step's progress.
- **Plan for about 16 GB more disk space.** The home server's database file grew
  from 14.2 GB before the import to 30.7 GB after it, now holding 13.87 million
  games and 545 million indexed positions.
- **Millions of duplicates are expected.** Megabase overlaps heavily with the free
  reference set (TWIC and Lichess Broadcasts carry many of the same recent games), so
  removing millions of duplicates is normal. LPDO keeps one copy of each game and
  adds it to every collection it came from.
