# Settings where safe Pareto improvements / surrogate goals go very badly

Supporting material for the LessWrong post *Against surrogate goals* (LessWrong, Dec 2026).

Kovařík's [*Formalizing Objections against Surrogate Goals*](https://www.lesswrong.com/posts/K4FrKRTrmyxrw5Dip) ends by asking: "Can we find a setting, similar to the 'bandits become farmers' setting, where SPI makes things very bad?" This repo is an LLM-assisted attempt to answer that.

## Protocol

1. **Meta-instruction (June, human):** "Go go gadget subagents. Use random worldbuilding terms in prompt as a source of heat."
2. **Object-level protocol (Claude Code, Claude Opus):** Claude wrote a brief (full text at the bottom of `brainstorm.md`) listing the source papers, the known objections (so restatements could be flagged as not new), and a fixed output format: setting, mechanism, analogue, novelty, weakest link.
3. **Four independent subagents** each got the brief plus four random worldbuilding seed terms (e.g. *famine-granary*, *dream-courier*) as a source of variety.
4. **Triage (Claude):** clustered the candidates and re-checked the key payoff arithmetic against Kovařík's table M.
5. **Follow-up models (Claude, at June's request):** formalised the raiders, harm-first and signalling candidates (`models.md`).

## Files

- `brainstorm.md`: Claude's triage, the four raw subagent reports, and the brief.
- `models.md`: raiders who can't be told apart from pure threateners; harm first, then sell relief; real threats as a costly signal; "just don't give in to threats".

## Status

Everything here is model-generated. Arithmetic marked [checked] was redone by hand; the reasoning has not been independently verified. Treat it as a candidate list, not results.

## Sources

- Baumann (2017), [Using surrogate goals to deflect threats](https://longtermrisk.org/research/using-surrogate-goals-deflect-threats/)
- Kovařík (2021), [Formalizing Objections against Surrogate Goals](https://www.lesswrong.com/posts/K4FrKRTrmyxrw5Dip)
- Oesterheld (2024), [A gap in the theoretical justification for surrogate goals and safe Pareto improvements](https://casparoesterheld.com/2024/07/28/a-gap-in-the-theoretical-justification-for-surrogate-goals-and-safe-pareto-improvements/)
- Oesterheld et al. (2026), [Implementing surrogate goals for safer bargaining in LLM-based agents](https://arxiv.org/abs/2604.04341)
- CLR, [Safe Pareto Improvements Research Agenda](https://longtermrisk.org/safe-pareto-improvements-research-agenda/)
