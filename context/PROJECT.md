# PROJECT

Status: ACTIVE. Final-project sections (the first four below) added 2026-11-12. The HW1 to HW3 sections underneath stay as written, so the history of the reframe is visible.

## Problem, in one sentence (final project)

Accounting students aiming at judgment-heavy careers like audit, forensic accounting, or the IRS can't tell which skills that path needs, and they graduate without proof they built any of them.

## Reframe

- **Original framing (HW1):** "AI is going to take accounting jobs, so how do I prepare?" This came from friends and church members telling me to switch majors.
- **Reframe (HW3, after INT-03):** the problem is skill clarity and proof, not AI. INT-03, a 2025 accounting graduate aiming at audit, said flatly that AI didn't change how she prepared. What she lacked was knowing which skills to build, plus any experience to point to.
- **Why the reframe is the better problem:** it's the one a real target user described. It's also one I can do something about in six weeks: show the skills for a chosen path and make the student attach real evidence. "Will AI take accounting jobs" isn't something any product can answer.

## Temporary-resolution stance

This is a wicked problem, so SkillPath is a temporary resolution, not a solution. It doesn't decide which skills will matter in ten years. It makes the current guess visible and checkable for one student at a time. It's **good enough for now** if a student leaves with at least three skills on their path backed by real evidence (the HW3 Adequacy Sketch below, applied to users instead of me). I'll **revisit** if any of these happen:
- the RAT is refuted (students see the skills but don't attach evidence; see EVALS.md);
- someone working in audit or forensic accounting says a path's skill list is wrong;
- users need private evidence, which the shared D1 table can't give them (ADR-001 reversal trigger).

## Success measures

- **Outcome:** the number of real users (out of at least 3 observed) who end with **3 or more skills marked Evidenced** on their chosen path. Baseline: 0, since INT-03 had no evidence tied to any skill. Target by Dec 14: at least 2 of 3. Measured from the D1 export, counted per user.
- **Leading indicator:** the number of users who save **at least one piece of evidence within 5 minutes** of opening the page in their first observed session, with no help from me. Target: at least 2 of 3. Observed and timed, recorded in docs/FEEDBACK.md.
- **Guardrail:** the evidence table is shared and anyone with the URL can read it (ADR-001), so **0 entries may contain a real name, email, student ID, or grade**, checked in the D1 export after every session. Also **0 lost saves**: the page never shows "Evidenced" for a save that doesn't appear in `GET /entries`. One violation of either stops user sessions until it's fixed.

**Confirmed by me (2026-12-11):** I think the targets were reasonable because they gave me a way to see if the tool was actually working. I would keep all three. The 3-skill and 5-minute targets show whether students are using the tool, and the zero personal-data target is important because other people can see the saved evidence.

## Candidate Problem

I am concerned about how artificial intelligence is going to affect the field of accounting as well as future job opportunities for newly graduated students like myself. A few friends and church members have suggested that I should change my major because they think AI will take over accounting jobs, and hearing this repeatedly from people I trust has made me question how accounting students can actually prepare for a future that is so uncertain.

## Wickedness Test

*Hard to formulate a problem statement: Since AI will affect many different aspects of accounting, and nobody knows for sure what exactly is going to happen in the future in terms of development of the field, it is not easy to formulate a single concise problem statement.

Solutions are good or bad, not true or false: Solutions, such as learning AI and data analytics, having a minor in a related area, or concentrating on areas that require a lot of judgment in accounting, are not right or wrong in absolute terms. They can fit very well in one person's career plan, but not in someone else's, depending on what position or company the student works for.

No immediate or ultimate test: One cannot be sure today if a student's preparation is working or not. Today, a student can prepare themselves for using AI tools, but it might happen that the skills employers value will be different in five or ten years. We won't know for some time if this approach was good or not.

May be a symptom of another problem: The problem in question might have nothing to do with AI per se. These might be bigger trends that are changing, and they would change anyway regardless of AI, only much faster with the use of AI.*

**Verdict: This is a wicked problem.**

## Three Framings

**Framing A (the obvious one):** How can I, as an accounting major with a Fintech minor, make sure the entry-level bookkeeping and data-entry skills I am currently learning do not become outdated by the time I graduate and start applying for jobs?

**Framing B (stakeholder shift):** What skills should public accounting firms and government agencies like the IRS actually be looking for in new graduates, if routine bookkeeping tasks are increasingly automated?

**Framing C (goal shift):** How can I build toward a long-term goal like forensic accounting or a role at the IRS, where judgment and investigation matter more than routine data entry, so that my career is not defined by whichever entry-level tasks AI happens to automate first?

## Commit and Justify

**Chosen framing: Framing C**

**Why:** For me, Framing C makes more sense because my goal is not simply to avoid AI taking over accounting jobs in general, it is to build toward a specific career in forensic accounting or a role at the IRS, where judgment, investigation, and interpreting numbers matter more than routine data entry. Students cannot fully control how technology changes the workplace, but I can control which direction I grow in. This framing does not assume that switching majors or avoiding AI is the right response. Instead, it focuses on developing toward a role where the skills AI is least likely to replace, judgment, ethics, and investigation, are the ones that matter most.

**What this framing makes invisible:** This framing will likely make it hard to see that certain accounting jobs, such as basic bookkeeping roles, will be made outdated rather than altered. Because it focuses on my own long-term goal, it may not address broader problems, such as employers cutting entry-level positions across the industry or universities changing their accounting curriculum. In addition, it places most of the responsibility on me to grow toward a specific role, which means the responsibility of firms, professional associations, or certification bodies in defining what an accounting career actually requires may be overlooked. Finally, because forensic accounting and government roles like the IRS are still a specific and somewhat narrow path, this framing may not be as useful for accounting students who do not share that same goal.

## Oath Check

**The tool I already assumed:** Initially, I thought that the use of AI technologies like generative AI would be one of the solutions to the problem, along with training accounting students in technical and AI skills.

**What would have to be true for it to be justified:** For this tool to be justified, accounting students would actually need AI and technical skills to succeed in the careers they want. Employers would also have to value these skills, and learning them would have to help students become more adaptable rather than simply giving them unnecessary skills to deal with. I should not assume that AI education is the answer just because AI is part of the problem.

## Adequacy Sketch

Good enough for now means completing one informational interview with someone in a judgment-heavy accounting-adjacent role by a set deadline, and being able to point to evidence of active development in at least three judgment-heavy skills (for example, a specific class assignment, a case competition, or a documented practice case), rather than only being able to name the skills in the abstract. I would know this point has been reached when I can produce that evidence on request, the same way forensic accounting requires evidence rather than an assertion that "controls are adequate." An unmeasurable version of this sketch, such as "feeling prepared," would not satisfy it; a dated interview held and three skills with attached proof would.

## AI Use Note

On HW1, I used Google AI to check if I was answering correctly. The Adequacy Sketch above was rewritten in HW3 with Claude's help to satisfy HW1 feedback asking for a checkable, deadline-bound standard instead of a vague one ("controls are adequate" without proof); the standard I set (one informational interview, three skills with attached evidence) is my own choice.