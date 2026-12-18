# DoraHacks BUIDL — copy fields (Cortensor Hackathon #5)

URL: https://dorahacks.io/hackathon/2418/detail  ·  Deadline: 2026-12-18 23:59 PT = 2026-12-19 13:29 IST

## Name
ReproMinion

## One-line tagline
Turn a GitHub bug report into a runnable failing test — an OpenMinion 0.1 SDK agent.

## Description (paste)
ReproMinion is an OpenMinion 0.1 SDK agent that takes a GitHub issue, drafts a minimal
reproduction as a structured `ReproPlan`, runs it in a clean sandbox against the exact
pinned package version, and returns a deterministic verdict — REPRODUCED / NOT_REPRODUCED /
INCONCLUSIVE — with `repro.py`, `REPORT.md` and `verdict.json`. A publish-comment tool is
approval-gated and never auto-posts.

Real-model evidence: openminion/openminion#1219 → REPRODUCED on openminion==0.1.27
(TokenRouter deepseek/deepseek-v4.1-flash-1214-free, planner 199.9 s → 50-line repro →
sandbox exit_code=1 in 7.5 s → deterministic re-run identical). pytest: 85 passed, 1 skipped.

OpenMinion building blocks exercised: Agent + @tool scopes + forced_tools, structured output,
sessions, memory, skills (`issue-reproduction`), bounded verifier subagent (delegation),
approval callback, streaming progress, ProviderError fallback, doctor diagnostics.

Building-block findings (independent 0.1.27 audit): 5 defects, 3 filed as issues
#1242 / #1243 / #1244, all three with fix PRs #1251 / #1250 / #1249 (plus `setup --json`
rejected outside `--list-providers`, and `run --image <missing>` reporting an internal
FileNotFoundError; "what worked well" list included).

## Links
- GitHub: https://github.com/gopanihitansh5-collab/reprominion
- PR (community-projects): https://github.com/cortensor/community-projects/pull/238
- Demo video (1:49): https://github.com/gopanihitansh5-collab/reprominion/blob/main/docs/demo/reprominion-demo.mp4
- Issues: #1242 #1243 #1244  ·  Fix PRs: #1249 #1250 #1251

## Tracks / tags
agentic · openai-checkbox-not-relevant · sdk · Python · OpenMinion 0.1

## Team
@gopanihitansh5-collab (Raj) — solo
