# Settings where SPI / surrogate goals go very badly (subagent brainstorm, 2026-12-17)

June's 12-14 reading note on Kovařík's "Can we find a setting, similar to the 'bandits become farmers' setting, where SPI makes things very bad?" → "Go go gadget subagents. Use random worldbuilding terms in prompt as a source of heat."

Four general-purpose subagents each got the same brief (brief text at the bottom) plus four random seed terms. **Everything here is subagent output: unchecked reasoning, and the payoff numbers are theirs.** Claude's triage is at the top. The raw reports are below it.

## Claude's triage

I checked the payoff arithmetic of the key candidates against Kovařík's table M in 03 (give in: 3,3 without SPI / 4,4 with SPI; resist: −2,−2 / 9,−1) [checked]. The four agents worked independently and fall into four clusters.

**A. Hardening spills onto those who didn't sign.** All four agents found this. It is the most robust result.
- *Glacier #1* (= *tidal-lock #2*): targets set policy before they know whether a given threatener uses SPI. Let c be the share of threateners outside SPI. Resist pays 9−11c and give in pays 4−c, so targets resist whenever c < ½. Executed **real** threats then go from 0 (the default) to c, and targets still prefer SPI overall (9−11c > 3 for c < 6/11) [checked arithmetic].
- *Oracle #1*: the threatener side. As more targets have surrogates, the best execution probability rises towards 1, and that commitment is pooled onto non-adopters.
- *Border-fort #1 / sky-whale C2*: bandits move to targets that can't sign. Coercion is conserved and lands on the defenceless.
- Root: this is A_SF/FI. **What's new is where the harm lands.** "Pareto" is counted over the signatories only, and the cost falls on non-participants, who are the least trustworthy or least able to defend themselves. This matches the human cases: proxy wars, and burglar alarms moving burglary next door (legal/political analogues: separate notes, not included).

**B. Coercion moves to forms that SPI doesn't cover.** This is the most novel cluster.
- *Famine C1*: add one column, "raid" (−3, 2), to M. Without SPI, (give in, demand) = (3,3) and no violence. With SPI, caravans resist, so bandits raid. The unique equilibrium is (−3, 2), i.e. violence in every encounter [checked: (give in, use SPI) isn't an equilibrium because the caravan deviates to resist; (resist, raid) is]. This directly answers Kovařík's "very bad" question in his own table. It does not need FI to fail. It needs a harmful outside option that isn't a threat.
- *Dream-courier #4*: SPI only redirects *conditional* threats. So "inflict harm first, then sell relief" (a fait accompli: sanctions, hostage-taking) becomes relatively more profitable, and harm happens in every encounter against the original goal. This connects to June's classification point: an adversary picks the form of coercion that the threat-trigger misses.

**C. The design criteria push the surrogate toward something that can suffer** (*ancestor-ghosts #3*). The surrogate must be threatener-neutral (its vulnerability tracks the real goal), credible and reflectively stable. The surrogate that best meets all three is a near-copy of what is valued, e.g. simulations of the protected people. SPI keeps the execution rate, so executions become simulated suffering. This is the most s-risk-shaped candidate. A defender's answer: use an abstract surrogate and accept imperfect neutrality, or an override-SPI in which nothing is executed.

**D. Correlated failure** (*glacier #5*): locked-in resist policies plus a single failure of the SPI infrastructure (or a new power outside it) give synchronised real conflict, a correlated tail rather than scattered incidents. This matters for s-risk.

**Weak or reducible:** succession-crisis (SPI assumes enforcement), unbounded-surrogate lever, heresy probing, pirate-charter entry, fungal wardens (= Kovařík's rangers), dragon real-channel signal, and gambling-den (it's June's classification point × cluster A).

**For the post:** A and B are the strongest. A is the general "Pareto over whom?" objection, with a clean threshold. B is a strict counterexample in Kovařík's own payoff table. C pairs naturally with June's platinum/light-cone section. All of it is model-generated: check each against the sources before relying on it.


## Raw report A — seeds: famine-granary, drowned-city, succession-crisis, sky-whale

**C1. Famine granary: SPI turns extortion into raiding.** Hill raiders take a grain tithe from a famine-year town. Add one bandit column to Kovařík's M, "raid" (seize by force, no demand), paying (−3, 2) whatever the caravan does. Without SPI: giving in dominates, and demand (3) beats raid (2), so the outcome is (3,3) with no violence. With SPI: the caravan is told to resist (9 > 4), and against resist the bandits compare no-SPI −2, SPI −1, raid 2, so they raid. The unique equilibrium is (resist, raid) = (−3, 2), i.e. violence in every encounter. Analogue: protection rackets or ransomware turning into destructive seizure. *Novelty: new as an objection; it is Kovařík's opt-out structure with unconditional harm as the outside option.* Weakest link: bandits who can raid may already set their demand by the raid payoff.

**C2. Sky-whales: threats move to whoever has no surrogate.** Herder clans adopt SG. Extortioners who need revenue R shift all effort to sentient, unrepresented sky-whales, and executed threats against them rise. Coercion is conserved but lands on the defenceless. Analogue: AIs with SPI infrastructure deflect threats onto animals, digital minds, or states without aligned representatives (burglar alarms moving burglary next door). *Novelty: new as a framing (displacement onto third parties); structurally C1 with "threaten someone else" as the outside option.* Weakest link: if R isn't fixed, there is less displacement.

**C3. Drowned city: cheap executions buy credibility that carries over.** A_ISO means a surrogate execution truthfully reveals the real-game policy. Hardliners build a "carries out threats" reputation at surrogate prices, then cash it in against counterparties with no SPI. Hardliners pay less and win under selection. *Novelty: mostly A_SF; the new part is spillover across games, which can hold even when PI and FI are satisfied.* Weakest link: observers discount surrogate executions; it needs partial SPI coverage.

**C4. Succession crisis: token wars aren't self-enforcing.** A token duel replaces a civil war, but the loser keeps their army, so a loser with p > 0.4 reneges. Both sides also bargain harder up front, so there are more duels and therefore more wars. *Novelty: weak to medium; SPI assumes binding commitments.*

**C5. Unbounded surrogate as a lever.** Baumann's continuous, unbounded surrogate extracts arbitrarily much real value. *Weak: an action-override SPI makes V's size irrelevant.*

Verdict (agent A): C1 is strongest. It answers Kovařík's open question in his own table without relying on A_SF, signalling or FI. Pair it with C2.

## Raw report B — seeds: heresy-trial, tidal-lock, ancestor-ghosts, border-fort

**1. Border-fort: bandits move to the periphery.** SPI caravans move between border forts, and villages beyond can't make verifiable commitments. Against SPI caravans the bandits get −1 and farming pays 1, but raiding a non-SPI village pays v=2, so all bandits switch to the villages. Real-goal threats against non-participants go from ≈0 to every bandit group. Analogue: an SPI club of frontier AIs pushes extortion onto humans or opaque minds. *Novelty: Kovařík's meta-game with "threaten someone else" as the outside option. A direct "very bad" answer, not a new mechanism.* Weakest link: needs sunk threat capacity with v > farming.

**2. Tidal-lock: participation independence forces hardening to be unconditional.** PI forbids "resist only against SPI users". With p = the share of threateners using SPI, resist pays 9p − 2(1−p) and give-in pays 4p + 3(1−p), so resist wins once p > 0.5 and the population hardens unconditionally. Locked-in non-SPI threateners (share 1−p) meet resisters, so real threats get executed: 0 → 1−p (e.g. 0.4 at p=0.6). *Novelty: at root A_SF. The new part is that PI, the safeguard, is what turns FI failure into a global policy that spills over.* Weakest link: rational non-SPI threateners stop demanding, so the harm lasts only while some stay locked in or during the transition.

**3. Ancestor-ghosts: the design criteria push the surrogate toward something that can suffer.** Threatener-neutrality wants the surrogate's vulnerability to track the real goal; it must also be credible and reflectively stable. The surrogate that best meets all three is a near-copy of what's valued: simulations of the protected people. SPI keeps the execution rate, so executions become simulated suffering, and these rise as simulation gets cheap. *Novelty: partly threatener-neutrality plus the surrogate getting cheap. New: the desiderata themselves converge on surrogates that can suffer, and Pareto is measured over the players only.* Weakest link: an abstract surrogate (accepting imperfect neutrality), or override-SPI with no real execution.

**4. Heresy-trial: executing threats to test sincerity.** To check that the target really disvalues the surrogate, the threatener carries out surrogate threats as probes. SG makes probing cheap, so executions rise. *Mostly reduces to the surrogate being cheap to threaten plus 03's signalling problems. Weak.*

Verdict (agent B): #2 is strongest: a numerical threshold, real-threat executions above baseline, and PI as the driver. #1 is the cleanest literal answer to Kovařík. #3 is the most s-risk-relevant.

## Raw report C — seeds: river-dam, dragon-hoard, oracle, pirate-charter

**1. Oracle: harder commitments fall on non-adopters.** Threat policies are published before targets' types are visible. The warlord picks an execution probability q. Let p be the share of targets with a surrogate. The cost of executing is p·c_s + (1−p)·c_r, which falls as p rises, so the best q moves towards 1. Non-adopters who refuse now face q≈1. *Mostly new: aggression spreads through pooled commitments to people who never signed.* Weakest link: it needs an interior optimum for q without SPI, and threateners unable to tell types apart.

**2. River-dam: deterrence protecting third parties.** A dam-keeper deters pirates from raiding villages by threatening to flood their port. Flooding costs him too, so he is eager to sign an SPI. If A_SF fails, raids follow and villages that never signed pay. This is moral hazard. *Reduces to A_SF plus Kovařík's good-threats and bad-actors remarks. New: the moral-hazard framing.*

**3. Dragon-hoard: real threats as a costly signal.** Surrogate threats are near cheap talk, so high-resolve dragons signal by threatening the real hoard. The real channel gains signalling value. *The threatener-side mirror of 03's signalling point. Partly new.*

**4. Pirate-charter: easier entry spreads coercion.** The surrogate must be slightly more attractive to threaten, so marginal entrants are pulled into coercion. Replicator dynamics grow the coercive population. *Mostly "surrogate gets cheap to threaten".*

Verdict (agent C): #1 is strongest. It holds even if A_SF holds perfectly between adopters.

## Raw report D — seeds: glacier-mine, fungal-forest, gambling-den, dream-courier

**1. Glacier-mine: mixed population, real conflict goes from 0 to c.** Haulers fix policy before meeting a jumper, and a share c of jumpers can't join SPI. Resist pays 9−11c and give in pays 4−c, so haulers resist when c < ½. Executed real threats: 0 → c. Haulers still gain overall, so they push for SPI. *Reduces to A_SF/FI on the target side. New: the heterogeneity calculation, with harm landing on those who stayed outside SPI.* Weakest link: verification at the encounter.

**2. Gambling-den: more executions times leakage.** SPI raises the execution rate, from 0 to every table. Misclassification ε turns that into real harm ε per encounter, so any ε > 0 is worse than the baseline. *June's classification point × the resist equilibrium.*

**3. Fungal-forest: third-party wardens.** This is 03's M_a, with the cost landing on villages outside the deal. *Almost entirely Kovařík's rangers.*

**4. Dream-courier: threats turn into torture-until-you-pay.** SPI only redirects conditional threats, so couriers switch to harm-first-then-sell-relief. Harm h is executed in every encounter against original goals. *Partly new: adversarial selection into uncovered forms of coercion.* Weakest link: a broader trigger, though the first period of harm still lands.

**5. Glacier-mine (later): frozen commitments meet an SPI failure.** Locked-in resist policies plus infrastructure failure give synchronised (−2,−2). *New: the correlation, which matters for s-risk.*

Verdict (agent D): #1 is strongest (closed form). #4 is the most genuinely new and the next one to formalise.

## The brief given to the agents

# Brief: find settings where safe Pareto improvements / surrogate goals make things VERY bad

## Background (read the sources, don't trust this summary)
Source texts are in the reading list below (local text copies, numbered 01–08):
- 01.txt Baumann 2017, surrogate goals (Alice adopts a "meaningless" goal, e.g. preventing a 42.82cm platinum sphere, so threats get deflected onto it)
- 03.txt Kovařík, *Formalizing Objections against Surrogate Goals*. READ ITS CARAVAN/BANDIT SECTION: with SPI available, the meta-game equilibrium becomes (merchant instructs caravan to resist, bandits use SPI); with an opt-out, bandits become farmers (fine), but if the "bandits" are replaced by e.g. forest rangers / a bridge investor, opt-out/opt-out becomes the equilibrium, strictly worse than the original. He ends by asking: "Can we find a setting, similar to the 'bandits become farmers' setting, where SPI makes things very bad?"
- 04.txt Oesterheld, justification gap; 05.txt CLR SPI agenda (PI vs FI: foreknowledge independence); 08.txt individual rationality of SPIs.

## Known objections (a candidate that is just one of these restated is NOT new; say which it reduces to)
- A_SF / FI: principals get more aggressive once they know SPIs exist (03, 05)
- refusing SPI as a signal (03); SPI selection = a new bargaining problem (03, OC paper)
- spending resources protecting the surrogate, e.g. lobbying for a water-gun ban (03); over-reach in non-threat cases (02)
- threatener-neutrality hard; surrogate gets cheap to threaten (01)
- reflective instability, agent removes/replaces surrogate (Yudkowsky via 01)
- justification gap: no formal case SG beats all options (04)
- June's own: pre-emptive destruction of anyone who could threaten the surrogate; fanaticism under tiny probabilities / big universes; the only robust version is threat-triggered so everything rides on threat classification.

## Task
Use the four seed terms you are given as *worldbuilding heat*: build settings around them (they are prompts for imagination, not constraints; mix and twist them). Produce 3–5 candidate settings where adopting SPI or a surrogate goal makes outcomes **very bad** — ideally worse than the no-SPI default, and ideally in the s-risk direction (more or worse suffering, more executed threats, threats becoming common, lock-in), not just "slightly less efficient".

For each candidate, in ≤150 words:
1. **Setting** (one or two sentences, in the seed-term world).
2. **Mechanism**: the precise game-theoretic step by which SPI/SG makes it worse. Sketch a tiny payoff table or equilibrium argument if you can.
3. **Real-world/AI analogue** (one line).
4. **Novelty**: which known objection it reduces to, or "new — because …". Be strict.
5. **Weakest link**: the assumption a defender of SG would attack.

Then a 3-line verdict: your single strongest candidate and why. No preamble. Don't write files. Honest > impressive: if a candidate is weak, say so.
