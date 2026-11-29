# Token Radar — session log

## 2026-11-28 ~22:54 WAT — build session
- Task: build the token-radar-01 entry (local build only; no repo, push or submit).
- Read ~/workspace/custom-skills/makefun_bounty_entry/SKILL.md and the kit's
  RULES.txt + competition.yaml in full. No agent restriction. Deadline Mon
  2026-12-14 11:00 WAT.
- Downloaded the kit (17 MB) to kit/token-radar-01-kit/; verified
  vendor/makefun-board.ts sha256 against kit.json.
- Analysed the snapshot: 758 protocols, 40 watchlist, 342 record no token.
- Wrote lib/model.ts (radar-2 model, 203-rankable analysis, 7-step farm
  plans), main.ts (fresh, with a dashboard guard), dashboard/index.html,
  dashboard/app.css, dashboard/app.js (dark board, filters, live view,
  sandbox, detail dialog) — all authored in this session.
- First run: board held only 40 rows. Found parseSnapshot had dropped the
  mcap_usd field, so isPreToken matched nothing. Fixed; board is 183 rows.
- Second issue: an extra paren in app.js broke the page (SyntaxError). Fixed;
  node --check clean.
- Third issue: hash-only navigation did not re-render, so the detail and
  filtered screenshots duplicated the board. Added a hashchange listener and
  retook the shots with a fresh page per view.
- Verified: main.ts twice byte-identical; board gates checked by script;
  3 real Chromium screenshots viewed; live-play smoke test passed with no
  JS errors; farm steps in the page match board.json 183/183; no network
  addresses in the dashboard; dossier 506,672 bytes, text 39,475 bytes.
- Wrote README.md (badges + bounty link), BUILD_NOTES.md, this log.
- Git commit (local only, no remote): see `git log`.
- Not submitted. Next steps need separate approvals: create the public repo
  `token-launch-radar`, push with a short-lived token (delete after), submit
  via the kit CLI with a transcript bundle.

## 2026-11-29 ~06:45 WAT — pre-submit fix (submission subagent)
- Pre-submit check on eeca9b3 failed thinking_reproduces (0.6% of counted lines traced to sessions: the committed kit/ held the 914k-line bundled CLI, kit.tar.gz and the sealed snapshot) and thinking_priced (0 usage rows).
- Fix: removed kit/, kit.tar.gz and generated out/ from the repo (git rm --cached; files stay on disk for the CLI). Entry now mirrors the Gobble Run layout: main.ts, lib/, dashboard/, vendor/, screenshots/, docs. Usage rows still need attaching by the top-level agent via muse.db before re-bundle and submit.
