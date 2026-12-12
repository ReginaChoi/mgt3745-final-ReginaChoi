# Self-Review

| Criterion | Evidence (link) | What I would improve |
|---|---|---|
| Specification | [PROJECT.md](../context/PROJECT.md) (reframe, outcome, leading indicator, guardrail); [USERS.md](../context/USERS.md) (job statements); [FEATURES.md](../context/FEATURES.md) (EARS rows, Kano, exclusions) || I would get feedback from more accounting students before deciding which features to include. |
| Architecture | [ADR-001](ADR-001.md) (Gate, negative consequence, reversal trigger); [ADR-002](ADR-002.md) (trigger hit after real users); [ARCHITECTURE.md](../context/ARCHITECTURE.md) (diagram, Trust Boundary) || I would make the privacy limits clearer and find a better way to separate each user's evidence. |
| Implementation | [Live page](https://reginachoi.github.io/mgt3745-final-ReginaChoi/); F-01 and F-03 hand-built ([FEATURES.md](../context/FEATURES.md)); [worker/src/index.js](../worker/src/index.js); session 2 fixes AC-14 to AC-16 ([DDR-010](DDR-010.md)) || I would add examples under each skill so students know what they can write. |
| Delegation | [DDR-LOG.md](DDR-LOG.md) (every DDR, committed before its edits); [DDR-001](DDR-001.md) (bolt.new, net hours and crossing) || I would keep better track of which parts I completed myself and which parts I used AI for. |
| Verification | [EVALS.md](../context/EVALS.md) (RAT, Stake, code evals, judgment eval, error log, verdicts); [JUDGMENT-SESSIONS.md](JUDGMENT-SESSIONS.md) (second grader); [evals/queries/](../evals/queries/) || I would test the website with more users to see if the changes actually help. |
| Communication | [README.md](../README.md); [DEPLOY.md](DEPLOY.md); [AUDIT.md](AUDIT.md) (two dated audits); [.github/prompts/audit.prompt.md](../.github/prompts/audit.prompt.md) (prompt file used) || I would keep the README and other project files updated whenever I make changes. |
| Craft | [DESIGN.md](../context/DESIGN.md); [FEEDBACK.md](FEEDBACK.md) (real users by role, disappointment answers); [DECISION-001](DECISION-001.md) || I would make the skill names and instructions easier to understand. |

## Homogenization Check
What about this deliverable could AI not have generated without you? Point to evidence: the Gate decisions, DDR rationale, the RAT, your real users, your decision memo.

I used feedback from all five real users to make decisions about my project. I first decided to fix the problems from session 2 instead of adding example evidence. After session 4, I decided to add examples because the user was still unsure what to write for two of the skills. I included my reasoning in DECISION-001 and EVALS.md. I also reviewed the Audit 2 results and identified which files needed to be updated. These decisions came from my own user testing and the problems I noticed while people were using my website.

Evidence: [FEEDBACK.md](FEEDBACK.md) (five users), [DECISION-001](DECISION-001.md) (both decisions and the deviation notes), [EVALS.md](../context/EVALS.md) (my confirmation lines and production verdict), [AUDIT.md](AUDIT.md) (my Audit 2 verdicts), [DDR-019](DDR-019.md) (AC-17, kept human).
