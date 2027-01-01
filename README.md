### Hi, I'm Manuel 👋

I build open tools for comparing AI models, for working with coding agents, and indexes of what the open-source world is actually adopting.

**AI model rankings**

- [**my-ai-leaderboard**](https://github.com/manuelpaulo/my-ai-leaderboard): publish your own AI model ranking as a website, judged blind, in an open format. No install needed: [start from the template](https://github.com/manuelpaulo/my-ai-leaderboard-template).
- [**airankingaggregator.com**](https://airankingaggregator.com) ([code](https://github.com/manuelpaulo/ai-ranking-aggregator)): personal rankings side by side on shared scales, with community votes.

**Coding agents**

- [**already-been-built**](https://github.com/manuelpaulo/already-been-built): already been built? Don't reinvent the wheel: check before your agent builds it. Agent skill for Claude Code, Codex, Cursor and more.
- [**pause**](https://github.com/manuelpaulo/pause): one plan before your coding agent's first source-code edit. Claude Code plugin implementing the PAUSE paper.
- [**agent-receipt**](https://github.com/manuelpaulo/agent-receipt): a visual receipt of a coding-agent session — where the quota, context and time actually went. Local, no telemetry, no API key.
- [**toolvisor-lite**](https://github.com/manuelpaulo/toolvisor-lite): speculative tool execution for agents — writes stay in a private session log until you commit them ([arXiv:2612.17637](https://arxiv.org/abs/2612.17637)).
- [**skill-chunk-audit**](https://github.com/manuelpaulo/skill-chunk-audit): find the chunks of a skill that help, hurt or just take up space ([arXiv:2612.15898](https://arxiv.org/abs/2612.15898)).

**Awesome lists & indexes**

- [**awesome-mitnc**](https://github.com/manuelpaulo/awesome-mitnc): who adopted MITNC — MIT + No Capture (1.1, conduct-based, no company named) and the original 1.0 — 4,274 adopters indexed, 989 on 1.1 (692 confirmed).
- [**awesome-skydive-alternatives**](https://github.com/manuelpaulo/awesome-skydive-alternatives): open-source alternatives to OpenAI Skydive — 969 projects indexed, 42 compared in detail.

**Playable demos**

- [**world-before-pixels-lite**](https://github.com/manuelpaulo/world-before-pixels-lite): stage the physics before you generate the video — build a tiny physical scene, simulate what actually happens, export a control video + prompt pack. [▶ Live demo](https://manuelpaulo.github.io/world-before-pixels-lite/) ([arXiv:2612.37228](https://arxiv.org/abs/2612.37228))

- [**busy-agents-lab**](https://github.com/manuelpaulo/busy-agents-lab): hide classic psychology experiments inside an AI agent's workday and watch it act human. [▶ Live demo](https://manuelpaulo.github.io/busy-agents-lab/) ([arXiv:2612.39769](https://arxiv.org/abs/2612.39769))

- [**musicgo-lite**](https://github.com/manuelpaulo/musicgo-lite): compose music like a Go player — every note is a move with a live win-rate; branch, listen, rewrite the weakest passage. [▶ Live demo](https://manuelpaulo.github.io/musicgo-lite/) ([arXiv:2612.41009](https://arxiv.org/abs/2612.41009))

**Papers without code, implemented** (Claude Code plugins and agent skills, each tested with real runs)

- [**claude-code-subtract**](https://github.com/manuelpaulo/claude-code-subtract): give Claude Code only the tools your project uses ([arXiv:2612.08852](https://arxiv.org/abs/2612.08852)).
- [**just-the-fix**](https://github.com/manuelpaulo/just-the-fix): your coding agent writes too much code; ask for the minimal change ([arXiv:2612.04613](https://arxiv.org/abs/2612.04613)).
- [**check-the-claim**](https://github.com/manuelpaulo/check-the-claim): "nothing calls it anyway"? Your agent checks before acting ([arXiv:2612.01056](https://arxiv.org/abs/2612.01056)).
- [**slop-monitor**](https://github.com/manuelpaulo/slop-monitor): clean up when the diff grows, not once at the end ([arXiv:2612.01914](https://arxiv.org/abs/2612.01914)).
- [**skill-shape**](https://github.com/manuelpaulo/skill-shape): check a SKILL.md for the parts that make it work ([arXiv:2612.12725](https://arxiv.org/abs/2612.12725)).
- [**repro-first**](https://github.com/manuelpaulo/repro-first): reproduce the bug before the fix, run it again after ([arXiv:2612.12229](https://arxiv.org/abs/2612.12229)).
- [**handoff-receipt**](https://github.com/manuelpaulo/handoff-receipt): subagent reports that say what actually ran ([arXiv:2612.13980](https://arxiv.org/abs/2612.13980)).
- [**fail-closed**](https://github.com/manuelpaulo/fail-closed): security hooks that block when they break ([arXiv:2612.16477](https://arxiv.org/abs/2612.16477)).
- [**rebill-check**](https://github.com/manuelpaulo/rebill-check): find the context your coding agent paid for twice ([arXiv:2612.11850](https://arxiv.org/abs/2612.11850)).
- [**check-your-notes**](https://github.com/manuelpaulo/check-your-notes): notes are records, not sources ([arXiv:2612.11030](https://arxiv.org/abs/2612.11030)).
- [**gate-diff**](https://github.com/manuelpaulo/gate-diff): did that edit weaken your safety gate? Test behaviour, not presence ([arXiv:2612.08369](https://arxiv.org/abs/2612.08369)).
- [**escrow-hook**](https://github.com/manuelpaulo/escrow-hook): after untrusted reads, your agent only acts on targets you named ([arXiv:2612.15274](https://arxiv.org/abs/2612.15274)).
- [**review-by-exception**](https://github.com/manuelpaulo/review-by-exception): agents write code faster than you can review it; review the checks instead ([arXiv:2612.01434](https://arxiv.org/abs/2612.01434)).
- [**no-detour**](https://github.com/manuelpaulo/no-detour): once an action is denied, its effect stays denied, whatever the tool ([arXiv:2611.37500](https://arxiv.org/abs/2611.37500)).
- [**rule-wording**](https://github.com/manuelpaulo/rule-wording): same rule, different wording, 72% vs 17% compliance; lint your AGENTS.md and CLAUDE.md ([arXiv:2611.04367](https://arxiv.org/abs/2611.04367)).
- [**review-trail**](https://github.com/manuelpaulo/review-trail): review notes from the agent's own session, with its claims checked against the record ([arXiv:2611.40622](https://arxiv.org/abs/2611.40622)).
- [**judge-flip**](https://github.com/manuelpaulo/judge-flip): counterfactual evidence audit for LLM judges: swap the decisive evidence, does the verdict flip? ([arXiv:2612.06967](https://arxiv.org/abs/2612.06967)).
- [**option-order**](https://github.com/manuelpaulo/option-order): shuffle the options and the answer changes; flip rate × positional skew for multiple-choice evals ([arXiv:2610.20993](https://arxiv.org/abs/2610.20993)).
- [**flip-retention**](https://github.com/manuelpaulo/flip-retention): sycophancy without an answer key: do flips under pushback persist? ([arXiv:2612.10749](https://arxiv.org/abs/2612.10749)).
- [**anchor-check**](https://github.com/manuelpaulo/anchor-check): act on an LLM decision only when an independent check agrees; escalate the rest; replay any decision ([arXiv:2611.25818](https://arxiv.org/abs/2611.25818)).
- [**flag-act-gap**](https://github.com/manuelpaulo/flag-act-gap): asked if a tool result is correct the model says CORRUPTED, then uses it anyway ([arXiv:2612.04866](https://arxiv.org/abs/2612.04866)).
