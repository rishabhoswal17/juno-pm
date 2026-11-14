# Prototype · Juno

> Module 2 · Prototype the Idea Worth Building. The working build that tests your idea, made with your build tool of choice.

## Prototype link

https://claude.ai/artifact/HQ2zidYeYwWdS5YEcTdMTh

## What it demonstrates

**Monday Signal Digest (Insights + Automation, Juno's Signal Synthesis pillar).** Juno takes a week of scattered signals (55 synthetic: Jira tickets, Slack, call notes, NPS, usage metrics) and drafts a one-page Notion digest. The digest ranks the top themes by impact on RocketShip's Q4 goals, cites a source for every claim, labels each point Observed or Inferred, and holds back anything ambiguous or contract-related. Nothing is published until the PM clicks **Approve & publish**. Juno drafts, and the PM decides.

## Debrief

- **What worked:** The guardrails from the skill file show up on the page. Each claim has a source, observed and inferred points are labelled, ambiguous signals get a "Needs clarification" flag, and contract-related signals are handed to the PM. The "Needs PM decision" section makes it clear what Juno must hand back. Evaluating v0.1 against the skill file found gaps in both: an unclear 10-signal rule, no goals to rank against, and no way for Juno to tell the PM a draft was ready. All three were fixed in v0.2.
- **What broke / felt like a toy:** The data is synthetic and hard-coded, so the prototype shows what the output looks like, not whether Juno can produce it. Ranking "by impact" only works because I wrote the goals in; real data would be messier. "Send back to Juno" and the decision checkboxes don't do anything. A clean dataset never puts pressure on the hardest rules, such as the minimum signal count, conflicting signals and ambiguity.
- **What I'd change next pass:** Run the skill file on 10–20 real-shaped, conflicting signals and check whether Juno follows its own rules. Make "Send back to Juno" capture PM edits so the skill file can be revised from them. Replace the placeholder goals with real ones and test whether the ranking changes.
