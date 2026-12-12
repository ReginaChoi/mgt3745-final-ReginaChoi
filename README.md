# SkillPath

**One sentence:** SkillPath helps accounting students and recent graduates see which skills their target career path (audit, forensic accounting, IRS/government) needs and attach real evidence from coursework or internships, so they leave school with something concrete to show an employer.

**Deployed:**
- Worker API (Cloudflare): https://mgt3745-hw4.rchoi47.workers.dev/entries
- Page (GitHub Pages): https://reginachoi.github.io/mgt3745-final-ReginaChoi/ (deployed 2026-11-17, [docs/DEPLOY.md](docs/DEPLOY.md))

**Status (2026-12-11):** The website is deployed and I tested it with five real users. None of the five users reached the goal of having evidence for at least three skills. On the old version, 0 of 3 users saved evidence within five minutes. After I made the fixes, 2 of 2 users saved within five minutes. The guardrail held, and no personal information was entered. On 2026-12-11 I added example evidence under each skill based on the user feedback (AC-17, hand-built, [DDR-019](docs/DDR-019.md)). I think the results show problem-solution fit, but not product-market fit. ([docs/FEEDBACK.md](docs/FEEDBACK.md), [DECISION-001](docs/DECISION-001.md), [production verdict](context/EVALS.md#production-verdict))

**Hours spent:** 44.65 recorded so far: final project 13.4 (my own time, not counting Claude Code's; agent time is in each DDR), HW3 14 (mgt3745-hw3 README), HW4 12 (mgt3745-hw4 README), HW5 5.25 (tool run plus review and fixes, [docs/DDR-001.md](docs/DDR-001.md)). HW1, HW2 and HW7 weren't tracked, so the real total is higher.

## See It Work

![The product in use](docs/img/image-1.png)

## Who It Is For

An accounting student or recent graduate aiming at audit, forensic accounting, or a government role. INT-03 (a 2025 accounting graduate, currently unemployed) never figured out which skills her target career needed and graduated with no internship to point to. Career-center lists and generic advice don't connect a specific path to specific skills, and nothing she had tied coursework to evidence an employer can see. Full profiles are in [context/USERS.md](context/USERS.md).

## Run It

```bash
npm install
npm test                 # evals/: page evals run offline; Worker evals write test rows to the deployed D1 (set API=... to use another), so never run during a user session
cd worker && npx wrangler dev
```

## Rollback Runbook

Status as of 2026-12-12: **tested once, on production, steps 1, 2, 4 and 5** ([DDR-023](docs/DDR-023.md), dated note in [docs/AUDIT.md](docs/AUDIT.md)). From 04:33 to 04:35 UTC, with nobody using the site: backed up D1 (41 rows, matching `GET /entries`); rolled the Worker back to the previous version and forward again (saves from the site were unavailable for about 25 seconds); added a marked drill row (id 44) and deleted it; `npm test` 11/11 after. Step 3 was not run as a drill: every merge to `main` has redeployed Pages, so the redeploy itself is exercised, but a `git revert` on `main` has not been tried.

**Found in the drill:** the previous Worker version (`e5fc8b4f`, HW4) allows only an old Codespaces origin, not `https://reginachoi.github.io`. Rolling back past 2026-11-17 makes the page unable to save. So the "last good version" in step 2 is `dfeca5f8` or later, and a rollback to anything older must be followed by redeploying the CORS fix.

Before 2026-12-12, in my words: the rollback instructions are written, but I have not tested the Worker rollback yet. The data half was tested once: on 2026-11-12 a D1 export was restored locally with 12/12 rows (docs/DDR-003.md). I planned to run the Worker rollback before the first user session and didn't.

1. **Back up the data first:** `cd worker && npx wrangler d1 export mgt3745-entries --remote --output=backup.sql` (backup.sql is git-ignored).
2. **Roll the Worker back:** `npx wrangler deployments list`, then `npx wrangler rollback <version-id>` for the last good version (`dfeca5f8` or later: older versions block the Pages origin, see the drill note above).
3. **Roll the page back:** `git revert <bad-commit>` and push to `main`; GitHub Pages redeploys from it.
4. **Remove a bad write:** `npx wrangler d1 execute mgt3745-entries --remote --command "DELETE FROM evidence WHERE id = <id>"`, or rebuild the table from backup.sql.
5. **Check:** `npm test` passes (11/11 as of 2026-12-12) against the deployed Worker, and `GET /entries` matches the export.

## The Record

Milestone check-in items 1 to 8 are numbered in the first column.

| # | Artifact | Link |
|---|---|---|
| 1 | Problem, reframe, temporary-resolution stance, success measures | [context/PROJECT.md](context/PROJECT.md) |
| 2 | Users and jobs | [context/USERS.md](context/USERS.md) |
| 3 | Features (Kano, EARS rows, exclusions) | [context/FEATURES.md](context/FEATURES.md) |
| 4 | ADR-001 (Gate with weights) | [docs/ADR-001.md](docs/ADR-001.md) |
| 4 | Architecture diagram and Trust Boundary | [context/ARCHITECTURE.md](context/ARCHITECTURE.md) |
| 5 | RAT and Prediction Stake | [context/EVALS.md](context/EVALS.md) |
| 6 | First DDR (bolt.new, F-06) and the delegation log | [docs/DDR-001.md](docs/DDR-001.md) (2026-10-01), [docs/DDR-LOG.md](docs/DDR-LOG.md) |
| 7 | Context Scaffold Audits 1 (2026-11-12) and 2 (2026-12-11), made with the prompt file [.github/prompts/audit.prompt.md](.github/prompts/audit.prompt.md) | [docs/AUDIT.md](docs/AUDIT.md) |
| | Rest of the Context Scaffold | [context/STYLE.md](context/STYLE.md), [context/DESIGN.md](context/DESIGN.md), [context/STANDARDS.md](context/STANDARDS.md), [context/SKILLS.md](context/SKILLS.md), [context/CLAUDE.md](context/CLAUDE.md), [context/AGENTS.md](context/AGENTS.md) |
| | Pointer files and the pull request template | [AGENTS.md](AGENTS.md), [.github/copilot-instructions.md](.github/copilot-instructions.md), [.github/pull_request_template.md](.github/pull_request_template.md) |
| 8 | Sourcing Audit (HW7) and the tools ledger | [docs/SOURCING-AUDIT.md](docs/SOURCING-AUDIT.md), [context/TOOLS.md](context/TOOLS.md) |
| | Decision memo (criteria committed 2026-11-17, before deployment; resolved 2026-11-19; decided again 2026-12-11 after sessions 4 and 5: build the example evidence) | [docs/DECISION-001.md](docs/DECISION-001.md) |
| | ADR-002: each visitor sees only their own evidence | [docs/ADR-002.md](docs/ADR-002.md) |
| | Judgment eval for the real-user rows (two graders) | [docs/JUDGMENT-SESSIONS.md](docs/JUDGMENT-SESSIONS.md) |
| | Real-user feedback (5 sessions: 3 on 2026-11-18, 2 on 2026-12-11) and raw query output | [docs/FEEDBACK.md](docs/FEEDBACK.md), [docs/audit-evidence/](docs/audit-evidence/) |
| | Deployment notes | [docs/DEPLOY.md](docs/DEPLOY.md) |
| | Code evals (`npm test`; 11/11 with the AC-17 eval) | [evals/page.test.js](evals/page.test.js), [evals/worker.test.js](evals/worker.test.js) |
| | Decision-metric queries | [evals/queries/](evals/queries/README.md) |
| | Worker (backend) and D1 schema | [worker/src/index.js](worker/src/index.js), [worker/wrangler.toml](worker/wrangler.toml), [worker/schema.sql](worker/schema.sql) |
| | AC-17 example evidence, hand-built by me (Must-be F-03) | [docs/DDR-019.md](docs/DDR-019.md) |
| | Self-review with Homogenization Check (2026-12-11) | [docs/SELF-REVIEW.md](docs/SELF-REVIEW.md) |

**Dating note.** The final-project RAT and Prediction Stake in context/EVALS.md were first committed on 2026-11-12. That's after F-01, F-03 and F-06 were built (HW3 to HW5, carried in by commit `3ca78d7`) but before the deployment build and the real-user sessions they predict. The HW5 Stake for the F-06 delegation was committed before that build (2026-10-01 in the HW5 repo).

## AI Use

Claude Code (Claude Opus 5.5) helped run the HW7 Sourcing Audit and port HW5 into this repo, logged in [docs/DDR-003.md](docs/DDR-003.md). bolt.new generated the first version of F-06 (the export) in HW5, and I reviewed and fixed it before keeping it ([docs/DDR-001.md](docs/DDR-001.md)). Claude Code also pulled the Module 12 save log, wrote up my session notes, fixed the double save, built the session 2 fixes and the page evals, and drafted the RAT verdict and the DECISION-001 resolution from the raw data ([DDR-007](docs/DDR-007.md) to [DDR-010](docs/DDR-010.md)). The user sessions, the disappointment answers and the choice of what to build were mine. GitHub Copilot helped write the HW4 Worker and D1 backend ([docs/DDR-002.md](docs/DDR-002.md)). Google AI Studio was tried for F-06 but errored before producing code. In HW6 it did build a feature for the team problem, but none of that code is in SkillPath. ChatGPT (GPT-6) was the second grader for the real-user judgment eval; it didn't build anything ([DDR-012](docs/DDR-012.md)). After the check-in feedback, Claude Code added the `/entries` rows to the Trust Boundary, gathered the Audit 2 facts, made the mechanical Audit 2 fixes (CSS color tokens, TOOLS, SKILLS, ARCHITECTURE), wrote up sessions 4 and 5 from my notes, and typed my own confirmation lines, verdicts and write-ups into the docs word for word ([DDR-014](docs/DDR-014.md) to [DDR-018](docs/DDR-018.md), [DDR-020](docs/DDR-020.md), [DDR-021](docs/DDR-021.md)). The confirmations, the Audit 2 verdicts, the production verdict, the DECISION-001 decisions and the self-review are mine. I hand-built AC-17, the example evidence under each skill, in Codespaces; Claude Code explained the pattern and I wrote the examples and the code ([DDR-019](docs/DDR-019.md)). The details and verification are in [docs/DDR-LOG.md](docs/DDR-LOG.md).
