# Handover

Where this project stands, what is known to be uncertain, and the things
that will bite you. Written October 2026, during gameweek 7 of Season 3.

## The short version

The app reproduces the league's published GW3–6 table **exactly** — all
fifteen managers, on points, goals for, goals against and the W/D/L
record. That is the strongest statement available about whether the rules
below are right, and `tests/test_standings.py` re-derives it on every run.

94 tests, in `tests/`. Five of them (`tests/test_api.py`) need the
network, so `python3 tests/run.py` leaves them out unless you pass
`--api`.

## The rules were reverse-engineered, not given

Nobody wrote these down for us. They were recovered from two photographed
spreadsheets and then checked against the API:

- **GA = your GK club's goals conceded + your DEF club's.** Solved as 15
  equations over 12 unknown clubs with zero contradictions, and GW3–6 is
  the only window that fits.
- **Managers do not play each other.** Total GS (84) ≠ total GA (160), so
  there are no fixtures between managers; each week your scorers play
  your own two clubs.
- **The sheet's `WK` and `Result` columns are gameweek 6 alone** — goals
  scored and goals conceded. Matching those 15/15 is also what confirmed
  the transcription of all 105 squad picks.

If someone ever produces the actual rulebook and it contradicts any of
this, trust the rulebook and expect tests to fail loudly. That is what
they are for.

## Open questions nobody has answered

1. **The tiebreak below points.** The league's own sheet is not
   consistent — Sophie is placed above Ziqi on worse goal difference, and
   Danny/Jake's Dad/Xenia are not in GD order either. This app sorts
   PTS → GS → GD, so ties may come out in a different order than the
   group expects. **Ask the organiser.**
2. **RESOLVED — the official price list arrived.** `prices.json` is now
   built from *7SFF Player List Season 3 — Transfer Window #1.1*
   (supplied 9 Nov 2026), replacing the FIRST_PASS_V3 draft. 435 players
   priced, up from 410. Every pick in every squad has an official price,
   and `price_source` is `"pdf"` throughout — no guessed or solved
   prices remain.

   Only three prices actually moved, but two mattered: **Delap £5.5 →
   £7.0** and **Sávio £3.5 → £5.0** were both wrong in the draft despite
   being marked as coming from it. That means **Danny's GW9 transfer was
   never over the cap** — it prices at exactly £70.0m, and the £0.5m
   "breach" we recorded was a price-list error. Conversely **Laura's
   GW10 squad is over by £0.5m** (£70.5m), which we had recorded as
   £69.0m. James's GW8 is £71.5m, not the £69.5m we recorded.

   Budgets on entries recorded by the app were recomputed from the
   official list. The entries from the league's own GW3/GW6 selection
   sheets were left as stated, and five of those still disagree:

   | manager | GW3 | GW6 |
   |---|---|---|
   | Juha | +5.0 | +6.0 |
   | James | +2.0 | +2.0 |
   | Donal | +1.0 | +1.0 |
   | Jake's Dad | +0.5 | +0.5 |
   | Jason | — | −0.5 |

   These are the league's own bookkeeping, not a gap in the price list.
   `test_the_squads_that_miss_their_stated_budget_are_the_known_ones`
   pins exactly this set, so a *new* discrepancy fails loudly.
   **Juha's +5.0 is worth a look: it is exactly the price of Own Goals**,
   which his squad holds — as though his total was taken without it.

   **Nine players are priced on the league's list but have no
   counterpart in the FPL data**, so they cannot be scored if anyone
   picks them: Douglas Luiz, Harvey Foster, Luca Fletcher, Christopher
   Atherton, Frankie Runham, Kieran Morrison, Tynan Thompson, Lorenzo
   Lucca, Randal Kolo Muani.

3. **RESOLVED — no price is a guess any more.** Tyler Dibling is on the
   official list at £3.0m (the draft had no entry for him, and FPL's own
   £5.3m valuation was standing in). King, Kostoulas, Maitland-Niles and
   Vaz, previously solved from the squads, are confirmed by the list.
   Nicolas Jackson, who had to be derived at £8.0m when three managers
   signed him in GW10, is on the list at exactly £8.0m — the derivation
   was right.

4. **Own Goals looks badly underpriced at £5.0m.** It returns far more
   goals per £m than any outfield pick, and the group's own history has
   it beating the top scorer in 32 of 50 seasons. Analysis suggested
   £15–18m. **This is the group's decision, not a bug.**

## Things that will break, and when

- **FPL has three different ideas of "finished", and only one of them
  means full time.** A fixture raises `finished_provisional` at the
  whistle but keeps `finished` false until the data check, which can be
  hours later; an *event* stays unfinished until `data_checked` too, so
  the round reads as "still being played" the morning after it ended.
  `standings._played_out` and `standings.build.settled` exist to paper
  over this, and everything downstream -- the name colours, the "still
  being played" banner, the dashed results -- goes through them. Do not
  reach for the raw flags. (This was a real bug: every manager's name
  stayed blue until the whole round was data-checked.)
- **The Bogle → Calvert-Lewin adjustment must be deleted when FPL catches
  up.** A panel re-awarded that GW4 goal (confirmed by Leeds, 16 Sep
  2026) but FPL still has the original attribution, so `teams.json`
  carries an `adjustments` entry that corrects it.
  `test_the_reassigned_goal_is_still_missing_from_the_api` fails the day
  FPL applies it — **that failure is the signal to remove the entry**,
  not a bug to work around.
- **Transfer windows are appended, never edited.** Each `squads` entry
  applies from its `from` gameweek. Editing an old entry silently
  rescores past weeks against a squad that was never fielded, and the
  table will look plausible while being wrong.
- **GW9 is not settled, and Danny/Callum may swap back.** Newcastle v
  Everton was still unplayed as of 2 Nov 2026. Danny's Wissa is
  Newcastle and the GW9 own-goals total (2 at the time of writing) can
  still rise, both of which move his GS. He is 13th only on goals
  scored, level on points with Callum at 14th, so that order can flip
  on the strength of one fixture. **Re-check the table once GW9
  finishes** — nothing needs editing, the table just recomputes.

- **Season rollover will invalidate player ids.** `teams.json` and
  `prices.json` key on FPL element ids, which change between seasons.
  A new season needs both rebuilt, and `first_gameweek` reset.
- **The GW3–5 line-ups were nearly lost.** They were recovered from a
  second photograph. There is no other copy. **Record each transfer
  window as it happens** — the date, and the players in *and* out.
  The Transfer window card in the app does this, and it also appends to
  `transfers.log.jsonl`. Commit both after each window.

## Mistakes already made here, so you don't repeat them

- **Goals must come from exactly one source.** The table once counted
  them from per-player histories while the bots used `/event/{gw}/live`.
  Separate endpoints, separate cache lifetimes: during a live gameweek
  the app disagreed with itself. `standings.goals_by_gameweek` is now the
  only reader and two tests pin that.
- **Cache writes must be atomic.** `open(path, "w")` truncates in place,
  and the page fires three requests at once over several threads, so
  readers hit half-written files. This showed up as the table
  intermittently failing to load with no obvious pattern.
- **Per-manager stats must use the squad held that week.** Crediting a
  manager with their current squad across all weeks hands transferers
  their new picks' earlier goals. The check is that totals equal
  `standings.table()`'s GS.
- **A total can be right for the wrong reason.** Two different theories
  both reproduced the goal totals exactly; only the W/D/L record
  distinguished them. Verify against points and results, not goals alone.
- **Generated prose must compute its comparisons.** A fact asserting
  "more than double any outfield pick" was true over one range and false
  over another.

## Where things live

`standings.py` is the table and the only place goals are read.
`robot.py` holds the two optimisers, `transfers.py` the transfer-window
rules and the append-only record, `insights.py` everything decorative
but factual, `app.py` the server and asset cache, `index.html` the whole
front end. `tools/check_palette.py` re-checks manager colours for
colour-blind separation after you edit `palette.json`.

The tests are in `tests/`; `python3 tests/run.py` runs them without
pytest, which matters because the app itself needs nothing installed.

`README.md` covers running it and the data formats.

## If you want somewhere to start

The group asked for these and they are not built: a shadow head-to-head
table (pair managers each week for a parallel league), and quantifying
what each manager's locked club pair has cost them. The second one looks
the most interesting: the same seven scorers swing from **0 to 10 points**
purely on which two clubs you own, which is the widest effect found in
the data so far.
