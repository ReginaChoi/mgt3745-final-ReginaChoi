# Context Scaffold Audits

## Audit 1: 2026-11-12 (before the November 12 check-in)

How it was run: facts gathered with `.github/prompts/audit.prompt.md` (last-changed dates from `git log`, the files and features each file names, overlaps, vendor names), then a verdict per file. The facts and draft verdicts came from Claude Code (docs/DDR-004.md). I confirm each verdict before the Dec 3 studio; any I change get a dated line under "Changes made".

**Honest timing note:** the brief says to run the first audit before changing anything else. I didn't. The HW5 context files were copied over the template stubs on 2026-11-12 (commit `3ca78d7`), and TOOLS.md was rewritten for HW7 the same day, both directly on `main`. That also broke my own AGENTS.md rule ("never write to context/ without a pull request"). This audit's changes go through PR #1 to get back on that rule.

"Last changed" means before this audit's PR.

| File | Reader | Last changed | Finding | Verdict | PR |
|---|---|---|---|---|---|
| PROJECT.md | Me, graders, agents | 2026-11-12 (carried from HW5, 2026-10-01) | No one-sentence problem, no temporary-resolution stance, no success measures. The HW1 AI-anxiety framing reads as current even though INT-03 contradicted it | Rewrite: added problem sentence, reframe, stance, and outcome / leading indicator / guardrail with numbers; HW1 to HW3 text kept below as history | #1 |
| USERS.md | Me, graders | 2026-11-12 (from HW5) | Three dated interviews, two job statements tied to INT-03, two profiles with known vs. assumed marked. Still only one target-segment interview (INT-03) | Keep. Revisit after the Module 12 sessions add real users | — |
| FEATURES.md | Me, builders | 2026-11-12 (from HW5) | Said "Only F-03 is implemented" and step 7 "Deferred", but F-01 and F-06 are built (app.js lines 249 and 258 hold the AC-11/AC-12 messages). Exclusions were labeled "Non-goals". Ended with a template instruction line | Rewrite: scope and Behavior match the build, F-06 verification table added, exclusions named, unbuilt rows classified separately | #1 |
| ARCHITECTURE.md | Me, graders, agents | 2026-11-12 (from HW5) | No current diagram or Trust Boundary. Its "ADR-001"/"ADR-002" clash with docs/ADR-001.md | Rewrite: mermaid diagram, Trust Boundary table, instruction-vs-structure table; old ADRs relabeled HW3/HW4 | #1 |
| TOOLS.md | Agents (read every task), graders | 2026-11-12 (HW7 Sourcing Audit) | Required columns present, every row dated 2026-11-12, AI Studio row corrected | Keep | — |
| EVALS.md | Me, graders | 2026-11-12 (from HW5) | RAT and Stake were about the HW5 bolt.new delegation, with none for the final project or the deployment build | Rewrite: new RAT and Tight/Loose/Open Stake before the Module 12 build; code-eval, judgment, and error-log tables; HW5 record kept below | #1 |
| STYLE.md | Builders, me | 2026-11-12 (from HW5) | Says "no new colors", but styles.css hard-codes six colors and an unused `--color-accent: #B39051` (`grep -n "#" styles.css`) | Keep the text; the drift is recorded in DESIGN.md and fixed in CSS before Dec 3 | — |
| DESIGN.md | Builders | 2026-11-02 (template stub) | All placeholders (`<hex>`, `<family>`, `<px>`), and the project has a visual interface | Rewrite: real tokens from styles.css, where warning may and may not appear, and the drift list | #1 |
| STANDARDS.md | Me, agents | 2026-11-12 (from HW5) | Rule 7 pointed at `worker.js`, which is now `worker/src/index.js` | Rewrite (one path) | #1 |
| CLAUDE.md | Agents, every task | 2026-11-12 (from HW5) | Pointed at `worker.js` and at `/curiosity`, which wasn't carried forward | Rewrite (two lines) | #1 |
| SKILLS.md | Agents, on demand | 2026-11-12 (from HW5) | "Reliably wrong" was still the template placeholder *fill from your error-analysis log* | Rewrite: filled from the HW5/HW6 error logs and the Sourcing Audit | #1 |
| AGENTS.md | Agents | 2026-11-02 (template) | `npx wrangler dev` has to run inside worker/ | Rewrite (one line) | #1 |

### Changes made
- 2026-11-12: everything marked #1 above, in PR #1 (branch `checkin/nov12`). `npm test` 4/4 before and after.
- 2026-11-17: PR #1 merged into `main` (merge commit `729a4a5`, original commit dates kept). Follow-up fixes in PR #2: DDR-001 date and crossing, EVALS.md guardrail, README rollback runbook (docs/DDR-005.md).
- Not changed in this audit: styles.css color drift (planned before Dec 3), and USERS.md (waits on real users).

**Confirmed by me (2026-12-11):** Yes, I agree with the verdicts overall. Most files needed to be rewritten because they were outdated or did not match the project anymore. USERS and TOOLS were still accurate, so I would keep them. I would also keep STYLE because the color differences were documented, but I didn't fix them before Dec 3. Audit 2 marks it Rewrite.

## Audit 2: 2026-12-11 (final-iteration window, December 9 to 14)

How it was run: facts gathered with `.github/prompts/audit.prompt.md` by Claude Code (docs/DDR-016.md): last-changed dates from `git log -1`, what each file names, overlaps and conflicts, vendor names, and drift against the code. The prompt file says verdicts are mine: the Verdict column is in my own words, given 2026-12-11 and typed in as I wrote them (I called context/AGENTS.md "AGENTS.md (worker)"; it is the context/ file).

"Last changed" means before this audit's PR.

| File | Last changed | Names | Overlaps, conflicts or drift | Vendor names | Verdict (mine) | PR |
|---|---|---|---|---|---|---|
| PROJECT.md | 2026-12-11 (`0632ca7`, my confirmation line) | ADR-001, EVALS.md, FEEDBACK.md | Thresholds match EVALS.md and DECISION-001. No conflict | Claude, D1 | Keep, because it explains the problem, the goals, and how I am measuring whether the project is working. | — |
| USERS.md | 2026-11-12 (`3ca78d7`) | F-02; INT-01 to INT-03 | Audit 1 said "revisit after the Module 12 sessions add real users". Not revisited: still only the three interviews, while docs/FEEDBACK.md has 4 observed users (and session 4 was a finance student, outside the segment) | none | Rewrite, before Dec 14, because I never updated it after the real user sessions. It should include what I learned from the new users. | #16 |
| FEATURES.md | 2026-11-19 (`d5a6ce2`) | F-01 to F-06, AC-1 to AC-16, ADR-001/002, DDR-001/007/008/010 | Matches the build (AC-14 to AC-16 and AC-6 are in app.js and tested in evals/page.test.js). Session 4 said the skill name "Building a written case" (app.js line 19) was unclear; not in FEATURES yet | bolt.new, D1 | Keep, because it already matches what the project is supposed to do. | — (AC-17 added in #16, built in #17) |
| ARCHITECTURE.md | 2026-12-11 (`692c778`, Trust Boundary /entries rows) | ADR-001/002, AC-8, F-03, worker/src/index.js, app.js | Line 91 (HW-era history) names "ADR-003" for per-user identity; no ADR-003 exists, and docs/ADR-002.md now covers that ground | Cloudflare, D1, GitHub Pages, Supabase, bolt.new, AI Studio, Copilot, Claude Code | Rewrite, before Dec 14, because it mentions an ADR-003 that does not exist. | #14 |
| EVALS.md | 2026-12-11 (`0632ca7`, my confirmation lines) | AC-1 to AC-16, F-01/03/06, ADR-001/002, DDR-010/012 | Production verdict is still "Interim, 2026-11-19"; the final one is due after sessions 4 and 5 | bolt.new, AI Studio, ChatGPT, Claude Code, D1, GitHub Pages | Rewrite, before Dec 14, because the production verdict still only includes the November 19 results. It needs to be updated with the later user results before I can call it final. | #16, #19 |
| TOOLS.md | 2026-11-12 (`674db2b`) | F-02, F-06, DDR-001/003, AUDIT.md | No row for ChatGPT, which was used as the second grader on 2026-11-19 (DDR-012). Every row still dated 2026-11-12 | Claude Code (Claude Opus 5.5), Copilot, bolt.new, AI Studio, Gemini (removed row), Cloudflare, D1, GitHub Pages, Supabase | Rewrite, before Dec 14, because ChatGPT was used as a second grader but is missing from the tool list. | #14 |
| DESIGN.md | 2026-11-12 (`ea2babd`) | AC-3/4/11/12, STYLE.md, styles.css | Says to fix the color drift "before the Dec 3 studio". Not fixed: styles.css still hard-codes `#526578` (3), `#1d5b32` (3), `#5a6775` (2), `#a02020` (1), `#b8c5d0` (1), `#fff` (1), and `--color-accent` is still defined and unused. styles.css last changed 2026-11-19 | none | Rewrite, before Dec 14, because the planned color changes were never made, so the file does not fully match the actual CSS. | #14 |
| STYLE.md | 2026-11-12 (`674db2b`) | AC-3/4, styles.css | "No new colors" still conflicts with styles.css (the same drift as DESIGN.md). Audit 1 kept it on the plan to fix the CSS before Dec 3, which didn't happen | none | Rewrite, before Dec 14, because the six hard-coded colors and unused gold accent are still in styles.css. I need to fix the CSS and make sure the style documentation matches. | #14 |
| STANDARDS.md | 2026-11-12 (`ea2babd`) | app.js, worker/src/index.js, wrangler.toml, CLAUDE.md | Same rules as CLAUDE.md by design (CLAUDE.md restates it for agents). No conflict | Copilot, wrangler | Keep, because Audit 2 did not find any problems with it. | — |
| CLAUDE.md | 2026-11-12 (`ea2babd`) | AC-8, worker/src/index.js, wrangler.toml, the other context files | Overlaps STANDARDS.md by design. Rules still hold in the code (`textContent`, `bind()`, no key in the repo) | wrangler | Keep, because Audit 2 did not find any problems with it. | — |
| SKILLS.md | 2026-11-12 (`ea2babd`) | app.js, ADR-002 | Line 12 cites "ADR-002" for "localStorage never failed; the network does". That is the HW-era ADR (relabeled in ARCHITECTURE.md), not docs/ADR-002.md, which is now also about localStorage. A reader will mix them up | AI Studio, bolt.new, Gemini | Rewrite, before Dec 14, because its ADR-002 reference points to an old homework decision instead of docs/ADR-002.md. | #14 |
| AGENTS.md (context/) | 2026-11-12 (`ea2babd`) | AGENTS.md | "Never write to context/ without a pull request": every context/ change since Audit 1 went through a PR (#1 to #12) | wrangler | Keep, because Audit 2 did not find any problems with it. | — |
| AGENTS.md (root pointer) | 2026-11-02 (`004a251`, template) | context/AGENTS.md, context/CLAUDE.md | Points, doesn't copy. No conflict | none | Keep, because Audit 2 did not find any problems with it. | — |
| .github/copilot-instructions.md (pointer) | 2026-11-02 (`004a251`, template) | CLAUDE.md, STANDARDS.md, DESIGN.md, FEATURES.md | Points, doesn't copy. No conflict | none | Keep, because Audit 2 did not find any problems with it. | — |

### Changes made
- 2026-12-11: PR #14 (CSS colors as tokens, unused accent removed; DESIGN, STYLE, TOOLS, SKILLS, ARCHITECTURE; docs/DDR-017.md) and PR #15 (sessions 4 and 5 in FEEDBACK; docs/DDR-018.md).
- 2026-12-11: updated DECISION-001 with the results from sessions 4 and 5 and my decision to add example evidence.
- 2026-12-11: updated EVALS.md with the results from all five users.
- 2026-12-11: updated USERS.md with what I learned from the five user sessions.
- 2026-12-11: updated SELF-REVIEW.md with my improvements and Homogenization Check.
- Example evidence under each skill (AC-17): specified in FEATURES.md and DDR-019 on 2026-12-11; built by me on 2026-12-11 in PR #17.
- 2026-12-12: **rollback drill run on production** (README runbook, docs/DDR-023.md). D1 backup 41 rows = `GET /entries`; Worker rolled back to `e5fc8b4f` and forward to `dfeca5f8` in about 25 seconds; drill row 44 added and deleted; `npm test` 11/11. Finding: `e5fc8b4f` blocks the GitHub Pages origin, so the runbook now names `dfeca5f8` as the oldest safe version. Step 3 (`git revert` on `main`) not drilled.
- 2026-12-12: AC-17 page eval added (docs/DDR-022.md); README links every scaffold file.

## Response to the milestone check-in feedback

The check-in asked me to reply in a GitHub Issue with the commit for each point. The feedback reached me without an Issue on this repository, so this is the reply, point by point.

| Feedback point | What I did | Where |
|---|---|---|
| Claude Code drafted the RAT, Stake, thresholds, audit verdicts, RAT verdict, decision resolution and ADR-002: "read each one, keep it or change it and add a dated line in your own words" | Read each one and added a dated "Confirmed by me (2026-12-11)" line in my words; corrected my Audit 1 STYLE line where it claimed a fix that hadn't happened. DDR-004 to DDR-006 rows no longer say "drafts" | PR #12; context/EVALS.md, context/PROJECT.md, docs/AUDIT.md, docs/ADR-002.md, docs/DECISION-001.md, docs/DDR-LOG.md |
| "Run two more sessions on the fixed version ... time each one from the moment the page opens, then write your own production verdict" | Sessions 4 and 5 on 2026-12-11, timed from opening (2 of 2 saved within 5 minutes); the late date is a recorded deviation. My production verdict and the DECISION-001 decision, in my words; then I hand-built the example evidence (AC-17) the rule called for | PRs #11 (deviation note), #15, #16, #17; docs/FEEDBACK.md, context/EVALS.md, docs/DECISION-001.md, docs/DDR-019.md |
| "Your evals go into the same table as your users do ... record the same in your Trust Boundary table for the /entries route" | Added the `/entries` row (open to anyone, page warning quoted) and an `npm test` row (eval rows go to the production table, marked `eval-`) | PR #11; context/ARCHITECTURE.md |
| Module 12 question: "How do you roll back, and have you actually tried it?" | Ran the drill on production and dated it above | PR for DDR-023; README.md runbook, this file |
