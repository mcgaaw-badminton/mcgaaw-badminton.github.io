# HANDOFF — current state (read after BASEMENT.md and PROCESS.md; the lead updates it in every release commit)

Keep this file short: current state, live endpoints, how to verify, open items. Rules live in `BASEMENT.md`; history lives in git.

## Current state (2026-12-15, v1.29.3)
- Live site: https://mcgaaw-badminton.github.io · referee page `/trong-tai.html` · repo `mcgaaw-badminton/mcgaaw-badminton.github.io` (push to `main` deploys). Last releases: v1.23.0 T2 closed · v1.23.1 Turnstile on + Apps Script v5 + deploy on Chốt · v1.24.0 GOAT top-1 badges, heat arc gauge, H2H compare bars (no BASEMENT line yet — see open items) · v1.28.0 new bracket map (pipelines, pop-up, team chips) + result colours green/red + unified pair row on site and referee page (BASEMENT "Bracket map", "Pair row", "Result colours") · v1.28.1 team chips on the map work (team ids in data.js are strings).
- Apps Script project (bound to the Sheet; Chrome account index 1): https://script.google.com/u/1/home/projects/1KxZKkDjL6u0g0uCjO0s1d_pYgNC9ZSs4uaqD642U8dcLs-W6iDFWT3D8/edit (Script properties under ⚙ Project Settings). Opening it from the Sheet menu fails with several Google accounts signed in; use this link.
- Apps Script web app (same URL for every version): `https://script.google.com/macros/s/AKfycbwokvj0XppGWxny8F3NBjy1rVPTXSQ6P0_QC2vYjY4YovIuHJRSpcXRPenYioFKU0ANhA/exec` — version 5 deployed 2026-11-06 per commit 0e9afd5 (cache, flower rate limit, Turnstile, optional REF_PIN, `triggerDeploy_()` runs the GitHub workflow after every Chốt when Script property `GH_TOKEN` is set).
- Turnstile public site key is in `config/site.json` `protect`; the secret lives only in Script properties (owner).
- Sheet "MCGAAW Cup — Trứng thối" id `1ZCP48Eg-2kJ7nFiIXaM3zs3qEJOx4fX7cwtOf35e1mI`, tabs: eggs (flowers), referee, referee_log, referee_final, referee_draft.
- Results: T1 #T1-FUJF8B (Đội 2 155–88, 5–0) · T2 #T2-FC2S83 (pairs 1, 3 absent; Đội 4 91–73, 2–1) · T4 #T4-F1FD6C by the referee (Đội 2 135–109, 3–2) · 18/11: T6 #T6-F1VGTA (Đội 2 149–124 Đội 5, 4–1) · T5 #T5-FUPGZC (Đội 1 155–116 Đội 3, 5–0; Đội 3 out, place 5–6) · 25/11: T7 #T7-F1E15G (Đội 4 140–118 Đội 6, 3–2; Đội 6 out, place 5–6) · 02/12: T8 #T8-FUZ907 (Đội 4 145–121 Đội 1, 3–2; Đội 1 out) · 09/12: T9 #T9-F6JI1X (Đội 4 138–123 Đội 5, 3–2; pairs 1 and 4 finished on 14/12, Chốt 14/12 18:18; Đội 5 out) · T3 typed in `config/schedule.json` (pair 5 absent, not played; Đội 5 124–79, 4–0) because the Apps Script now demands Turnstile for a Chốt and the referee page cannot close a match with an absent pair.
- 2026-11-11: Đội 5 seed 4 renamed Lê Hữu Thái → Nguyễn Xuân Phi (`config/teams.json`; flower count on id 5-4 carries over). The Apps Script copy in `scripts/apps_script/eggs.gs` has the new name but is NOT redeployed: the Sheet's label for 5-4 still reads the old name until the next Apps Script deploy (cosmetic; counts go by id).
- Standings since v1.26.0: after W/L, pair win rate and point diff per pair played (absent pairs cost nobody); player point metrics are averages per pair.
- Next: 16/12 T10 CK tổng Đội 2 (3–0) – Đội 4 (4–1). Schedule has a single T10 (no reset match) — confirm with the owner before building one.
- v1.25.1 (2026-11-11): the referee page reads the server Chốt list, so T1/T2 show as closed on every phone and leave "Ngày trước".
- Gallery: album `01-doi-1-va-doi-2` (4 team photos from the owner, 2026-11-11; Đội 1 pink shirts, Đội 2 red KAIZEN shirts) after the champions album.
- Grand-final preview image: `python scripts/build_site.py` then `python scripts/build_report.py final` → output/Chung_ket_<date>.pdf + .png (big date + match hero, team duel bars, path, head-to-head, seed duel with GOAT badges).
- Multi-day recap image (no heat table): `python scripts/build_report.py --matches T8 T9 --recap` → output/Tong_hop_<codes>.pdf + .png.
- Bulletin for chat groups: `python scripts/build_site.py` then `python scripts/build_report.py poster` (after the day + goat reports are in config/reports.json) → output/Ban_tin_<date>.pdf + .png.
- Reports published for 02/12 (T8), 09/12 (T9), GOAT to 09/12 and bulletin 09/12 with the grand-final card — v1.29.3. Before: 25/11 (day: T7) and GOAT to 25/11 + bulletin — v1.29.2. Before: 18/11 (T5, T6) — v1.29.1. Earlier: 11/11 (day: T3, T4) and GOAT to 11/11 (per-pair titles) — v1.26.1. Earlier: reports for 04/11 (day + GOAT) in `downloads/` and `config/reports.json`.
- GitHub cron builds are unreliable; with GH_TOKEN set the Chốt itself starts a build. If the site is not updated 10 min after a Chốt: `gh workflow run deploy.yml` or any push.
- Work is split between agents by `PROCESS.md` (roles, task briefs in `tasks/`, `scripts/preflight.py`, `scripts/verify_live.py`). The PC folder is a git clone: sync it with `git pull --ff-only`, never by copying files.

## How to change things safely
- Data (names, seeds, dates, results) → `config/*.json`, then `python scripts/build_site.py`.
- Referee page → `web/ref.*`; then run `scripts/tests/referee_*.py` (mocked API, no real data touched). All must end with `errors []`.
- Apps Script → edit `scripts/apps_script/eggs.gs`, paste into the editor (Monaco `setValue`), Ctrl+S, Deploy → Manage deployments → edit → New version → Deploy. Verify with curl: `?ref=all` returns `{"matches":…,"finals":…}`; POST test rows only under match `T10`, then delete them in all three referee tabs.
- Never write test data under T1–T9.

## Verify checklist (after any referee change)
1. `python scripts/build_site.py` prints `[OUTPUT]` and `[REFEREE]` lines.
2. Six tests in `scripts/tests/` → `errors []`; positions/scoring/end/pairs screens fit 360×780 and 375×667.
3. After deploy: `curl -s <site>/version.json` shows the new version.

## Open items (ask the owner, do not decide alone)
- 2026-12-03 check: `GH_TOKEN` is NOT working — no `workflow_dispatch` run ever followed a Chốt; GitHub fires the */15 evening cron only about once a day (T8 Chốt 08:10, site built 14:06 only after the lead dispatched it by hand). 2026-12-03 14:2x: owner created fine-grained token "MCGAAW" (org mcgaaw-badminton, this repo only, Actions read/write, expires 2027-02-20) and set Script property `GH_TOKEN`; first real test = the T9 Chốt (14/12 18:18): NO `workflow_dispatch` run followed — the auto build still does not fire; check the Apps Script executions log for triggerDeploy_ errors (token approval, wrong property name, or the web app version without triggerDeploy_). The lead dispatched the build by hand on 15/12. Renew the token before 2027-02-20 if the season runs longer. Until then: `gh api -X POST repos/mcgaaw-badminton/mcgaaw-badminton.github.io/actions/workflows/deploy.yml/dispatches -f ref=main`. `REF_PIN`, `TURNSTILE_SECRET`: still unconfirmed.
- v1.24.0 (GOAT badges, heat arc, H2H bars) shipped without a BASEMENT line or HANDOFF note: the lead should add one line to BASEMENT §6 after looking at it.
- Trust (deferred 2026-11-04): anyone could POST a fake Chốt; with REF_PIN set this is closed.
- Robot ideas (live scores, profile, compare, BXH, reports, schedule, theme, offline, Turnstile, referee page) offered 2026-11-05; the owner has not picked any.
- Intro animation storyboard v2 https://claude.ai/artifact/MsioXD6SSReWoKH1qY1VZ2 awaits approval.
- Referee page: a "Chốt with absent pairs = not played" button (today the lead types the result in config; a hand-posted Chốt is refused by Turnstile).
