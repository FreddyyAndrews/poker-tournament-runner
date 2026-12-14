# Poker Tournament Runner

A platform for running No-Limit Texas Hold'em bot competitions. It takes in a folder of submitted bots, sandboxes them, plays them against each other over hundreds of thousands of hands in round robins and brackets, and shows the whole thing live in a web UI. It also gives AI agents what they need to build poker bots: a fixed-seed benchmark to tell whether a change helped, and an MCP endpoint so an LLM can take a seat at the table.

I built it for the poker bot hackathon I organized at the University of Ottawa in November 2026 ([how the tournament played out](#the-tournament-november-21-2026)), on top of the poker engine and sandbox from [Fullhouse Engine](https://github.com/mbatv/fullhouse-engine).

<p align="center"><img src="docs/images/live-table.gif" width="900" alt="A live six-bot table in the web UI, with standings and the hand log beside it"></p>

## The tournament: November 21, 2026

The runner's first real use was a one-day poker bot hackathon at the University of Ottawa, run with IEEE uOttawa and sponsored by Larus Technologies. More than 30 participants spent the day writing heads-up bots against a single `decide()` function, and Larus ran it as a hiring event, with several participants going on to job interviews. Everything below comes from that evening's match logs.

<p align="center"><img src="docs/images/hackathon-crowd.jpg" width="340" alt="Participants watching the live qualifier standings on the projector"></p>

### Intake

21 teams submitted a bot through a GitHub repo. At 6:46 pm `poker intake` cloned every repo, ran each bot through the validator and a 30-hand smoke test in the Docker sandbox, and accepted all 21 within seven minutes.

### Format

- **Qualifier:** every pair of bots played a duplicate pair of heads-up freezeouts (10,000 chips each, blinds rising every 20 hands), the second with the same cards and the seats swapped. One full round robin is 420 matches. The qualifier played as many complete round robins as fit in a 60-minute budget, which came to 16 cycles: 6,720 matches and 348,032 hands in 58 minutes. A pairing counted as a win for whoever was up on chips across its two legs.
- **Final:** the top four on points played a heads-up knockout bracket on the projector, with commentary from a professional poker player.

### The bots

| Place | Bot | Strategy | bb/100 |
|---|---|---|---|
| 1 | im_just_in_mech_eng | Preflop equity tables and push/fold ranges built offline, adjusted during the match by counters on the opponent's play | 71.0 |
| 2 | supersonic_maniac | Belief search: a Bayesian range over all 1,326 opponent hands from an action model fitted offline, with solver preflop charts | 93.9 |
| 3 | 404_chips_not_found | Calibrated preflop equities and push/fold, with counter-strategies for tight and limp-shoving opponents, and a 7-2 shove aimed at the side prize | 52.1 |
| 4 | redteamers007 | Equilibrium push/fold and a hand-class equity matrix, with an exploit layer driven by the opponent's measured frequencies | 41.9 |
| 5 | humble_raccoon | Monte Carlo equity against the opponent's modelled range, with exploit rules from VPIP, PFR and fold-to-bet stats | 42.1 |
| 6 | ohwow | Expected-value decisions from an opponent model, plus a bet-size tell that it flips once the opponent learns to exploit it | 42.3 |
| 7 | the_nuts | Nash push/fold charts and river equity, with an opponent tracker that reads shown-down hands and shoves | 26.6 |
| 8 | huff_and_even_more_puff | Tight-aggressive, scoring every action and bet size by EV against the opponent's estimated range | 16.5 |
| 9 | gocat | Cycles through six modes (exploit, pressure, value, bluff-catch, gear shift, GTO) and keeps whichever is winning | 45.7 |
| 10 | poker_all_in | A strategy table trained offline over a simplified betting abstraction, shifted toward the opponent's tendencies | 28.5 |
| 11 | all_in_stars | Two bots in one, switched per opponent: a 6.7-billion-iteration MCCFR blueprint with river solving, and a Monte Carlo exploiter | 7.4 |
| 12 | poker_master_ish | Starting-hand rankings and a 10bb push/fold chart, weighted by how the opponent has responded | 1.0 |
| 13 | pufferfish | Equity conditioned on the opponent's betting line, with a tuned shove-or-fold game | -6.4 |
| 14 | max | Opponent stats that narrow the opponent's range, and an EV test for bluff-raising postflop bets | -15.8 |
| 15 | 72_offsuit | Bayesian range narrowing from every bet size, with Monte Carlo equity and fold equity, played hyper-aggressively | -110.9 |
| 16 | chris_moneymaker | 54 lines: check when free, otherwise go all-in with more than 50% Monte Carlo equity and fold the rest | -73.1 |
| 17 | uo_monte | Monte Carlo runouts with stack-aware heuristic ranges and selective river value bets | -21.8 |
| 18 | mibot | Monte Carlo equity against pot odds with a safety margin, and a capped exploit layer | -73.2 |
| 19 | abdul | Hand tiers, push/fold tables and time-capped Monte Carlo equity with board analysis | -79.6 |
| 20 | gamepigeon | A preflop equity table and Monte Carlo equity, adjusted by the opponent's fold and all-in rates | -140.2 |
| 21 | pokerihardlyknowher | Monte Carlo equity and call EV, with a per-opponent bluff rate learned from showdowns | -141.1 |

Places are by qualifier points, so a bot can place above one with a higher bb/100.

### How the qualifier played out

The race for the final was close. The top four finished on 225, 222, 214 and 204 points, and humble_raccoon missed the last spot by 2.5 points. im_just_in_mech_eng topped the table, but supersonic_maniac won more chips per hand (93.9 bb/100 against 71.0) and edged it head to head.

<p align="center">
  <img src="docs/images/hackathon-qualifier-standings.png" width="49%" alt="Final qualifier standings, with points, win-draw-loss record, chips won and bb/100 for each bot">
  <img src="docs/images/hackathon-head-to-head.png" width="49%" alt="Head-to-head grid of every pairing's record across the 16 cycles">
</p>

Among the top six, the results weren't transitive (bb/100 for the row bot against the column bot):

| | im_just | supersonic | 404_chips | redteamers | humble_raccoon | ohwow |
|---|---|---|---|---|---|---|
| **im_just_in_mech_eng** | | -7.7 | +20.0 | +21.2 | +4.9 | +46.9 |
| **supersonic_maniac** | +7.7 | | +20.1 | +49.3 | +114.2 | +10.9 |
| **404_chips_not_found** | -20.0 | -20.1 | | +9.3 | +5.6 | +53.0 |
| **redteamers007** | -21.2 | -49.3 | -9.3 | | +2.6 | -12.7 |
| **humble_raccoon** | -4.9 | -114.2 | -5.6 | -2.6 | | +7.3 |
| **ohwow** | -46.9 | -10.9 | -53.0 | +12.7 | -7.3 | |

A few matchups stood out:

- **The simplest bot beat the runner-up.** chris_moneymaker, 54 lines of shove-or-fold, beat supersonic_maniac by 120 bb/100 and poker_all_in by 218 bb/100, and won more of its pairings against supersonic_maniac than it lost. It still finished 16th, losing heavily to most of the rest of the field.
- **Aggression has a price.** 72_offsuit three-bet 63% of the time when given the chance and bluffed 378 times per 1,000 hands, more than double any other bot. The top two took about 390 bb/100 off it.
- **supersonic_maniac had humble_raccoon's number:** +114 bb/100, and humble_raccoon didn't win any of their 16 pairings (6 draws, 10 losses).

<details>
<summary>Playing styles of all 21 bots, over the whole qualifier</summary>

| Bot | VPIP | PFR | 3-bet | Aggression | Showdowns won | Bluffs per 1,000 hands | Think time per decision |
|---|---|---|---|---|---|---|---|
| im_just_in_mech_eng | 65% | 45% | 8% | 2.9 | 56% | 71 | 2.1 ms |
| supersonic_maniac | 73% | 39% | 11% | 4.2 | 58% | 174 | 6.0 ms |
| 404_chips_not_found | 67% | 47% | 10% | 2.5 | 57% | 83 | 1.3 ms |
| redteamers007 | 66% | 44% | 14% | 2.9 | 59% | 58 | 0.7 ms |
| humble_raccoon | 79% | 21% | 0% | 3.0 | 56% | 105 | 41.3 ms |
| ohwow | 73% | 46% | 9% | 3.6 | 54% | 142 | 5.7 ms |
| the_nuts | 55% | 41% | 11% | 9.0 | 61% | 105 | 8.2 ms |
| huff_and_even_more_puff | 58% | 34% | 12% | 5.1 | 60% | 100 | 30.5 ms |
| gocat | 73% | 58% | 34% | 4.3 | 55% | 56 | 19.0 ms |
| poker_all_in | 68% | 40% | 21% | 3.2 | 66% | 129 | 0.7 ms |
| all_in_stars | 70% | 41% | 16% | 1.6 | 48% | 7 | 9.7 ms |
| poker_master_ish | 78% | 43% | 9% | 0.9 | 66% | 10 | 22.2 ms |
| pufferfish | 62% | 26% | 3% | 1.5 | 55% | 0 | 1.0 ms |
| max | 63% | 37% | 5% | 2.3 | 63% | 92 | 12.6 ms |
| 72_offsuit | 85% | 60% | 63% | 6.9 | 37% | 378 | 53.9 ms |
| chris_moneymaker | 35% | 34% | 40% | 121 | 72% | 0 | 1.0 ms |
| uo_monte | 56% | 43% | 6% | 0.9 | 63% | 0 | 1.2 ms |
| mibot | 68% | 25% | 4% | 1.9 | 47% | 54 | 2.4 ms |
| abdul | 62% | 35% | 7% | 1.4 | 51% | 12 | 1.9 ms |
| gamepigeon | 75% | 39% | 14% | 1.2 | 46% | 0 | 5.9 ms |
| pokerihardlyknowher | 79% | 3% | 2% | 1.1 | 45% | 0 | 4.1 ms |

VPIP is the share of hands where the bot put chips in voluntarily, PFR the share where it raised preflop, and aggression is postflop bets and raises per call. A bluff is a bet or raise after the flop, with under 40% equity against a random hand, that wins the pot without a showdown.

</details>

### Side prizes and highlights

Prizes for the most entertaining play were mined from the logs and shown on a live scoreboard during the qualifier. supersonic_maniac was the biggest bluffer, all_in_stars won the lowest winning showdown with king-high, 404_chips_not_found won the most chips off 7-2, and 72_offsuit had the biggest comeback.

<p align="center">
  <img src="docs/images/hackathon-side-prizes.png" width="700" alt="Side prize leaderboards from the qualifier: biggest bluffer, lowest winning showdown and most won off 7-2">
</p>

- **Biggest comeback:** on the second hand of a match, 72_offsuit was down to 100 of the 20,000 chips in play against pufferfish, half a percent, and came back to win it.
- **Best hands:** of about 76,000 showdowns, at least 4 were won with a royal flush, 49 with a straight flush and 160 with quads.
- **Duplicate at work:** in one pairing, 72_offsuit made a king-high straight flush holding K♠ J♦, and in the second leg gamepigeon was dealt the same cards and made the same straight flush. That's the point of duplicate matches: each bot gets the other's luck.
- **Match lengths:** the longest match lasted 176 hands, and 119 ended on the very first hand with an all-in.

### The final

In the semifinals, im_just_in_mech_eng knocked out redteamers007 in 100 hands, and supersonic_maniac knocked out 404_chips_not_found in 72.

The final lasted one hand. supersonic_maniac raised preflop with J♦ 7♦ and im_just_in_mech_eng called with 8♥ 6♥. The flop came A♣ 9♦ 6♦, giving im_just_in_mech_eng a pair of sixes and supersonic_maniac a flush draw. supersonic_maniac bet the flop and the turn (7♣), and im_just_in_mech_eng called both. The 5♦ on the river completed both hands: a straight, five to nine, for im_just_in_mech_eng and a jack-high flush for supersonic_maniac. im_just_in_mech_eng bet 1,889, supersonic_maniac moved all in, im_just_in_mech_eng called, and the flush took all 20,000 chips. supersonic_maniac won the tournament.

## What I built on top of Fullhouse Engine

Fullhouse Engine provides the core game engine, the Docker sandbox, a validator and reference bots. I wrote 95 of the repo's 129 commits, adding about 8,000 lines of Python for the tournament system and server, a 4,300-line React and TypeScript UI, and 4,400 lines of tests.

- **Tournament formats:** single tables of 2 to 9 bots, duplicate heads-up matches, round robins, single-elimination brackets, multi-table freezeouts, a time-boxed qualifier that plays as many full round robins as fit in the time, and series that repeat any format with 95% confidence intervals on each bot's win rate.
- **Fair, checkable results:** duplicate matches replay the same cards with the seats swapped to cancel out the luck of the deal. Every match is seeded and logged, and `poker verify` replays any match or tournament through the engine to check the cards, chips and standings and catch any edit to the logs.
- **Server and live UI:** a FastAPI server runs every match as a background job and streams events live. The React UI shows live tables with animated chips, replays with a decision inspector, bracket trees, round robin grids, series results and the side prizes. Humans can play a seat in the browser.
- **Building bots with AI agents:** an MCP endpoint lets LLMs such as Claude Code start matches, claim seats and play bots, humans or each other. `poker bench` scores a bot against fixed seeds with 95% confidence intervals and keeps a history per code version. A gauntlet of frozen champion bots and a shared, rate-limited proxy to Slumbot and GTO Wizard give strong opponents. A Claude Code skill gives each agent its own git worktree to build a bot in.
- **Running a competition:** sandbox limits on CPU, memory, time and network for every bot, a validator and intake step for submissions, an agent skill that reviews submissions for rule-breaking the sandbox can't catch, and a starter kit for entrants published from the same core, with a fingerprint in every match log so what entrants tested against matches what the tournament ran.

<p align="center"><img src="docs/images/bracket.png" width="900" alt="An eight-bot bracket in the web UI, from quarter-finals to champion"></p>

---

# Documentation

## How it works

You write one file, `bot.py`, with one function:

```python
def decide(game_state: dict) -> dict:
    # your entire strategy goes here
    return {"action": "call"}
```

The engine calls `decide()` once per action. You get the full game state: your cards, community cards, pot size, stack sizes, betting history and position. You return one action.

---

## Getting started

Requires **Python 3.10**. `eval7` needs `longintrepr.h`, which was removed in 3.11+.

```bash
git clone git@github.com:FreddyyAndrews/poker-tournament-runner.git
cd poker-tournament-runner

python3.10 -m venv .venv && source .venv/bin/activate

# eval7 needs Cython<3 at build time and won't pick it up via build isolation.
# This also installs the `poker` command.
make install
brew install gitleaks   # used by the git hooks
make hooks          # install the git hooks: secrets, lint, whitespace

make test           # all tests
```

### Playing matches

`poker match` and `poker run` run on the poker server, so start one first in another terminal (`poker serve`, see [Web UI](#web-ui-and-live-viewing)). The CLI sends the match to it, follows along and prints the results; Ctrl+C cancels it on the server. To run in-process without a server (tests, CI, offline), add `--local`; those matches never show as live.

```bash
poker serve                                       # in another terminal
poker bots                                        # list bots in my_bots/ and bots/
poker match shark aggressor --hands 500           # heads-up, 500 hands at 50/100
poker match shark aggressor mathematician template --freezeout --blinds turbo -v
poker match my_bots/mybot shark --stack 20000 --blinds 100/200/25 --seed 7
poker match my_bots/mybot shark --cash --hands 1000   # every hand starts from the starting stack
poker verify data/runs/<match-id>                 # replay the log and check it
```

- **Server:** `--server URL` (or `$POKER_SERVER`) picks the server; the default is `http://127.0.0.1:8765`. Results go to that server's runs directory; `--out` only applies with `--local`.
- **Bots** are names from `my_bots/`, `bots/` or another git worktree's `my_bots/` (see [Building bots with an agent](#building-bots-with-an-agent)), or paths to a `bot.py`, a bot folder or a `bot.zip`. 2–9 per table. `mcp:Name` or `human:Name` adds a seat for an LLM or a person; the CLI prints its token.
- **Fixed mode** (default) plays `--hands` hands with stacks carrying over. **`--cash`** plays `--hands` hands with every hand starting from the starting stack (nobody busts; best for measuring bb/100). **`--freezeout`** plays until one bot has every chip, with blinds rising by hand count (`--max-hands` caps it).
- **`--blinds`** takes flat blinds `SB/BB[/ANTE]` or a structure: `turbo` (10 hands per level), `standard` (20) or `slow` (40). Structures scale with `--stack`.
- **Seats are fixed** for the whole match, and the button moves to the next occupied seat each hand.
- **Results** show each bot's place, final stack, chip delta, bb/100, hands played, think time, timeouts and errors. Add `--json` for machine-readable output.
- **Every match is logged** to `data/runs/<match-id>/`:
  - `events.jsonl` records every card, post, decision, award and elimination. Each decision includes what the bot saw, its reply, how it was applied, its think time, logs and `debug`. It is plain text while the match plays (so it can be followed live) and gzipped to `events.jsonl.gz` when it ends, about 20x smaller with nothing lost. Every `poker` command, the web UI and exports read either form; exports hold the plain log. `poker compress` gzips logs written before this (`--dry-run` to preview), and `POKER_COMPRESS_LOGS=0` keeps new logs plain.
  - `summary.json` holds the results.
- **`poker verify`** replays the log through the engine with the recorded seed and decisions, and checks that the cards, chips, awards and places all match. Any edit to the log is caught.
- **Seeds:** every match has one (generated if you don't pass `--seed`). The same seed and bots replay the same match: same cards, and each bot's `random`/`numpy.random` is seeded from it too.

### Tournaments and series

```bash
poker run configs/bracket.yaml                    # any format from a YAML config (see configs/)
poker run --format round_robin --bots shark aggressor mathematician ref_bot_2 --workers 4
poker run configs/mtt.yaml --blinds turbo --seed 3
poker run configs/bracket.yaml --runs 100 --workers 8   # a series: 100 brackets, aggregated
poker results <run-id>                            # show standings again
poker runs                                        # list recent matches, runs and series
poker verify <run-id>                             # check every match log and the standings
poker export <run-id> --bot shark                 # zip of results for one participant
```

| Format | What it plays | Defaults |
|---|---|---|
| `table` | One table of 2–9 bots. Heads-up is a table of 2; `duplicate: true` plays heads-up twice with the same cards and seats swapped | fixed, 100 hands, 50/100 |
| `bracket` | Single-elimination heads-up knockout. Seeding `random` or `given`; byes go to the top seeds. Losers in a round share a place (2nd, 3rd, 5th, ...) | freezeout, `standard` blinds |
| `round_robin` | Every pair plays heads-up. Points: win 1, draw 0.5; then chips won. Prints a head-to-head table | duplicate cash, 200 hands |
| `mtt` | Multi-table freezeout: random seating at tables of `table_size`, tables balanced and broken as players bust, down to a final table | freezeout, `standard` blinds, 6 per table |
| `qualifier` | Full duplicate round robins back to back, for as long as `time_budget_min` allows (or `max_cycles`). A cycle that has started always finishes and only complete cycles count. Ranked by points, then head-to-head, then bb/100; the top 4 qualify | duplicate pairs per pairing |

- **In parallel:** `--workers N` plays up to N matches at once (a series: N runs). `--workers max` plays every match the tournament allows at once: a round robin all together, a bracket a whole round at a time (the next round waits for it), every table of a multi-table, and for a series one run per CPU. With more matches than CPUs, slow bots may hit their time limit. Seeds don't depend on it, so the results are the same at any setting.
- **Settings:** `bots`, `names`, `mode` (`fixed`/`cash`/`freezeout`), `hands`, `starting_stack`, `blinds`, `time_limit_ms`, `seed`, `table_size`, `duplicate`, `seeding`, plus `runs`, `workers` and `docker`. Command-line flags override the config file.
- **Results** live in `data/runs/<run-id>/`: `run.json` holds the standings and every match, and `matches/<match-id>/` holds each match's log.
- **Series** (`--runs N`) play the same format N times with seeds derived from one series seed, and report each bot's wins, win rate with a 95% confidence interval, top-3 rate, average place, bb/100 and finish distribution.
- **`poker verify`** on a run or series checks every match log, then recomputes the standings (and series totals) from the logs and compares them with what was saved.
- **`poker export --bot NAME`** keeps everything public plus that bot's own private data (its hole cards, what it saw, its logs and `debug`). Other bots' hole cards appear only when they were shown down, and their decision details are removed.

### Playing GTO Wizard and Slumbot

```bash
poker proxy                                            # once, and leave it running (see below)
poker match my_bots/mybot slumbot --hands 1000        # heads-up against Slumbot (free, no key)
poker match my_bots/mybot gto_wizard --hands 500      # heads-up against GTO Wizard AI
poker match human:Me gto_wizard --hands 20 --pace 600  # or play one yourself in the browser
```

Two strong outside bots can be played through their own APIs, as `slumbot` or `gto_wizard` in place of the opponent (also on the **New** page and over MCP):

| | [Slumbot](https://slumbot.com) | [GTO Wizard AI](https://gtowizard.com/benchmark) |
|---|---|---|
| Access | Free public API, no key | API key in `.env` as `GTO_WIZARD_API_KEY=...` |
| Switched on by | `ALLOW_SLUMBOT_BENCHMARKING` (default on) | `ALLOW_GTO_WIZARD_BENCHMARKING=true` (default off) |
| Limits | A free service run by one person: at most 3 hands at once per match (default 2) | About 100,000 hands a month per key; up to 20 at once (default 5) |
| Luck-adjusted score | Baseline: your result minus what Slumbot won with your cards against itself | AIVAT |

**The outside-bot proxy.** Every call to either bot goes through `poker proxy`, a small local service on `127.0.0.1:8766`. Start it once and leave it running next to `poker serve`; matches against an outside bot refuse to start without it, and `poker proxy --status` shows how it's doing. It exists so that many bots, and the agents building them, can share the outside bots safely:

- **It is the only process that reads `.env`.** The API key and Slumbot account stay in the proxy, so the processes that play matches never see them.
- **It switches each bot on or off** from `ALLOW_SLUMBOT_BENCHMARKING` and `ALLOW_GTO_WIZARD_BENCHMARKING` in `.env`. It re-reads them on every request, so a change applies at once. These two switches are read from `.env` only, never from the environment.
- **It queues requests** first come, first served, under one cap on requests in flight across every process. Over the cap, matches just run slower.
- **It caps the hands per day** across every bot, and keeps the count in `data/external/proxy_usage.json` so it survives a restart.
- **It forwards only the calls a match makes.** Its own refusals say why.

| Setting in `.env` | Default | What it does |
|---|---|---|
| `ALLOW_SLUMBOT_BENCHMARKING` | `true` | Slumbot on or off |
| `ALLOW_GTO_WIZARD_BENCHMARKING` | `false` | GTO Wizard on or off |
| `SLUMBOT_PROXY_MAX_IN_FLIGHT` | 3 | Slumbot requests in flight at once, across everyone |
| `SLUMBOT_PROXY_DAILY_HANDS` | 20,000 | Slumbot hands per day, across everyone |
| `GTO_WIZARD_PROXY_MAX_IN_FLIGHT` | 20 | GTO Wizard requests in flight at once |
| `GTO_WIZARD_PROXY_DAILY_HANDS` | 5,000 | GTO Wizard hands per day, across everyone |
| `GTO_WIZARD_DAILY_HANDS_PER_BOT` | 5,000 | GTO Wizard hands per day for one bot |
| `ALLOW_JEV` | `true` | Jev, the model the jev bots ask, on or off |
| `JEV_API_KEY` | | Jev's key; the proxy adds it, bots never see it |
| `JEV_MAX_REQUESTS_PER_MINUTE` | 300 | Jev requests started per minute, across everyone; more wait their turn |
| `JEV_PRICE_PER_MTOK` | 0.04 | Dollars per million Jev input tokens, for the spend shown in the status |
| `JEV_OUTPUT_PRICE_PER_MTOK` | the input price | Dollars per million Jev output tokens, likewise |
| `JEV_MAX_REQUEST_BYTES` | 16,000 | Larger Jev requests are refused, about 4k tokens |
| `POKER_PROXY_URL` (environment) | `http://127.0.0.1:8766` | Where matches find the proxy |

**Jev through the proxy.** The jev bots call Jev at `http://127.0.0.1:8766/jev/v1/systemone` with only an `X-Poker-Bot: <name>` header. The proxy adds the key and paces requests to `JEV_MAX_REQUESTS_PER_MINUTE` across every bot: over that rate a request waits its turn, so bots run slower rather than being refused. A request whose bot gave up waiting is dropped, not sent. There is no spending cap in the proxy: Jev's own account limit stops spending, and its refusals reach the bot as they are. The proxy counts each reply's tokens per bot, and `poker proxy --status` shows the request rate and today's and the month's spend.

- **The game is fixed:** heads-up, 200bb stacks at 50/100, reset every hand (like `--cash`). `--freezeout`, `--blinds`, `--stack` and `--seed` are refused.
- **They deal**, on their own server: you see your cards, the board and the action, and theirs when the hand ends. The match is logged like any other (live view, replay, analysis), but there is no seed, so it can't be replayed or duplicated. `poker verify` checks only the chip accounting.
- **Judge by the luck-adjusted score, not chips.** Each hand's score is in the log (`hand_end.score`, with their cards in `hand_end.opp_hole`). The CLI prints luck-adjusted bb/100 with a 95% CI, and the standings show it as a column.
- **Speed:** about 1 s per hand one at a time. `--workers N` plays N hands at once. It falls back to 1 with `--pace` or a human/LLM seat. With several at once, `match_action_log` holds the hands already finished.
- **Slumbot account (optional):** set `SLUMBOT_USERNAME` and `SLUMBOT_PASSWORD` in `.env` to play under your slumbot.com account; otherwise sessions are anonymous. The proxy logs in for you.
- An LLM can play them too: `start_match(opponents=["slumbot"])` over MCP.

### Is my bot improving?

```bash
poker bench my_bots/mybot                 # vs every reference bot, 500 hands per seat
poker bench my_bots/mybot --opponents shark aggressor --hands 2000 --workers 4
```

`poker bench` plays a duplicate cash match against each opponent with **fixed seeds**, so every version of your bot faces exactly the same cards. It reports bb/100 per opponent with a 95% confidence interval, plus the average, and appends the result to `data/bench/<bot>.jsonl` with the bot's code hash, showing how the score changed since the last version. If the confidence intervals overlap, the change may just be noise: add hands.

**The champion gauntlet.** Once a bot beats the reference bots by hundreds of bb/100, they stop telling versions apart. Champions are frozen copies of the strongest bots, kept in `champions/` and played with `--gauntlet`:

```bash
poker champions                                  # list them
poker bench my_bots/mybot --gauntlet --workers 4  # play every champion
poker champions add my_bots/mybot --note "beat the gauntlet by 120 bb/100"
poker champions remove mybot_1a2b3c
```

A champion is an exact copy of the bot's folder, named `<bot>_<first 6 hex of its hash>`, so it keeps the hash its bench history uses. `champions/index.json` records where each came from. A champion must pass the validator, so bots that need the network, like the jev bots, can't be champions, and a gauntlet bench never spends outside credits. An identical copy of the bot being benched is left out. Each bench history entry records its `suite` (`reference`, `gauntlet` or `custom`), and results only compare with the same opponents and hands.

**Against Slumbot and GTO Wizard:** add them as opponents, e.g. `poker bench my_bots/mybot --opponents shark slumbot gto_wizard`. They deal on their own servers, so there are no fixed seeds: each plays 2 x `--hands` hands, scored by their luck-adjusted bb/100 (with raw chips alongside). Slumbot is free, so use it while iterating. Save GTO Wizard for a final check, because its quota is shared: it is off until you set `ALLOW_GTO_WIZARD_BENCHMARKING=true`, and each bot may play at most 5,000 hands a day against it (`GTO_WIZARD_DAILY_HANDS_PER_BOT` changes this). Every hand played against either is logged in `data/external/usage.jsonl`.

### Building bots with an agent

The repo ships a Claude Code skill, [`.claude/skills/build-poker-bot`](.claude/skills/build-poker-bot/SKILL.md), for agents that build bots. Start a chat, ask Claude Code to build a poker bot (say what kind), and keep talking to it as it works. You can run several at once, one bot per chat. The skill sets the agent up and points it to the tools, and the rest is a conversation:

- **Own worktree.** `setup.sh <name>` creates a git worktree `../poker-bot-<name>` on branch `bot/<name>` from `origin/main` and scaffolds `my_bots/<name>/` from the template. Each agent changes only its own bot folder.
- **Shared server and proxy.** `poker serve` and `poker proxy` run from the main checkout. Every agent's matches run on the server, so you can watch them all live, and agents can play each other's bots by name. Slumbot and Jev go through the proxy, which shares their limits between everyone.
- **Tools.** Matches and tournaments, `poker bench` against the reference bots, `--gauntlet` against the champions, Slumbot, and `analyze_match.py` for the hands a bot lost most. The skill lists them with what each measures.
- **Rules.** Its own folder only, no secrets, no GTO Wizard, one Slumbot bench at a time, and the commit hooks always on.
- **A pull request when you want one,** containing only `my_bots/<name>/`, with `pr_report.py`'s metrics and the commands behind each number.

After the PR is merged, remove the worktree with `git worktree remove ../poker-bot-<name>`.

### Web UI and live viewing

```bash
make web                                  # build the UI once (needs Node 18+)
poker serve --open                        # http://127.0.0.1:8765  (API docs at /docs)
poker match shark aggressor --pace 600    # runs on the server; open the watch link it prints
```

**New** starts anything from a form: pick a format (table, bracket, round robin, multi-table), add players (bots in other worktrees show their branch), choose how each match is played (freezeout, fixed hands or cash), the stack and blinds (presets with a level preview, or flat), and whether to watch it live (Live, Slow, Quick or Instant pace) or play it many times as a series. A summary shows exactly what will run and roughly how long a paced run takes. A single table opens straight into the live view; a tournament opens its run page, where **Now playing** links to the match being played.

**Run pages** show each tournament live as it plays, with **Verify** (replays every match log) and **Download** buttons:

- **Bracket:** the tree, round by round, with seeds, byes, chip counts and the champion; click a tie to watch it.
- **Round robin:** a head-to-head grid (result and chips won per pairing), plus standings so far.
- **Multi-table:** every table with its players, stacks, button and blinds, the chip leader and the elimination feed. **Watch** any table to follow it action by action.
- **Series:** win rate per bot with 95% confidence intervals, top-3 rate, average place, finishing places, and every run.

**Recent** lists every match, tournament and series. Open a match to watch it:

- **Table:** cards dealt, the acting bot outlined, showdowns with hand names and winners, and **chips**: each player's stack beside their seat, bets in front of them and the pot in the middle, drawn as columns of coloured chips (25 green, 100 black, 500 purple, 1k yellow, 5k orange, 25k blue, 100k pink, 1M white; a legend in the corner shows the values on the table right now, and hovering a pile gives its breakdown). Chips fly from a stack into a bet, from the bets into the pot, and from the pot to the winner, whose stack grows.
- **Realtime with history:** a running match shows **LIVE** and follows each action as it happens. Scrub, step or replay earlier hands at any time, then press **Go live** to jump back to now.
- **Controls:** play/pause, step, previous/next hand, a timeline with hand markers, speeds from 0.5x to 32x. Keys: Space, Left/Right, Shift+Left/Right, L.
- **Hand log** of the current hand, a **decision inspector** (what the bot saw, what it returned, how it was applied, think time, its logs and `debug`), a **stack chart** and live **standings**.
- **Cash games:** stacks reset every hand, so the UI also tracks each bot's running **net** (the sum of its hand results):
  - each seat shows its net next to its stack;
  - standings are ranked by net;
  - the chart tab becomes **Net**, plotting every bot's running total around zero.
- **Hole cards:** spectator view shows everyone's cards; "Hide hole cards" shows them only at showdown.

For UI development run `poker serve` and `cd web && npm run dev` (Vite on port 5173, proxying `/api`). `make web-test` runs the Playwright end-to-end tests, and `node web/scripts/screenshot.mjs <url> <out.png>` takes a screenshot of any page.

`poker serve` runs the API and the UI on this machine only, and it is the one place matches run: whether started from the UI, the API, an MCP client or the CLI (`poker match`, `poker run`), each runs as a background job on the server. Results land in its runs directory (`data/runs/` by default) and work with `verify`, `results` and `export`.

- **Live means running on the server right now.** Everything else shows how it ended: Complete, Stopped (cancelled), Error, or Didn't finish (no final result, e.g. the server stopped before it could save one). Matches run with `--local` play in the CLI's own process and are never shown as live.
- **Realtime:** a match started from the UI plays at a watchable pace (`pace_ms`, default 600 ms per action; deals and showdowns pause longer); from the CLI, add `--pace 600`. A bot's think time counts toward the pause, so pacing never cuts into a bot's time limit. Series always run at full speed.
- **Stopping the server** (Ctrl+C) cancels running jobs and waits for them to save their results, so nothing is left half-written; they show as Stopped. Ctrl+C on `poker match` / `poker run` cancels that one job.
- **Live stream:** `GET /api/matches/<key>/stream?from=N` streams a match's events (server-sent events) from event N as they're written. Join late and you catch up first; replays of finished matches use the same stream.
- **Jobs:** `POST /api/matches`, `POST /api/runs` (any format, `runs` > 1 for a series), `GET /api/jobs`, `POST /api/jobs/<id>/cancel`.
- **Results:** `GET /api/runs`, `/api/runs/<id>`, `/api/matches/<key>`, `/api/matches/<key>/events`, `/api/verify/<id>`, `/api/export/<id>?bot=NAME`.

### Playing against your bot: humans and LLMs

A seat can be played by **you** or by **an LLM over MCP** instead of a bot. Both use the same seat: when it's their turn the table waits (30 s for humans and 120 s for LLMs by default), and if time runs out they check or fold, logged as a timeout just like a bot.

- **In the browser:** on **New**, add **You** and some bots, then **Start and play**. The table stays live (no playback controls). On your turn a dock shows what you need (to call, pot, pot odds, your stack, a countdown) and three big actions: **Fold**, **Check / Call** and **Raise to** (sized with Min, 1/2 pot, 3/4 pot, Pot and All-in chips, a slider or a typed amount). Keys: **F** fold, **C** check/call, **R** type a raise, **Enter** raise, **A** all-in. After you act it confirms what you did. **Review hands** shows the playback controls to look back; **Back to the table** (or your next turn) returns to the live game. Opponents' cards stay face down until showdown. If you leave a game that is still running and come back (same browser), you get your seat back.
- **In the terminal:** `poker play shark aggressor --hands 20` (add `--freezeout`, `--blinds`, `--stack`, `--seed`). Type `f`, `x`, `c`, `r 600`, `a`.
- **An LLM over MCP:** `poker serve` also serves an MCP endpoint. Connect Claude Code (or any MCP client) with

  ```bash
  claude mcp add --transport http poker http://127.0.0.1:8765/mcp
  ```

  and ask it to play. Tools: `list_bots`, `start_match` (a seat for the LLM against chosen bots), `list_open_seats` (seats nobody has claimed yet, e.g. created on the New page with **An LLM**), `claim_seat` (take one and get its token), `wait_for_turn` (returns a plain-English summary, the legal actions and the full state), `act` (with optional `reasoning`, saved as the decision's logs) and `get_match`. Spectators see who the table is waiting on and how long is left.

  **Several LLMs can play each other:** add **An LLM** more than once, or start a match with more `mcp:` seats, e.g. `start_match(opponents=["mcp:gpt", "shark"])`. Each seat belongs to one agent. A seat is claimed with `claim_seat`, or by its token's first use, and claimed seats are no longer listed. Tokens are never listed, so two agents can't end up playing the same seat.

Human and LLM seats play single tables (not tournaments). Their decisions are logged like a bot's, so these matches replay and verify too. API: `POST /api/matches` with bots like `"human:Ann"` / `"mcp:claude"` returns a token per seat; `GET /api/seats/<token>` shows the pending decision and `POST /api/seats/<token>/act` answers it. `GET /api/seats?kind=mcp` lists unclaimed LLM seats, and `POST /api/seats/claim` with `{"match", "seat"}` claims one and returns its token (409 if it's taken).

### Docker sandbox

**Without Docker,** the default, each bot runs as a local Python process confined by `pokercore/sandbox/guard.py`:

- **A short environment.** It gets only an allowlist (`PATH`, `HOME`, locale, `BOT_*`, `JEV_*`, `POKER_PROXY_URL`), and never a variable whose name looks like a secret, such as `*KEY*`, `*TOKEN*` or `*PASSWORD*`.
- **Its own folder only.** An audit hook, installed before the bot is imported, refuses opening or listing files outside the bot's folder and the Python installation, writing files, starting processes, and network connections to anything but this machine. The jev bots reach the proxy on `127.0.0.1`.
- **The validator** runs bots confined the same way. It also rejects `dotenv`, any path to a `.env` file, and reading credential-like environment variables.

This stops careless code, such as a bot loading the repo's `.env`, and casual attempts, but not a determined attacker. For untrusted code, use Docker.

To run bots in the Docker sandbox (`--docker` on `match`, `run` and `bench`; the competition setup), build the image first, and rebuild it whenever `pokercore/sandbox/runner.py` changes:

```bash
./sandbox.sh build
```

Validate a bot before submitting it:

```bash
make validate BOT=my_bots/mybot/bot.py
```

---

## Writing your bot

Copy the template into `my_bots/` and edit `decide()`:

```bash
mkdir -p my_bots && cp -r bots/template my_bots/mybot
# edit my_bots/mybot/bot.py, then check it:
make validate BOT=my_bots/mybot/bot.py
```

**Game state your bot receives:**

| Key | Type | Description |
|-----|------|-------------|
| `your_cards` | `list[str]` | Your two hole cards, e.g. `["As", "Kh"]` |
| `community_cards` | `list[str]` | Board cards, e.g. `["7d", "Tc", "2s"]` |
| `street` | `str` | `preflop` / `flop` / `turn` / `river` |
| `pot` | `int` | Total chips in the pot |
| `your_stack` | `int` | Your remaining chips |
| `amount_owed` | `int` | Chips needed to call (0 = free check) |
| `can_check` | `bool` | True when there is no bet to call |
| `current_bet` | `int` | Highest bet this street |
| `min_raise_to` | `int` | Minimum legal raise total |
| `players` | `list` | Public info on all seats |
| `your_bot_id` | `str` | Your bot's name. Stable across hands, unlike seat numbers |
| `action_log` | `list` | Every action taken this hand, each `{"seat", "bot_id", "action", "amount"}` (including `ante`, `small_blind`, `big_blind` posts) |
| `match_action_log` | `list` | The last 200 entries across all hands in this match, including this hand so far: the same entries as `action_log` (posts included) plus `hand_num` |
| `hand_num` | `int` | Hand number within the match |
| `blinds` | `dict` | Current blinds, e.g. `{"sb": 50, "bb": 100, "ante": 0}` (these rise in tournaments) |
| `button_seat` / `sb_seat` / `bb_seat` | `int` | Seats of the button and blinds; compare with `seat_to_act` for your position |
| `time_limit_ms` | `int` | Your deadline for this decision |

> **Action amounts:** for `raise` and `all_in`, `amount` is your total bet on this street (as in your reply). For `call` it is the chips added, for posts the chips posted, and for `check` and `fold` it is 0. Antes are dead money and don't count toward anyone's bet on the street.

> **Seats vs. names:** seat numbers are positions at the table *for this hand*. When a player busts, the table is reseated and seat numbers shift. To track an opponent across hands, use `bot_id` (in `players`, `action_log` and `match_action_log`), not `seat`.

**Valid return values:**

```python
{"action": "fold"}
{"action": "check"}                       # only when can_check is True
{"action": "call"}
{"action": "raise", "amount": 1200}       # amount = total bet, not raise-by
{"action": "all_in"}
```

Invalid or missing actions count as a fold. Raises below the minimum are snapped up automatically.

**Debugging your bot:**
- Anything you `print()` inside `decide()` (stdout or stderr) is captured and saved with that decision as its logs, up to 8 KB per decision. Prints at import time are saved with the bot's load logs.
- You can add an optional `"debug"` value to the action you return, and it is recorded alongside the decision. It must be JSON-serialisable (up to 16 KB). For example:
  ```python
  return {"action": "raise", "amount": 600, "debug": {"equity": 0.71, "reason": "value bet"}}
  ```
- Think time is measured for every decision.
- Before hand 1 your bot gets one `{"type": "warmup"}` call with a long deadline for any lazy loading. Return anything (or ignore it); errors here are harmless.

**Randomness:** use the `random` module or `numpy.random`. They are seeded per match, so a seeded match is reproducible. Your own unseeded generators (`random.Random()`, `os.urandom`, time-based seeds) make your bot's matches impossible to replay.

**Rules and limits:**
- 2 seconds to return an action, or your bot folds
- 768 MB RAM and 0.5 CPU core per bot (in the Docker sandbox)
- No network access during gameplay
- No file writes. You may read from `data/`, but only at module import time. A bot's `data/` folder is part of the bot: commit it with `bot.py`. Files there may be up to 20 MB each.
- Crashes and exceptions fold that hand; your bot stays in the game

**Available libraries:** `eval7`, `numpy`, `scipy`, `treys`, `scikit-learn` and the Python 3.10 standard library.

### Not allowed

The sandbox blocks most of these at the OS level. They are listed so there's no ambiguity. Breaking them can get a bot removed from a competition.

- **No external calls of any kind:** no HTTP, LLM APIs, webhooks, DNS or `socket`. The container runs with `--network none`.
- **No peeking:** don't read other bots' code or hole cards, scrape `/proc`, or inspect the runner's memory.
- **No file writes:** the filesystem, including `data/`, is read-only at runtime. `os.system`, `subprocess` and `open(..., "w")` are blocked.
- **No timeout dodging:** don't use background threads or async work to keep computing past the per-action deadline.
- **No collusion:** bots must play independently. No soft-play, chip-dumping or shared state between submissions.
- **No resource abuse:** no crypto-mining, and no deliberately exhausting memory or CPU.
- **No reflection escapes:** `__import__('socket')`, `getattr(__builtins__, 'open')`, `eval()`, `exec()` and `compile()` are flagged by the validator. So are obfuscated versions like `__import__('so'+'cket')`.

**TL;DR:** treat your container as the entire universe. If it isn't in the standard library or the list above, and you can't load it from your own `data/` at import time, it doesn't exist.

### Submission formats

| Format | Use when |
|---|---|
| `bot.py` (single file) | Simple bot, no large lookup tables |
| `bot.zip` containing `bot.py` + optional `data/` | You ship a CFR blueprint, neural-net weights, an equity table, etc. |

`data/` constraints:
- At most 200 MB in total
- No `.py` files inside (put code in `bot.py`)
- Read-only at runtime, found via `os.environ["BOT_DATA_DIR"]`
- Loaded **at import time only**; each action must still respond within the time limit

```python
# bot.py
import os, numpy as np
DATA_DIR = os.environ.get("BOT_DATA_DIR", os.path.join(os.path.dirname(__file__), "data"))
BLUEPRINT = np.load(os.path.join(DATA_DIR, "blueprint.npz"))   # loaded once at import

def decide(state):
    # use BLUEPRINT to make decisions; no file I/O here
    ...
```

### Reference bots

| Bot | Strategy |
|-----|----------|
| `bots/template/bot.py` | Pocket pairs + basic pot odds |
| `bots/aggressor/bot.py` | Raises constantly regardless of hand |
| `bots/mathematician/bot.py` | Calls only when getting 3:1 pot odds |
| `bots/shark/bot.py` | Tight preflop, position-aware, value bets |
| `bots/ref_bot_2/bot.py` | Pot-odds caller, heuristic baseline |

---

## The hackathon starter kit

Entrants get a separate repo generated from this one: `pokercore/` unchanged,
plus the files in `kit/`. Never edit the kit by hand; change `pokercore/` or
`kit/` here and republish:

```bash
make publish-kit KIT=../poker-hackathon-kit   # then commit and push the kit repo
make check-kit KIT=../poker-hackathon-kit     # does a kit carry this runner's core?
```

`make test` fails while `pokercore/` differs from the last published kit, and
every match records the core's fingerprint (`core_hash` in `match_start`), so
what entrants tested against and what the tournament ran can always be compared.

## Repo structure

```
arena/          Match runner: seats, tables, blind structures, formats, series, bench, verify, export, `poker` CLI
arena/server/   HTTP API, background jobs, live event streams, MCP endpoint (`poker serve`)
configs/        Example run configs for every format
web/            React + TypeScript UI (built into web/dist, served by `poker serve`); Playwright tests in web/e2e
pokercore/      Everything a bot experiences: engine, table, blinds, seats, bot processes, sandbox, validator.
                Published unchanged as the hackathon starter kit; imports nothing from the rest of the repo
kit/            The kit's own files (README, play.py, template); scripts/publish_kit.py builds the kit
sandbox/        Legacy match runner from Full House Engine (sandbox/match.py)
bots/           Reference bots and starter template
my_bots/        Your bots (found by name, as are other worktrees' my_bots/)
tests/          Engine, runner and arena tests
.claude/skills/ Agent skills: build-poker-bot, review-submissions, verify-poker-runner
docs/images/    Screenshots and photos used in this README
data/runs/      Match logs (gitignored)
data/bench/     Bench history per bot (gitignored)
demo.py         Upstream demo script
```

---

## Contributing

Bug reports, fixes and new reference bots are welcome. Open an issue or a pull request on [GitHub](https://github.com/FreddyyAndrews/poker-tournament-runner). Run `make test` before sending a PR, and `make web-test` if you touched the UI. See [CONTRIBUTING.md](CONTRIBUTING.md) for what can and can't change close to an event, and how to request a library for the sandbox.

---

## License

MIT. See [LICENSE](LICENSE).

Forked from [fullhouse-engine](https://github.com/mbatv/fullhouse-engine) by the Fullhouse Hackathon team, also MIT. Their copyright notice is kept in [LICENSE](LICENSE) and must stay in copies of this project.
