# Settings where SPI / surrogate goals go very badly (subagent brainstorm, 2026-12-17)

June's 12-14 reading note on Kovařík's "Can we find a setting, similar to the 'bandits become farmers' setting, where SPI makes things very bad?" → "Go go gadget subagents. Use random worldbuilding terms in prompt as a source of heat."

Four general-purpose subagents each got the same brief (brief text at the bottom) plus four random seed terms. **Everything here is subagent output: unchecked reasoning, and the payoff numbers are theirs.** Claude's triage is at the top. The raw reports (each subagent's full final output, verbatim) are below it.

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

*Verbatim final output of the subagent.*

I read 03 (the caravan/meta-game section and the open questions) closely, the relevant parts of 01, and grepped 05 and 08 for PI/FI and the default-demands material. 02, 04 and 06–07 were not read. Five candidates follow, ordered by how strong I think they are.

**C1. Famine granary: SPI turns extortion into raiding (seeds: famine-granary)**
1. **Setting:** Hill raiders take a grain tithe from a famine-year granary town. Under SPI, when the town refuses, the town is merely embarrassed instead of being burned.
2. **Mechanism:** Take Kovařík's meta-game M and add one bandit column, "raid": seize by force with no demand, payoff (−3, 2) whatever the caravan does. Without SPI, giving in dominates for the caravan and demanding (3) beats raiding (2) for the bandits, so the outcome is (3,3) and no violence. With SPI, the caravan is instructed to resist (9 > 4). The bandits' options against resist are no-SPI −2, SPI −1, raid 2, so they raid. The unique equilibrium is (resist, raid) = (−3, 2): violence in every encounter. There is no mixed escape, because resist strictly beats give-in as soon as raiding has any probability.
3. **Analogue:** extortion (protection rackets, ransomware) is a substitute for force. Make coercion unprofitable and a capable predator switches to destructive seizure.
4. **Novelty:** new as an objection, though it is the closest direct answer to Kovařík's "very bad" question. It is his opt-out structure with the outside option being unconditional harm, not farming or leaving. A raid is not a bargaining failure, so SPI cannot cover it.
5. **Weakest link:** it needs raiding to be worse for the bandits than the tithe but better than a resisted surrogate demand. A defender can say that bandits who are able to raid already set their demand by the raid payoff.

**C2. Sky-whales: threats move to whoever has no surrogate (seeds: sky-whale)**
1. **Setting:** Sky-whales are sentient, ownerless and unrepresented. Herder clans adopt surrogate goals, so extortioners can no longer profit from the clans.
2. **Mechanism:** The extortioner needs revenue R and can target protected clans (P) or whale-pods (W, whose sympathisers have no SG-capable agent). After SPI, P resists as in C1, so all extortion effort shifts to W. W's guardians have limited capacity to give in, so executed threats against W rise. Summed over targets, coercion is conserved, but it lands on those least able to defend themselves.
3. **Analogue:** frontier AIs with SG/SPI infrastructure deflect threats onto animals, digital minds, or states without aligned representatives. Burglar alarms move burglary to the neighbours.
4. **Novelty:** new as a framing (the list has nothing on displacement onto third parties). Structurally it is C1's outside-option argument with "threaten someone else" as the outside option.
5. **Weakest link:** if R is not fixed (extortion is opportunistic, not a quota), there is less displacement and the total may fall.

**C3. Drowned city: cheap executions buy credibility that carries over (seeds: drowned-city)**
1. **Setting:** An upstream dam-lord threatens to flood a city. Under SPI he instead floods an empty ritual quarter, which costs him almost nothing.
2. **Mechanism:** A_ISO implies that a surrogate execution truthfully reveals the real-game policy. That is the whole point of A_ISO. So a hardliner can build a reputation as "the one who carries out threats" at surrogate prices, then cash it in against counterparties with no SPI (newcomers, misclassified threats, failed contracts), where it forces bigger concessions or real executions against other hardliners. Hardliners pay less for being hardline, so they win under the same selection dynamic Kovařík describes.
3. **Analogue:** an AI agent trained or evaluated in a world mostly covered by SPI learns that following through is cheap, and that disposition carries into games without SPI.
4. **Novelty:** mostly A_SF (selection toward aggression once downside is lower). The genuinely new part is the spillover across games: it can hold even when the threatener satisfies PI and FI, because the policy never changes, only the cost of demonstrating it.
5. **Weakest link:** observers might rationally discount surrogate executions, and it assumes SPI coverage is only partial.

**C4. Succession crisis: token wars are not self-enforcing (seeds: succession-crisis)**
1. **Setting:** Two heirs. Real civil war costs each side 4, and the winner gets the realm (10). The SPI replaces the war with a token duel that has the same win odds.
2. **Mechanism:** Real war settles the matter by itself because the loser is destroyed. After a token loss the loser still has a full army. Reneging pays 10p−4 against 0, so a loser with p > 0.4 (any symmetric case) attacks. Expecting conflict to be token, both heirs also bargain harder up front, so they reach the duel more often, and then the real war follows. The result is more wars than with no SPI, plus a lost-trust premium.
3. **Analogue:** arbitration between AI-controlled blocs where the losing party keeps full capability.
4. **Novelty:** weak to medium. It combines A_SF with the fact that SPI assumes binding commitments. It is not on the objection list, but defenders treat it as an assumption, not an objection.
5. **Weakest link:** "SPI presupposes enforceable outcome mappings." That is true by definition, which makes this an implementation objection.

**C5. Unbounded surrogate as a lever (seeds: sky-whale + famine-granary)**
1. **Setting:** A herding nation follows Baumann's own fix and adopts a continuous, unbounded surrogate (disvaluing whale-songs sung in a minor key, scaled by length) so that escalation goes into the surrogate.
2. **Mechanism:** Under U alone, concessions are capped by U's stakes. Under U+V with V unbounded, a long enough song extracts arbitrarily much real value, including granaries and permission to harm third parties. Resources flow to the agents willing to threaten.
3. **Analogue:** a literal utility-modification surrogate goal in an AI with an unbounded penalty term.
4. **Novelty:** partly new. It is a side effect of Baumann's escalation fix, close to "the surrogate gets cheap to threaten."
5. **Weakest link:** it only hits the literal surrogate goal. Isomorphic action-override SPIs respond to surrogate threats as they would to the original threat, so V's magnitude never matters. Weak.

**Verdict:** C1 is the strongest. With one added column it answers Kovařík's open question in his own payoff table: SPI moves the unique equilibrium from bloodless tribute (3,3) to violence in every encounter (−3,2). It does not depend on A_SF, signalling or foreknowledge failures, only on the threatener having a non-coercive harmful outside option. C2 is its s-risk-flavoured generalisation and is worth pairing with it. C3 is interesting but mostly A_SF, and C4–C5 are weak.

## Raw report B — seeds: heresy-trial, tidal-lock, ancestor-ghosts, border-fort

*Verbatim final output of the subagent.*

**1. Border-fort: the bandits don't become farmers, they move to the periphery**
*Setting:* Transparent SPI-capable caravans go between border forts. Beyond the forts are villages that can't make verifiable commitments (no transparency).
*Mechanism:* This is Kovařík's M' with a malign opt-out. Bandits face SPI caravans with the meta-equilibrium (resist, use SPI), which pays them -1. Farming pays 1. Raiding a non-SPI village pays v=2 (poorer target). Before SPI they ignore villages because caravans pay 3. After SPI they all switch to villages. Real-goal threats against non-participants go from about 0 to every bandit group, and resisting villages get executed threats.
*Analogue:* An SPI club of frontier AIs pushes extortion onto humans or opaque minds that can't sign.
*Novelty:* Not a new mechanism. It is Kovařík's A_SF meta-game with the outside option turned into "threaten someone else". It is, though, a direct "very bad" answer to his open question.
*Weakest link:* It needs sunk threat capacity, with v > farming.

**2. Tidal-lock: participation independence forces hardening to be unconditional**
*Setting:* A tidally locked world's terminator holds old committed raiders, legacy agents whose threat policies are locked in.
*Mechanism:* PI forbids a caravan's demands from depending on whether the counterpart participates, so "resist only against SPI users" isn't allowed. Let p be the share of threateners using SPI. Resist pays 9p − 2(1−p); give in pays 4p + 3(1−p). Resist wins once p > 0.5, so the population moves to resisting unconditionally. The share (1−p) of locked non-SPI threateners now meets resisters, and real threats get executed. The execution rate goes from 0 to 1−p, for example 0.4 at p=0.6.
*Analogue:* PI-compliant AIs harden everywhere, and the cost falls on legacy or non-transparent counterparts.
*Novelty:* At root this is A_SF. The new part is that PI, the safeguard, is what turns an FI violation into a global policy that spills over.
*Weakest link:* Rational non-SPI threateners adapt and stop demanding. The harm lasts only as long as some threateners stay locked in, or during the transition.

**3. Ancestor-ghosts: the design criteria push the surrogate toward something that can suffer**
*Setting:* Clans agree to threaten simulated ancestor-ghosts instead of living kin.
*Mechanism:* Baumann wants the surrogate to be threatener-neutral, so its vulnerability should track the real goal. It also has to be credible to the threatener and reflectively stable. The surrogate that best meets all three is a near-copy of what is actually valued: simulations of the protected people. SPI keeps the execution rate the same by construction, so executed threats still happen, now as simulated suffering. Simulations get cheaper over time, which is Baumann's drift worry, so executions rise.
*Analogue:* Threats redirected onto sim-copies or digital minds that "both sides agree aren't real".
*Novelty:* It is partly threatener-neutrality plus the surrogate getting cheap to threaten. What is new: the desiderata themselves converge on surrogates that can suffer. Pareto is measured over the players only.
*Weakest link:* Pick an abstract surrogate and accept imperfect neutrality, or use the override interpretation, where nothing is actually executed.

**4. Heresy-trial: executing threats to test sincerity**
*Setting:* An inquisition has to check that a target truly fears the effigy and isn't just claiming to.
*Mechanism:* Deflection only works if the threatener believes the target disvalues the surrogate as much as the real goal; otherwise it threatens the real goal. Under incomplete information, the cheapest test is to carry out a surrogate threat and watch the response. SG makes that probe cheap, so executions happen as information gathering, above the no-SPI rate. If the target's welfare tracks its actual utility function (with the surrogate term), each probe hurts as much as a real executed threat.
*Analogue:* Red-team or ordeal probing of AIs whose surrogate disvalue is felt.
*Novelty:* Mostly reduces to the surrogate being cheap to threaten, plus the signalling problems in 03. The point that "harmless" is measured on world-states and not on the target's welfare is a bit sharper.
*Weakest link:* Transparency or source-code proofs make probing unnecessary.

**Verdict:** #2 is the strongest. It has a numerical threshold (p > 0.5), it raises executions of *real* threats above the no-SPI baseline, and it turns PI, the agenda's own safeguard, into what drives the damage.
#1 is the cleanest literal answer to Kovařík's "very bad" question, but its mechanism is his.
#3 is the most s-risk-relevant if surrogate design ends up looking like simulation. #4 is weak.

## Raw report C — seeds: river-dam, dragon-hoard, oracle, pirate-charter

*Verbatim final output of the subagent.*

I read 03 in full around the caravan/bandit meta-game (M, M′, M_a), the evolutionary-dynamics paragraph and the closing questions, which also ask: "Can we find a setting where threats get carried out … *because* of [SPI]?" I skimmed 01 (Baumann's desiderata: threatener-neutrality, threats against both goals, credibility). I only went into 04, 05 and 08 as far as the brief's summary of them.

---

**1. Oracle: harder commitments fall on non-adopters**

- **Setting:** An oracle publishes each warlord's threat policy in advance. Commitments are made before anyone can see whether a given target has a surrogate. That is Baumann's credibility problem, so it is a fair assumption.
- **Mechanism:** The warlord picks an execution probability q for refusals. His expected cost is q·(1−g(q))·[p·c_s + (1−p)·c_r], where p is the share of targets with a surrogate, c_s is the cheap cost of a surrogate execution and c_r the cost of a real one. As p rises, the blended cost falls and the best q moves from a middle value towards 1. Non-adopters who refuse (principled refusers, people who misread the threat, legacy systems) now face q≈1 instead of a moderate q. So the more SPI spreads, the more *real* threats get carried out. This directly answers Kovařík's second question.
- **Analogue:** An AI coercion policy tuned against SPI-equipped counterparts, then applied to humans or animals.
- **Novelty:** Mostly new. It is a cousin of A_SF, but the aggression spreads through pooled commitments to people who never signed.
- **Weakest link:** It needs an interior optimum for q without SPI. If commitment races already push q to 1, nothing changes. It also needs the threatener to be unable to tell types apart.

**2. River-dam: deterrence protecting third parties**

- **Setting:** The dam-keeper deters pirates from raiding downstream villages by threatening to flood their port.
- **Mechanism:** Flooding is costly for the dam-keeper too, so he is *eager* to sign an SPI with the pirates (surrogate flood, cost 0.5 instead of 5). Pirate payoffs: refrain 0; raid +3−5=−2 without SPI, +3−0.5=+2.5 with it. If A_SF holds, the pirates still refrain. If it fails, raids follow, and the cost (−3 per raid) lands on villages that never signed. This is moral hazard: "Pareto" only counts the signatories, and the people who choose SPI don't carry the risk of it failing. If the dam-keeper then opts out, it collapses into Kovařík's rangers case.
- **Analogue:** Police, deterrence or MAD-style threats that protect civilians, defanged by a bilateral SPI.
- **Novelty:** It reduces to A_SF plus Kovařík's "good threats" question and his "empowering bad actors" remark. The new part is the moral-hazard framing and the fact that deterrers would self-select into signing.
- **Weakest link:** With ideal A_SF agents the pirates still refrain.

**3. Dragon-hoard: real threats as a costly signal**

- **Setting:** Every hoard has an effigy surrogate. Burning the effigy is cheap for the dragon, so effigy threats are close to cheap talk.
- **Mechanism:** Under incomplete information about resolve, high-resolve dragons separate themselves by threatening the *real* hoard. That threat is credible precisely because carrying it out is costly. Before SPI, every threat pooled on the real target, but only "serious" ones get executed now, so the sign is unclear. What does happen: the real channel gains a signalling value it never had, so a stable fraction of high-stakes threats goes around the surrogate.
- **Analogue:** Hard-line actors showing resolve by refusing the norm everyone else has adopted.
- **Novelty:** The threatener-side mirror of "refusing SPI as a signal" (03). Partly new.
- **Weakest link:** Kovařík's "respond as before" policy would deny high-resolve types any extra leverage from the real channel. It is unclear whether that is incentive-compatible under private resolve.

**4. Pirate-charter: easier entry spreads coercion**

- **Setting:** Raiding a real hoard takes warships, but anyone with a rowboat can threaten the surrogate. The surrogate has to be at least slightly *more* attractive to threaten, or threats won't be deflected onto it.
- **Mechanism:** Threatener-neutrality pulls against deflection, so even a slightly cheaper surrogate pulls marginal entrants into coercion. Under 03's exp-utility replicator dynamic, coercive strategies grow in the population, and those agents also meet targets without surrogates.
- **Analogue:** Cheap extortion of AI systems training up a population of capable extortion agents.
- **Novelty:** Mostly reduces to "surrogate gets cheap to threaten" (01). The selection-and-spillover step is the only new part.
- **Weakest link:** A surrogate with exactly the same cost, and ties broken towards the surrogate.

I dropped one more idea as too weak: a bounded vs unbounded surrogate dilemma (bounded means combined threats, unbounded means stakes escalate). Capping the response, as Kovařík's "respond as before" policy does, removes it, and the combined-threat half is Baumann's own point.

---

**Verdict:** #1 (oracle commitment hardening) is the strongest. It answers Kovařík's open question about threats being carried out *because of* SPI. It still works if A_SF holds perfectly between adopters, since the harm goes to non-adopters through pooled commitments. And it points the s-risk way: more real threats carried out. Its weak spot is empirical: whether threat policies are really set before targets' types can be seen.

## Raw report D — seeds: glacier-mine, fungal-forest, gambling-den, dream-courier

*Verbatim final output of the subagent.*

I read 03 in full around the caravan section (lines ~200–335 and the questions at ~491), 01 down to threatener-neutrality, and grepped 05/08 for PI/FI. 04 I did not read closely. All payoffs below reuse 03's game M (rows = caravan/target, cols = bandit/threatener). In M the cells are: Give in → 3,3 without SPI and 4,4 with SPI; Resist → −2,−2 without SPI and 9,−1 with SPI.

**1. Glacier-mine: mixed population, real conflict goes from 0 to c**
- **Setting:** Ice-haulers decide their policy before learning which claim-jumper they'll meet. A fraction c of jumpers can't join SPI (opaque, out of network, or committed in advance).
- **Mechanism:** Resist pays 9−11c. Give in pays 4−c. So haulers resist whenever c < 1/2. Every hauler who meets a non-SPI jumper then gets the real (−2,−2). In the no-SPI default (give in, demand) no threat is ever executed. Under SPI, real executed threats happen at rate c. Haulers still gain overall (9−11c > 3 for c < 6/11), so they push for SPI anyway.
- **Analogue:** labs harden AIs to refuse "because SPI exists", and those AIs then meet a non-transparent state actor.
- **Novelty:** this reduces to A_SF/FI on the target's side (03's own "instruct to resist"; 05's FI). What's new is the heterogeneity calculation: the harm lands on exactly the counterparties who stayed outside SPI, and those are the least trustworthy ones.
- **Weakest link:** it assumes policy is fixed before the counterpart's type is seen. If haulers can verify at the encounter, they resist only against SPI-users.

**2. Gambling-den: more executions times leakage**
- **Setting:** The house extorts every table. Guards run a threat-triggered surrogate.
- **Mechanism:** SPI moves the equilibrium from give-in (0 executions) to resist (an execution at every table). If the classifier misfires with probability ε, real harm per encounter goes from 0 to ε. Any ε > 0 is worse than the baseline.
- **Analogue:** a cheap-retaliation norm combined with imperfect attribution.
- **Novelty:** this reduces to June's classification point plus 03's resist equilibrium. The only new step is that SPI itself raises the execution rate that ε gets multiplied by.
- **Weakest link:** an ε small enough to ignore, or implementing SPI as an action override with no classifier.

**3. Fungal-forest: third-party wardens**
- **Setting:** Wardens extort loggers, and the tribute pays for burning blight that threatens villages outside the deal.
- **Mechanism:** This is 03's M_a. SPI lets loggers resist, the wardens opt out, the blight spreads, and the villages lose K. The result is "Pareto" only over the two signatories.
- **Analogue:** a coercive hegemon whose rents fund suppression of a worse actor.
- **Novelty:** this almost entirely reduces to Kovařík's rangers example. The only addition is that the cost falls on non-signatories.
- **Weakest link:** the wardens could be funded without threats.

**4. Dream-courier: threats turn into torture-until-you-pay**
- **Setting:** Couriers can plant nightmares. Sleepers' guardians redirect explicit, conditional threats onto a surrogate.
- **Mechanism:** An explicit threat leads to resistance, so the courier gets −1. A fait accompli (inflict harm h for real, then sell relief) is never classified as a threat, so the target pays 3−h and the courier gets about 3. Couriers switch to the fait accompli. Compared with the baseline (3,3) with h never executed, harm h is now executed in every encounter, against original goals.
- **Analogue:** sanctions or hostage-taking replacing ultimatums.
- **Novelty:** partly new. SPI only covers conditional threats, so it makes coercion that inflicts harm first (and is ongoing) relatively more profitable. This is adversarial selection, not just a noisy classifier.
- **Weakest link:** "ongoing harm is a threat to continue" means a broader trigger could redirect the continuation. Even then, the first period of harm has already landed.

**5. Glacier-mine (later): frozen commitments meet an SPI failure**
- **Setting:** Early AIs lock in resist-policies (03 says this is the ESS). Later the SPI infrastructure fails, or a new power appears that isn't party to it.
- **Mechanism:** This is candidate 1 with c jumping from 0 to about 1 for everyone at once. The result is synchronized (−2,−2), a correlated tail rather than independent incidents.
- **Analogue:** commitment races; a single point of failure in verification.
- **Novelty:** it reduces to candidate 1 plus lock-in. What's new is the correlation, which is the part that matters for s-risk.
- **Weakest link:** commitments that are updateable or conditional.

Candidates 1, 2 and 5 share one root: the target becomes more willing to resist once SPI exists. Only the place where the harm lands differs.

**Verdict:** Candidate 1 is the strongest. It directly answers 03's open question ("threats carried out *because of* SPI") with a closed-form result: executed real threats rise from 0 to c for any c < 1/2, and the targets themselves still prefer adopting SPI. Its novelty is only partial (it is FI on the target's side). Candidate 4 is the most genuinely new and the most s-risk-shaped, but it isn't formalized yet; that's the next one to work up.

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
