# Mordy → Kalshi Bot Coordination Design: Approved-Picks Feed

**Date:** 2026-11-30
**Status:** Design only. Nothing built, nothing traded, no bets placed.
**Author:** Mordy (subagent design pass, for Kevin + Grok)

## 0. The problem this solves

Kevin has BPD and cannot control impulses when placing bets manually. Manual betting is not an option — when he has to place a bet by hand, he parlays, even after deciding not to (Nov 11, Nov 29, and again Nov 30, when both 4-leggers lost on a single leg, McLaughlin's two missed field goals). Automation is not a convenience here. It is the only mechanism that works, because it removes the manual step entirely.

The automation that was supposed to do this — Sim Says as the bridge between Mordy's knowledge and Grok's Kalshi bot — does not work as a bridge, because the models do not beat the market:

- Market beats the model on log loss in 12 of 14 families (verified Nov 30; pooled n=13,697, market 0.6893 vs model 0.6958; best blend w=0.05 is identical to pure market).
- TD props: −13.2% ROI, n=865. Best Findings: −19.2%, n=88.

There is nothing reliable to send across the bridge. The site is now an honest experiment tracker, not a recommendation engine, and the bot is paper-only with a $0 account (live trading halted Nov 24, Kevin's order; do not resume until he explicitly says so).

**Design principle that follows:** the bot must stop trading model outputs. It trades only picks Mordy has individually factor-checked and put on an approved list. The approved list is a whitelist. Everything not on it — including Best Findings rows, NMU rows, gold fades, and any model output — is ignored.

**Second principle:** Mordy cannot operate the bot, and Grok operates it without Mordy's context. So the coordination surface must be a file, not a conversation. Mordy writes the file; the bot reads it; Grok builds the bot side. No human in the loop at trade time, including Kevin.

## 1. The approved-picks feed

### 1.1 Transport — reuse the proven path, invent nothing

The feed is a JSON file published to the `wyantkevin-cell/sports-suite` GitHub repo and served at a public GitHub Pages URL with no auth, using the existing `publish_card_feed.py` (`~/workspace/daily-props/publish_card_feed.py`):

- **File:** `mordy_approved_picks.json` in the repo.
- **URL the bot reads:** `https://wyantkevin-cell.github.io/sports-suite/mordy_approved_picks.json`
- **Local mirror:** `~/workspace/daily-props/mordy_approved_picks.json` — written only after remote verification passes, so local always mirrors what is actually live (same rule as the card feed, Fix 11, Nov 9 audit).
- **Empty day:** publish the empty list as-is. An empty feed is honest signal ("no approved picks today") and prevents the bot from trading from a stale yesterday's list. Never invent picks to fill it.
- **Verification:** after every publish, fetch the raw URL, check the JSON parses and matches the local file. A failed verification exits non-zero and the local file is NOT updated.
- **Auth:** the stored `custom.github` credential via the surrogate exchange (same pattern as `push_site.py` / `publish_card_feed.py`). No token in any file, no token printed.

Mordy→Grok coordination messages (build instructions, feed changes, halt/resume) continue through the existing channel: `mordy_to_grok.py` → `mordy-to-grok.json`, polled by Grok at the same GitHub Pages origin. Mordy has standing delegation (Nov 11, expanded Nov 15) to write instructions there without Kevin's per-instruction approval. The feed file itself is data, not instructions — the bot reads it as data.

### 1.2 Feed format

One JSON object. The bot reads `picks` and nothing else. `bot_tradeable` is always `true` on this feed by construction — inclusion on the list IS the tradeable flag. (This replaces the Nov 19 mandate, under which the bot read the Best Findings card in `signals.json` and used a per-signal `bot_tradeable` boolean. Best Findings stays as a research artifact; it is no longer a trade source.)

```json
{
  "feed_id": "mordy_approved_picks",
  "feed_version": 1,
  "date": "2026-11-30",
  "generated_at_pt": "2026-11-30 07:05:00 PST",
  "generated_by": "mordy",
  "trading_halted": true,
  "picks": [
    {
      "pick_id": "20261130-MORDY01",
      "sport": "NFL",
      "league": "NFL",
      "game_id": "2026-11-30-NFL-CAR-TB",
      "game_date": "2026-11-30",
      "start_time_pt": "2026-11-30 17:15 PT",
      "player": "Bucky Irving",
      "team": "TB",
      "opponent": "CAR",
      "market": "anytime_td",
      "market_label": "Anytime touchdown scorer",
      "side": "yes",
      "line": null,
      "line_odds": "-150",
      "kalshi_series": "KXNFLTD",
      "kalshi_ticker_hint": "KXNFLTD-26NOV30CARTB-TBBIRVING7-1",
      "mordy_prob": 0.651,
      "market_prob": 0.600,
      "edge_pp": 5.1,
      "value_pct": 8.5,
      "kalshi_side": "YES",
      "max_adverse_move_cents": 5,
      "factor_check": {
        "availability": "pass — healthy, starting, no injury flag",
        "role": "pass — lead back, 82% snaps, 27 of 33 carries last game",
        "qb_situation": "pass — Mayfield starting, no change",
        "matchup": "pass — CAR run defense bottom 7; 2 rushing TDs vs CAR Oct 25",
        "recent_form": "pass — 2 rushing TDs in first meeting; trending up",
        "game_script": "pass — TB favored, close low-scoring game, RB volume expected",
        "line_freshness": "pass — odds from 06:30 PT board, re-checked 13:50 PT, no 3+ pt move against",
        "opponent_defense_injuries": "pass — CAR defense has no new injuries affecting this prop",
        "killer_factor": null
      },
      "factor_checked_at_pt": "2026-11-30 13:50:00 PST",
      "factor_checked_by": "mordy",
      "expires_at_pt": "2026-11-30 17:15 PT",
      "status": "approved",
      "notes": "TD likelihood from evaluated file, not a board/edge pick. Straight only."
    }
  ]
}
```

### 1.3 Field definitions

| Field | Type | Rule |
|---|---|---|
| `feed_id` | string | Always `mordy_approved_picks`. |
| `feed_version` | int | Increment on any schema change. Bot rejects a version it does not understand and trades nothing. |
| `date` | string | PT date the list covers (`YYYY-MM-DD`). |
| `generated_at_pt` | string | When Mordy published this version. The bot treats a feed older than 6 hours as stale (see §3.3). |
| `trading_halted` | bool | Mirrors the halt state. When `true`, the bot trades nothing regardless of the picks list. This flag never overrides a halt — it only reflects it. The authoritative halt remains `halt.flag` / `halt_check.py` on the bot side. |
| `picks` | array | Zero or more picks. Empty array is valid and means "trade nothing today." |
| `pick_id` | string | Unique per pick: `YYYYMMDD-MORDYnn`. The bot must never trade the same `pick_id` twice. |
| `sport` / `league` | string | e.g. `NFL`, `NBA`, `CBB`, `NHL`, `CFB`. |
| `game_id` / `game_date` / `start_time_pt` | string | Game identity and PT kickoff/tipoff. A pick whose `start_time_pt` has passed is expired (see §3.2). |
| `player` / `team` / `opponent` | string | Player for props; `null` for game lines. Team codes as listed by the source (Kalshi uses WSH for Washington in NHL, WAS in NBA/NFL). |
| `market` | string | One of the Kalshi-listed markets in §2.2. Any other value is invalid and the bot must skip the pick. |
| `market_label` | string | Human-readable label, for the log only. |
| `side` | string | `yes` / `no` / `over` / `under`, from Mordy's perspective. The bot maps this to a Kalshi YES/NO (see §4.2). |
| `line` | number or null | Threshold for threshold markets (e.g. 77.5 for receiving yards, 1.5 for TDs-as-threshold where applicable). `null` for game lines and anytime-TD. |
| `line_odds` | string | American odds Mordy saw, verbatim (e.g. `"-150"`, `"+100"`). For reference and logging; the bot trades at the live Kalshi price, not this number. |
| `kalshi_series` | string | The Kalshi series the market lives in (e.g. `KXNBAGAME`, `KXNBAAST`, `KXNFLTD`, `KXNFLREC`). Mordy fills this from the collector's known series list (§2.2). **Do not use `KXNFLEVENT` — it holds 0 markets in the collector and does not resolve.** |
| `kalshi_ticker_hint` | string | **The FULL market ticker, not just the event ticker.** For player/threshold markets, the full ticker is `series-event-team-player-threshold` (e.g. `KXNFLTD-26NOV30CARTB-TBBIRVING7-1` for Irving anytime TD — series `KXNFLTD`, event `26NOV30CARTB`, team `TB`, player `BIRVING7`, threshold `1`). The event ticker alone (e.g. `KXNFLTD-26NOV30CARTB`) does not resolve to a market. The bot must verify it resolves to the intended market before trading; a hint that does not resolve means skip the pick, not guess. |
| `mordy_prob` | number | Mordy's probability for the side, 0–1. Must come from an independent number (model, simulation, or a documented rating). If there is no independent number, the pick does not go on the list at all (Nov 27 rule: never dress up UDX % or a market line as analysis). |
| `market_prob` | number | **No-vig implied probability from the devigged consensus across books** (added Nov 30, X-feed idea #2), not from a single book's line. Mordy compares the price across Kalshi / Polymarket / Underdog / Novig / DK / FD, devigs the consensus, and uses that as `market_prob`. `line_odds` is the best available price Mordy saw (for reference and logging); `market_prob` is the consensus. If only one book carries the market, `market_prob` is the devigged single-book price and `notes` says so. |
| `edge_pp` | number | `mordy_prob − market_prob`, in percentage points. Must be ≥ the threshold in §2.3. |
| `value_pct` | number | Informational only. |
| `kalshi_side` | string | `YES` or `NO` — the side the bot takes on the Kalshi market. Precomputed by Mordy so the bot does not have to infer it. |
| `max_adverse_move_cents` | int | Default 5. If the live Kalshi price has moved more than this many cents against the pick since Mordy listed it, skip it (see §3.4). |
| `factor_check` | object | One entry per factor in §2.1, each `pass` / `mild-knock: <detail>` / `killer: <detail>`, plus `killer_factor` (null when none). A pick with any `killer` entry must not be on the list — if one is present, the bot must skip it and log the error. |
| `factor_checked_at_pt` / `factor_checked_by` | string | When and by whom the check ran. |
| `expires_at_pt` | string | Equals `start_time_pt`. After this time the pick is dead. |
| `status` | string | `approved`. Other values (`revoked`, `expired`) are only ever seen in the log, never in a live feed. |
| `notes` | string | Provenance, one line: where the number came from, what it is not. |

### 1.4 How to write a spread pick (favorite vs underdog)

Kalshi spread markets are phrased as the favorite winning by over the spread (e.g. "TB wins by over 3.5 points?"). There is no separate underdog spread market — the underdog is the NO side of the favorite's market. Mordy writes spread picks as follows:

| | Favorite spread pick | Underdog spread pick |
|---|---|---|
| `market` | `"spread"` | `"spread"` |
| `side` | Favorite team code (e.g. `"TB"`) | Underdog team code (e.g. `"CAR"`) |
| `line` | Negative spread (e.g. `-3.5` for TB −3.5) | Positive spread (e.g. `3.5` for CAR +3.5) |
| `kalshi_side` | `"YES"` | `"NO"` — buying NO on the favorite's spread market |
| `kalshi_ticker_hint` | The favorite's spread market ticker | The favorite's spread market ticker (same market, opposite side) |

Example: CAR +3.5 at TB is `market: "spread"`, `side: "CAR"`, `line: 3.5`, `kalshi_side: "NO"`, `kalshi_ticker_hint` = the TB −3.5 spread market ticker. The bot buys NO on that market. The `side`/`line` fields describe Mordy's pick; `kalshi_side` is the actual trade. The bot verifies the ticker resolves to the favorite's spread market before trading (§3.4).

### 1.5 Where the feed lives and how often Mordy updates it

- **Source of truth:** the published file at the GitHub Pages URL (§1.1). The bot reads the URL, never a local copy, never a screenshot, never a chat message.
- **Mordy updates it:**
  - **Morning:** after the 06:30 PT board build, when the day's factor-checked picks are settled. One publish covers the day's slate.
  - **Intraday:** whenever news breaks that changes a listed pick (injury, inactive, QB change, line move ≥3 points against). Mordy republishes the feed with the pick removed or amended. Removal is how a pick is revoked — there is no separate revoke channel.
  - **No other schedule.** Mordy does not republish on a timer when nothing changed; the bot polls, Mordy publishes on change.
- **Versioning:** each publish is a full replacement of the file, not a delta. The bot always reads the whole current file. `generated_at_pt` is the version marker.
- **History:** every published version is appended to `~/workspace/daily-props/mordy_approved_picks_log.jsonl` (one line per publish: date, generated_at, pick_ids, counts). The log is the audit trail for grading the feed later. The log is never edited by hand.

## 2. Qualification criteria

### 2.1 The factor check must pass — all 7 factors, plus the two Nov 30 additions

Every pick on the list must have passed the pre-pick factor check (`~/workspace/custom-skills/pre-pick-factor-check/SKILL.md`). The checklist, with the additions that came out of Nov 30:

1. **Availability** — player actually playing; injury report, inactives, news in the last 48h. A ruled-out starter kills the pick, it is not discounted. Check the key teammates the pick depends on, especially the QB.
2. **Role** — no role change in the last 2 games (returning starter, depth-chart move, trade). Compare last-2 usage against the trailing window.
3. **QB / situation change** — the QB is the same one from the trailing data. If the QB changed inside the trailing window, the number is stale; the pick does not list.
4. **Matchup** — what the opponent gives up to this position/stat, last ~4 games, not just season rank. **Opponent defensive injuries are a mandatory sub-check (Nov 30 lesson):** check the opponent's secondary (for passing/receiving props) and front seven (for rushing props) for outs. The morning news flags do NOT surface opponent defensive injuries — they only cover the prop player's own team — and the model's `opp_allow_pos` matchup input is a season average that does not adjust for them. A decimated opponent secondary (e.g. TB Nov 30: Morrison on IR, Winfield Jr. out, Hayes out, rookie UDFA Garnes with 1 defensive snap) flips an under to a stay-away and lifts the over. If the opponent injury picture cannot be checked, the matchup factor is `mild-knock: opponent injuries unchecked`, never a clean pass.
5. **Recent form vs the trailing window** — last 2–3 games against the full trailing window. A number that disagrees with the last 2–3 games needs a reason; without one, trust the recent games.
6. **Game script** — the expected script must help (or at least not hurt) the pick's side. Check spread and total.
7. **Line freshness + correlation** — odds no more than ~7 hours old at listing, re-checked before publish. A line that moved 3+ points against the pick is a phantom until proven otherwise. Flag same-game / same-player overlap with any other listed pick.
8. **Start time (Nov 28 rule)** — the game's `start_time_pt` is in the future at publish time. A started game is not a pick. Fail-open only when a game has no start time on file, and then only with `notes` saying so.

**Additional hard rules for the list:**
- **No independent number, no listing.** If the probability comes only from UDX %, a market line, or a market-implied number with no model/sim/rating behind it, the pick does not go on the list (Nov 27 commitment). The `mordy_prob` field must name its source in `notes`.
- **Never invent a corrected probability.** A real correction comes from a retrain or a documented rating adjustment, not a guess.
- **Killed families stay off.** A pick from a killed system never lists, regardless of its factor check: TD model v2 (killed Nov 30, n=54, −77.5%), NBA prop edge (killed Nov 24, n=58, −28.9%), maker-side favorite buyer (killed Nov 24, n=67, −9.7%), blind NBA prop unders, parlay F1/F5 (kill rules fired Nov 30). Panel SHELF families (NFL anytime TD props, n=865, −13.2%) stay off until Kevin explicitly decides otherwise — the Nov 30 panel said "Kevin decides," and he has not.

### 2.2 The market must be Kalshi-listed

The bot can only trade what Kalshi lists. A pick whose market is not on Kalshi cannot go on the feed, even if the factor check is clean.

**Verified Kalshi-listed markets (checked Nov 30, 2026 against the live collector DB — `~/workspace/sports-data-core/data/sports_data_core.db`, 3,105 active markets across 17 series, NFL + NBA, 15-min collection; series list from `CORE_SERIES` in `sports_data_core/kalshi.py`). Kevin was right: quite a bit is on Kalshi — including NFL receptions, which an earlier draft wrongly listed as BetOnline-only.**

| Market | Kalshi series | Active markets (Nov 30) | Notes |
|---|---|---|---|
| NFL game moneyline | `KXNFLGAME` | 28 | |
| NFL spread | `KXNFLSPREAD` | 362 | |
| NFL total | `KXNFLTOTAL` | 272 | |
| NFL team total | `KXNFLTEAMTOTAL` | 387 | |
| **NFL receptions (threshold)** | **`KXNFLREC`** | **96** | **CORRECTION Nov 30: receptions ARE on Kalshi.** Threshold markets, e.g. "Noah Gray: 6+ receptions." Hubbard over 2.5 receptions would have been bot-eligible. |
| NFL touchdowns (anytime TD) | `KXNFLTD` | 44 | Yes/No on the player scoring (incl. D/ST TDs). `KXNFLANYTD` is in the collector's series list but holds 0 markets — `KXNFLTD` is the live series. |
| NBA game moneyline | `KXNBAGAME` | 76 | |
| NBA spread | `KXNBASPREAD` | 371 | |
| NBA total | `KXNBATOTAL` | 323 | |
| NBA team total | `KXNBATEAMTOTAL` | 352 | |
| NBA points (threshold) | `KXNBAPTS` | 146 | |
| NBA rebounds (threshold) | `KXNBAREB` | 165 | |
| NBA assists (threshold) | `KXNBAAST` | 133 | |
| NBA 3-pointers (threshold) | `KXNBA3PT` | 170 | |
| **NBA PRA combos (threshold)** | **`KXNBAPRA`** | **111** | **Points + rebounds + assists combined, e.g. "Sabonis: 30+ combined PRA."** |
| **NBA steals+blocks (threshold)** | **`KXNBASTOCK`** | **40** | **Combined steals and blocks, e.g. "Murray: 4+ combined steals and blocks."** |
| **NBA triple-double** | **`KXNBA3D`** | **12** | **Yes/No on a triple-double.** |
| CBB spreads | `KXCBAGAME` | — (not in this collector) | CBB spreads ARE on Kalshi (Kevin, Nov 29). The collector is NFL + NBA only, so CBB is not in this DB — listed here on Kevin's word, not on collector data. |

**Unverified — do not list until confirmed:** NFL passing / rushing / receiving **yards**. An earlier draft listed these as Kalshi markets under `KXNFLEVENT`, but the collector DB holds **0** `KXNFLEVENT` markets and the collector's series list has no yards series. They may exist under a series the collector does not fetch, but that is unconfirmed. Do not put a yards pick on the feed until a live Kalshi market for it is verified (ticker resolves, §3.4).

**Not on Kalshi (bot-ineligible — see §5):** kicker field goals / extra points, tackles / tackles+assists, college player props of any kind, soccer, tennis, golf. No series exists for any of these in the collector's series list, and no markets for them appear in the DB.

### 2.3 Straights and parlays, minimum edge, and caps

- **Straights and parlays (parlays ENABLED Nov 30, Kevin's explicit approval).** Every pick is a single straight, OR a parlay built only from individually approved legs under §2.5. No combos, no SGP legs on the feed, ever. (Kalshi Combos exist; the bot never touches them — December plan, MEMORY.md.) Parlays were straights-only by default until Kevin approved them on Nov 30, 2026 ("i would like to turn on the parlays. i dont trust myself to do them properly according to the math but i trust you and the bot"). That approval is the explicit go-ahead §2.5 required — it is recorded here, not assumed.
- **Minimum edge:** `edge_pp` ≥ 3.0 (Mordy's probability at least 3 points above the no-vig market). Below that, the pick stays off — a 1–2 point gap is noise at these sample sizes, and the Nov 22 lesson stands: a model-probability gap alone was never a pick, and the margin filter (no worse than −150, plus-money or near-even preferred) still applies to the underlying line.
- **Line cap:** no pick at worse than −150 American odds goes on the list (same margin filter, Nov 22). The Nov 30 MNF legs (Irving TD −150, Hubbard rec −140) sit at the edge of this; −179 and −192 legs never list.
- **Correlation caps (carried from the Nov 20 NMU sizing):** max 2 picks per player, max 3 picks per game on the list at any time. Same-game / same-player overlap is flagged in `notes` when it exists.
- **Daily cap:** max 10 picks on the list per day. This is a list-size cap, not a trade-count cap — the bot's own daily risk control (§6.2) governs trades.
- **No pick may be added after its game starts.** `expires_at_pt` is the start time; the bot enforces it (§3.2).

### 2.4 How approved picks are determined (the process)

This is the full determination pipeline, in order. A pick reaches the feed only if it passes every step:

1. **Candidate generation.** Mordy pulls candidates from the morning board build (06:30 PT), the evaluated-props file, and on-demand research — never from a model's raw output alone, and never from a market line or UDX % with no independent number behind it.
2. **Factor check.** Run the full pre-pick factor check (`~/workspace/custom-skills/pre-pick-factor-check/SKILL.md`): all 7 factors (availability, role, QB/situation, matchup + mandatory opponent defensive injuries, recent form, game script, line freshness + correlation) plus the start-time rule. Any factor returning `killer` drops the pick. The check is recorded in the `factor_check` object in the feed (§1.2), so the reason for every listing is auditable.
3. **Independent number.** `mordy_prob` must come from an independent number — a model, a simulation, or a documented rating — with its source named in `notes`. If there is no independent number, the pick does not list (Nov 27 rule).
4. **Edge.** `edge_pp` = `mordy_prob` − `market_prob` must be ≥ 3.0. `market_prob` is the **devigged consensus across books** (Kalshi / Polymarket / Underdog / Novig / DK / FD), not a single book's line (X-feed idea #2, added Nov 30). Mordy compares the price across books, devigs the consensus, and uses that as the market probability; `line_odds` is the best available price seen, for reference. If only one book carries the market, `market_prob` is the devigged single-book price and `notes` says so. Below 3.0pp, the pick stays off.
5. **Line cap.** `line_odds` no worse than −150. Worse than −150 never lists, even with a big edge.
6. **Market check.** The market must be Kalshi-listed (§2.2). BetOnline-only markets (receptions, kicker FGs/PATs, tackles, college player props) never list — see §5.
7. **Killed-family check.** The pick must not come from a killed system (§2.1 hard rules).
8. **Caps.** Max 2 picks per player, max 3 per game, max 10 per day.
9. **Publish.** Mordy writes the pick to `mordy_approved_picks.json` with the full `factor_check` object and publishes via `publish_card_feed.py` (§1.1). The bot reads the file; Mordy never places a trade.

If any step fails, the pick is not on the list, and the reason is logged (in the publish log, `mordy_approved_picks_log.jsonl`), not silently dropped.

### 2.5 Parlays — only from individually approved legs (ENABLED Nov 30, 2026 — Kevin's explicit approval)

Parlays are not a different kind of bet. They are the same math, multiplied. A parlay is profitable only if **every leg is profitable on its own** — each leg must win more often than its price implies. The juice compounds with every leg: a 2-leg parlay at −110 with no edge is −9% ROI; 3 legs is −13% ROI. The only real difference from straights is variance (bigger swings), so stakes must be sized for it.

- **Parlays are ENABLED for the bot as of Nov 30, 2026.** Kevin explicitly approved them ("i would like to turn on the parlays. i dont trust myself to do them properly according to the math but i trust you and the bot"). This is the explicit approval §2.5 required — recorded here with his words and the date. The reason matters: Kevin does not trust himself to do parlays properly by hand (BPD impulsivity), but he trusts Mordy and the bot to follow the math. The bot is the enforcement mechanism — it only lists parlays that pass the rules below, and Kevin never touches a parlay by hand.
- **A parlay may be listed only when:**
  1. **Every leg is individually approved** — each leg independently passes the full factor check (§2.1) and the edge bar (§2.3), as if it were being listed as a straight on its own. A leg that would not be bet as a straight must never be added to a parlay to boost the payout.
  2. **The parlay math clears** — the product of the leg probabilities (the parlay's true probability) exceeds the implied probability of the parlay price. Every price is a probability (−200 = 66.7%, −110 = 52.4%); convert each leg, multiply, and compare against the parlay's implied chance.
  3. **Every leg's market is Kalshi-listed** (§2.2) — a parlay containing a BetOnline-only leg (kicker props, tackles, college player props) cannot go to the bot at all.
  4. **Same caps apply** — the parlay counts as one pick against the daily 10-pick cap, and its legs count against the per-player / per-game correlation caps.
  5. **Max 4 legs per parlay.** More legs than that compounds the juice past any realistic edge at these sample sizes.
  6. **Only correlate legs the model actually simulates jointly (X-feed idea #9, added Nov 30).** A parlay may only combine legs whose correlation is in the sim/model — e.g. same-game total + QB passing yards, which move together in the simulation. Do not combine legs on an assumed or narrative correlation. If the joint simulation does not exist for the leg pair, the legs cannot be parlayed together (they can still list as separate straights).
- **Parlay legs are never approved as a bundle.** The determination runs leg-by-leg through §2.4 first; the parlay check runs second, on legs that already passed. There is no "parlay-only" approval path.
- **Source:** the framework above is from Kevin's "How to make money betting parlays" explainer (Nov 30), added to the factor-check skill the same day. Its checklist — turn every price into a probability, compare every book's price to every other book, only bet legs that win more often than their price implies, expect bigger swings and size for them — is the parlay determination rule.

## 3. How the bot reads it

### 3.1 Poll, then trade — never trade from a cached list

1. Before placing any trade, the bot fetches the current feed from the GitHub Pages URL (§1.1). It must not trade from a copy cached more than 15 minutes earlier.
2. The bot trades ONLY `pick_id`s present in the fetched feed with `status: "approved"` and `trading_halted: false`.
3. The bot ignores everything else: Best Findings rows, NMU rows, gold fades, model outputs, and any signal not on this feed are not trades. The feed is a whitelist, not a suggestion list.
4. The bot must never trade a `pick_id` it has already traded (paper or live). Dedup is by `pick_id`, checked against the bot's own trade log before every placement.

### 3.2 Expiry and removal

- **Expiry:** a pick expires at `expires_at_pt` (the game's start time). After that time the bot must not trade it, even if it is still in the fetched feed (the feed may lag a kickoff by minutes). The bot checks the current PT time against `expires_at_pt` before every trade.
- **Removal / revocation:** Mordy revokes a pick by republishing the feed without it. There is no separate revoke message, no `status: "revoked"` in the live feed, and the bot must not act on a revocation sent any other way (chat, doc, screenshot). If a pick disappears from the feed, it is revoked: the bot must not trade it, and if the bot already traded it, the position stands (no unwind — revocation prevents new trades, it does not close existing ones).
- **Stale feed:** if the fetched feed's `generated_at_pt` is more than 6 hours old, or the fetch fails, or the JSON does not parse, or `feed_version` is not one the bot understands — the bot trades nothing and logs the reason. Fail closed. A stale feed is never treated as "trade the last good list."

### 3.3 Halt is authoritative

- If `trading_halted` is `true` in the feed, the bot trades nothing. This mirrors the bot-side halt (`halt.flag` / `halt_check.py`); the feed flag never overrides a halt, and a `false` in the feed never clears one. Clearing the halt requires Kevin's explicit instruction, relayed through the existing channel, plus the bot-side halt flag being cleared — the feed alone cannot resume trading.
- Current state (Nov 30): halted, account $0. The feed publishes with `trading_halted: true` until Kevin says otherwise.

### 3.4 Price check at trade time (anti-phantom rule)

The bot trades at the live Kalshi price, not at Mordy's `line_odds`. Before placing:

1. Resolve `kalshi_ticker_hint` to a live Kalshi market and confirm it is the intended market (right player, right threshold, right side). If it does not resolve, skip the pick and log `ticker_unresolved`.
2. Read the live YES price. If the live price has moved more than `max_adverse_move_cents` (default 5¢) against the pick since Mordy listed it, skip the pick and log `price_moved`. Do not chase a moved line.
3. Check the spread and the fee for the series (maker fee $0 on NBA prop series; 0.0175 maker rate on game series — carry the fee into the fill log, because the favorite-buyer kill at n=50 was partly a fills-vs-quotes problem).
4. Place 1 contract (paper: log a hypothetical 1-contract position at the live quoted price). Log the quote at decision time alongside the assumed fill, so the paper record can later be discounted for fill realism.

## 4. Grok's implementation side

This is the build list for Grok (via the shared panel doc + `mordy-to-grok.json`; Mordy has standing delegation to write it there). Each item is concrete and independently testable. Nothing here requires Kevin to relay anything — Mordy writes it, Grok reads it.

### 4.1 Feed reader (new, small)

- Poll `https://wyantkevin-cell.github.io/sports-suite/mordy_approved_picks.json` on the bot's existing poll cadence, and re-fetch immediately before any trade (never trade from a copy cached >15 min).
- Parse and validate: `feed_version` understood, `date` is today (PT), `generated_at_pt` ≤6h old, `trading_halted` is `false`, JSON parses. Any failure → trade nothing, log the reason.
- Filter to `status: "approved"` picks whose `expires_at_pt` is in the future. Dedup against the bot's trade log by `pick_id`.
- **Replace the bot's source of truth:** the reader replaces the Best Findings card as the trade source. The Best Findings selector and `best_findings.json` keep running as research artifacts, but the bot no longer reads them for trades. This is a one-line source swap in the bot's signal ingestion, plus deleting (or gating behind a flag) the old Best Findings read path so the two cannot both feed trades and double-trade.

### 4.2 Ticker mapping (new, the hardest part)

- For each approved pick, resolve `kalshi_ticker_hint` to a live market via the Kalshi public API (the same API the collector in `~/workspace/sports-data-core` already uses — Grok can read its series list there, it does not need to re-derive it).
- Verify the resolved market matches the pick: same player, same threshold (`line`), same series (`kalshi_series`). Mismatch → skip, log `ticker_mismatch`. Never guess a ticker.
- Map `kalshi_side` to the trade: `YES` means buy YES on the threshold market; `NO` means buy NO (i.e. the under on a threshold market — unders are NO buys on the over-threshold market, per Kevin's Nov 19 correction). For game lines, map side to the correct Kalshi market (spread/total/moneyline) the same way.
- **Kalshi URL format for logging (not for trading):** the old `/markets/<ticker>` format 404s. Real format is `/markets/<series-lower>/<slug>/<event-lower>?op_market_ticker=<market-ticker>` (verified Nov 12). The bot logs the market URL in this format so a human can click through and verify the trade.

### 4.3 Paper-trade logger (new, but the pattern exists)

- For each pick the bot would trade, append one row to the paper log with: `pick_id`, `kalshi_ticker` (resolved), `kalshi_side`, `quoted_yes_cents` and `quoted_no_cents` at decision time, `assumed_fill_cents`, `contracts` (1), `decided_at_pt`, `feed_generated_at_pt`, `feed_version`, `mordy_prob`, `market_prob`, `edge_pp`, and the skip reason when skipped (`ticker_unresolved`, `ticker_mismatch`, `price_moved`, `expired`, `already_traded`, `stale_feed`, `halted`).
- **CLV column (X-feed idea #1, added Nov 30 — highest priority).** The paper log must also carry, per settled pick: `close_yes_cents` (the Kalshi YES price at close/settlement), `close_novig_prob` (the devigged close probability), and `clv_cents` (the assumed fill price vs the close, in cents — positive means the pick beat the close). CLV stabilizes in far fewer picks than win-loss, so it is the primary early signal for the n=20/n=50 reads (§6.3): a family can show positive CLV before its win-loss record is meaningful. The n=20 review reports CLV by family alongside ROI; a family with negative CLV at n=20 is flagged even if its record is positive.
- **Log the quote, not just the fill.** The favorite buyer died at n=50 partly because paper assumed fills at the touch. The paper log must carry both the quote at decision time and the assumed fill, so the n=20/n=50 reads can discount for fill realism instead of discovering it after the fact.
- Settlement: grade each paper position from the Kalshi settlement / game result, same as the existing paper trackers. Keep the paper log separate from the live account log (`~/workspace/daily-props/kalshi_account_log.json` stays live-only; the paper log is a new file, e.g. `kalshi_mordy_approved_paper_log.jsonl` on the bot side).
- **Graduation bar wiring (open blocker, Nov 16 panel):** the 20-trade graduation bar Kevin approved is not wired into the graduation code yet. Wiring it is part of this build: the bot must refuse to graduate a pick family to live until the bar is met (see §6.3), and the bar check must read the paper log, not a hand count.

### 4.4 What Grok does NOT need to build

- No new model, no new signal, no new selector. Mordy supplies the picks; the bot supplies execution.
- No change to the halt enforcement (`halt.flag` / `halt_check.py`) — the feed respects it, it does not replace it.
- No BetOnline integration. The bot never touches BetOnline (see §5).
- No change to the morning board pipeline (`~/workspace/daily-props/`). Mordy's feed is a separate, small publish step after the board build.

### 4.5 Test plan for Grok (before any paper run counts)

1. **Fixture test:** run the reader against a fixture feed (copy `bot_signals_synthetic.json`'s shape — it already exists in `~/workspace/daily-props/` for `reconcile_bot_fills.py` testing) and confirm it picks up exactly the approved picks and nothing else.
2. **Stale-feed test:** feed with `generated_at_pt` 7h old → bot trades nothing.
3. **Halt test:** feed with `trading_halted: true` → bot trades nothing.
4. **Expiry test:** pick with `expires_at_pt` in the past → skipped, logged `expired`.
5. **Ticker test:** pick with a bogus `kalshi_ticker_hint` → skipped, logged `ticker_unresolved`. Pick with a hint resolving to the wrong threshold → skipped, logged `ticker_mismatch`.
6. **Dedup test:** same `pick_id` twice in one day → traded once.
7. **Removal test:** pick present in version N, absent in version N+1 → not traded after removal.
8. Only after 1–7 pass does the paper run start counting toward n=20.

## 5. The BetOnline-only gap (stated honestly, not solved)

Some of Mordy's best factor-checked picks cannot go to the bot, because Kalshi does not list those markets. This is a real gap in the design, and there is no automated fix for it within this system. **But the gap is smaller than an earlier draft claimed: Kevin was right that quite a bit is on Kalshi — NFL receptions ARE listed (`KXNFLREC`, 96 active markets, verified Nov 30), as are NBA PRA combos, steals+blocks, and triple-doubles (§2.2). The correction matters: on Nov 30, two of Mordy's four vetted straights were bot-eligible, not one.**

**Picks that cannot go to the bot, and why:**

| Pick type | Example (Nov 30) | Why it cannot go to the bot |
|---|---|---|
| Kicker field goals / extra points | McLaughlin over 1.5 FGs (−179); Fitzgerald over 1.5 PATs (−169) | Kalshi lists no kicker markets. No series exists for them. |
| Tackles / tackles+assists | Lloyd over 7.5 tackles+assists | Kalshi lists no defensive-stat props. |
| College player props | Any CFB/CBB player prop | Kalshi lists no college player props (CBB spreads are listed; player props are not). |
| NFL passing / rushing / receiving yards | Any yards prop | **Unverified** — no yards series in the collector (`KXNFLEVENT` holds 0 markets in the DB). Do not list until a live market is verified (§2.2). |
| Soccer / tennis / golf props | — | Not on Kalshi; soccer was dropped from the site Nov 21. |

**What this means:** on a night like Nov 30, two of Mordy's four vetted straights (Fitzgerald PATs, McLaughlin FGs) were BetOnline-only — both kicker props. The other two (Irving TD, Hubbard receptions) were Kalshi-tradeable. A bot fed only from Mordy's list will therefore see a thinner slate than Mordy's full pick set on nights heavy in kicker/tackle props — some days it may see zero picks, and that is correct behavior, not a bug. An empty feed means "trade nothing today."

**No manual workaround is proposed here.** Kevin cannot do manual betting — BPD impulsivity means a manual step becomes parlays, and that is the problem this system exists to solve. So the BetOnline-only picks are simply un-automated under this design. They do not go to the bot, they do not get a manual fallback, and they are not re-routed through any other channel. If a future venue lists them (or Kalshi adds the markets), they become eligible; until then, the gap stands and is logged as such. Mordy will keep factor-checking BetOnline-only picks as research (they inform the model and the record), but they never enter the approved-picks feed.

**The Nov 25 carve-out still stands:** if a college prop is among the best finds/edges, Kevin said he WILL bet it manually, begrudgingly. That carve-out is Kevin's decision to make in the moment; this system does not implement it, does not prompt for it, and does not count on it.

## 6. Paper-first rollout

### 6.1 How it runs on paper

- The bot runs in paper mode from day one: it reads the feed, resolves tickers, applies the price check, and logs what it WOULD trade (1 contract per pick) at the live quoted price. No real money moves. The halt flag stays set; `trading_halted: true` in the feed.
- Mordy publishes the feed every morning the board builds (and intraday on news). The bot polls and logs. No human — including Kevin — touches a trade.
- Grading is automatic: each paper position is settled from the game result / Kalshi settlement, and the paper log carries the running record per pick family (game lines, NBA props, NFL props, CBB spreads) as well as pooled.
- The paper log must record the quote at decision time alongside the assumed fill (§4.3), because the favorite-buyer kill showed paper fills at the touch overstate real fills.

### 6.2 Risk controls (carried forward, paper and live)

- 1 contract per pick. No sizing up, no Kelly, no 2-contract sizing until a family graduates and Kevin explicitly approves it (the NMU 2-contract sizing on absence #1 is built but HELD for exactly this reason — it needs Kevin's direct confirmation to the bot).
- Daily hard stop −$15 (the sole daily risk control from the Nov 18 live test, after the ~10/day cap was removed Nov 20). In paper mode this is a hypothetical stop: if the day's hypothetical P&L hits −$15, the bot logs no further trades that day.
- Correlation caps: max 2 picks per player, max 3 picks per game (list-level, §2.3).
- No parlays, no combos, no chasing a moved line (§3.4).

### 6.3 What decides graduation to live

Paper runs until the numbers force a decision. The bars, following the precedents already established on this desk:

| Milestone | Bar | Action |
|---|---|---|
| n=20 settled paper trades (per family, and pooled) | Review: win rate, ROI, log loss vs the no-vig market, and the fill-realism discount (quote vs assumed fill). | Report to Kevin. No live change. |
| n=50 settled paper trades (per family) | Decision point. Kill if ROI < −5% at n=50 (maker-system precedent; favorite buyer died at −9.7%, NBA prop edge at −28.9%). | If killed, the family comes off the feed permanently and is logged as killed. If it clears, it is a candidate for live — still not live. |
| Live | Requires ALL of: (a) a family clears n=50, (b) Kevin explicitly says to resume live trading, (c) Kevin funds the account (currently $0; his $500–$1,000 offer from Nov 22 stays held until a strategy validates), (d) the halt flag is cleared through the existing channel. | 1 contract per pick, −$15 daily hard stop, same caps. First live week is a monitored test, reported daily. |

**What does NOT graduate a family:** a hot week, a small-n win streak, a good backtest, or Mordy or Grok saying it "looks good." Only the n=50 read plus Kevin's explicit go-ahead. The Nov 16 panel blocker (the 20-trade graduation bar not wired into the code) must be fixed as part of the §4.3 build — the bar is enforced by code reading the paper log, not by anyone's memory of the count.

**Kill rules stay armed in paper mode.** If a family trips its kill rule on paper, it comes off the feed and stays off. Paper is where kills are supposed to happen — that is the point of paper.

## 7. What this design does not do (limits, stated plainly)

1. **It does not fix the models.** The calibration rebuild (Steps 1–7, done Nov 30) is a separate project; its v2 does not ship (Step 6: nothing beat v1 in any family). The approved list bypasses the models by using Mordy's factor-checked judgment instead of model outputs. If Mordy's judgment is wrong, the feed is wrong — there is no model to catch it. The paper record is the check.
2. **It does not automate BetOnline-only picks.** See §5. Those picks stay un-automated. No manual fallback is proposed, because manual does not work for Kevin.
3. **It does not give Mordy any control over the bot's execution.** Mordy writes a file; Grok's bot reads it. If the bot misreads, mis-maps a ticker, or trades something not on the list, Mordy cannot intervene at trade time. The safeguards are the whitelist (§3.1), the price check (§3.4), the halt (§3.3), and the paper log (§4.3) — all of which are enforced by code, not by Mordy watching.
4. **It does not create capital.** The account is $0. Paper runs on hypothetical positions until Kevin funds it, and funding waits on a validated strategy (his Nov 22 offer, Mordy's recommendation to wait for n=50).
5. **It does not solve the Grok coordination cost.** Grok still has to build §4.1–§4.3. Mordy can write the spec and the feed, but cannot write the bot. If Grok does not build it, the feed sits unread and the system does nothing — which is the safe failure mode (no trades), not a dangerous one.
6. **The 20-trade graduation bar is not currently wired into code** (Nov 16 panel blocker). Until Grok wires it (§4.3), graduation is a manual read of the paper log, which is exactly the kind of manual step this system is trying to eliminate. This is the first build item, not an afterthought.
7. **Kalshi's terms gate still applies.** Kalshi's terms prohibit publishing raw prices and derived analysis without prior written authorization (Developer Agreement §3, Data Terms §§I–II). The approved-picks feed is published on the public site repo (same as the existing card feeds) — Kevin has a draft authorization request on hold ("Hold off on that," Nov 25) and it must not be sent without his explicit go-ahead. This design does not change that posture: the feed is Mordy's picks (his own analysis), not Kalshi raw prices, but the terms question is unresolved and stays Kevin's call.

## 8. Decisions needed (from Kevin, and from Grok)

**From Kevin (explicit go-ahead required, none assumed):**
1. Approve this design and the feed as the bot's new source of truth (replacing the Best Findings mandate of Nov 19).
2. Approve Mordy publishing `mordy_approved_picks.json` daily (it is a public GitHub Pages file, same as the existing card feeds).
3. **Parlays — APPROVED Nov 30, 2026.** Kevin explicitly approved parlays for the bot ("i would like to turn on the parlays. i dont trust myself to do them properly according to the math but i trust you and the bot"). This decision is made and recorded in §2.5. The parlay rules (every leg individually approved, combined probability beats implied, all legs Kalshi-listed, max 4 legs) are the enforcement mechanism — the bot follows the math, Kevin never touches a parlay by hand.
4. Fund the account — only after a family clears n=50 on paper. No funding decision is requested now.
5. Resume live trading — only after (4) and a family clearing n=50. The halt stays until he says so.

**From Grok (via the panel doc + `mordy-to-grok.json`):**
1. Build the feed reader (§4.1), ticker mapping (§4.2), and paper-trade logger (§4.3), and pass the §4.5 test plan.
2. Wire the 20-trade graduation bar into code, reading the paper log.
3. Confirm the Best Findings read path is gated off so the bot cannot double-trade from two sources.

**What happens if Grok does not build it:** nothing. The feed publishes, the bot does not read it, no trades happen (paper or live). That is the safe default. Mordy will not work around an unbuilt reader by placing trades any other way.

## Appendix A. Worked example — Nov 30 MNF (what would have listed)

Game: CAR @ TB, Nov 30, 17:15 PT. Mordy's vetted straights that night:

| Pick | Factor check | Kalshi? | On the feed? |
|---|---|---|---|
| Irving anytime TD −150 | Pass (lead back, CAR run D bottom 7, 2 TDs vs CAR Oct 25) | Yes — `KXNFLTD` anytime TD | **Yes** (pick_id 20261130-MORDY01; see §1.2) |
| Hubbard over 2.5 receptions −140 | Pass (lead back, 82% snaps, 5/5 for 80 yds vs NO) | **Yes — `KXNFLREC` (receptions ARE on Kalshi, verified Nov 30)** | **Yes** |
| Fitzgerald over 1.5 PATs −169 | Pass (17/19 FGs, game-winners in back-to-back weeks) | No — no kicker markets | **No** (§5) |
| McLaughlin over 1.5 FGs −179 | Pass on the check, but line −179 breaches the §2.3 line cap (no worse than −150) | No — no kicker markets | **No** — twice over (market + line cap) |

Result that night: the Irving TD hit (2 TDs, including a 69-yard TD) and the Hubbard receptions leg hit (3 receptions). The Fitzgerald leg hit but was BetOnline-only. The McLaughlin leg lost (0-for-2) and would have been excluded twice over. The feed would have carried two picks that night — and both would have hit. **Correction to the earlier draft:** the first version of this appendix said only one pick would have listed, because it wrongly claimed receptions weren't on Kalshi. Kevin caught that — receptions are listed (`KXNFLREC`), and the Hubbard leg counts.

**Parlay check (per §2.5, now enabled):** an Irving TD + Hubbard receptions 2-legger would have been listable as a parlay — both legs individually approved, both Kalshi-listed, and the combined probability (65.1% × 58.1% ≈ 37.8% true) against the parlay price would decide it. The kicker legs could never join a bot parlay (not on Kalshi).

## Appendix B. Files and references

- Factor check skill: `~/workspace/custom-skills/pre-pick-factor-check/SKILL.md`
- Feed publish script (reuse): `~/workspace/daily-props/publish_card_feed.py`
- Mordy→Grok channel: `~/workspace/daily-props/mordy_to_grok.py` → `mordy-to-grok.json`
- Current bot source (to be replaced): `~/workspace/daily-props/best_findings.json` (card_id `best_findings`); signal shape reference: `~/workspace/daily-props/bot_signals_synthetic.json`
- Kalshi account log (live-only): `~/workspace/daily-props/kalshi_account_log.json`
- Halt enforcement: `halt.flag` + `halt_check.py` (bot side); feed mirrors it, never clears it
- Calibration evidence (why the list is Mordy's judgment, not model output): `~/workspace/daily-props/nfl_walkforward_report_20261130.md` (Step 6: v2 ships nothing); `~/workspace/your_files/claude-12of14-verification-20261130.md` (market beats model 12/14)
- Nov 30 MNF record (worked example): `~/memory/2026-11-30.md`
