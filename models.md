# Follow-up models (2026-12-18)

Claude's formalisations of three candidates from `brainstorm.md`, written in answer to June's reading notes. Model-generated; arithmetic marked [checked] was redone by hand, nothing else has been checked against the sources.

## 1. "Model it": raiders who set their demand by the raid payoff (C1's weakest link)

C1 (famine granary) added an unconditional "raid" column to Kovařík's M. The objection: a bandit who can raid will already set its demand by the raid payoff. Once you model that, the "threat" behind the demand *is* the raid.

**Setup.** The target T holds something of value. The bandit B can:
- make a **pure threat**: pay d or I destroy. If carried out, T loses h and B loses k (execution is pure cost to B);
- **raid**: T loses L and B gains r, where 0 < r < L (seizing destroys some value);
- **farm**: B gets f and T loses nothing.

Under SPI, carried-out pure threats go to the surrogate, which costs T ≈ 0.

**No SPI.** After a refusal, B's best move is max(−k, r) = r, so it raids. The credible backing for a demand is therefore L, not h. B demands d_R ∈ (r, L]. Write d_R = r + β(L − r), where β is B's bargaining power. T pays and no one is hurt. (Side result: having a raid option makes demands *bigger* when L > h. That makes raiding capacity threatener-friendly.)

**SPI, and T can tell the two kinds of bandit apart.** Redirecting a raid to the surrogate would cost B the gain r, so a raider never accepts the redirect. SPI covers only the pure threats. A target who can see that the bandit can raid still pays d_R. **C1 falls apart: against raiders, SPI is neutral, not harmful.**

**SPI, and T can't tell the two apart.** A share p of bandits can raid, and T has to set one policy before it knows which kind it faces. This is the case that matters, since policies are set ex ante.
- Resist: expected loss p·L (raiders raid; pure threateners hit the surrogate).
- Give in: expected loss p·d_R + (1 − p)·h.
- T resists iff p(L − d_R) < (1 − p)h, i.e. **p < h / (h + (1 − β)(L − r))** [checked algebra].
- Raids then happen in a share p of encounters, up from 0. Each one destroys L − r.

**The sharp part:** as β → 1 (raiders take almost all of L), the threshold → 1. T barely cares whether a raider takes L by demand or by raid, so it resists at *any* p < 1. **The more extractive the raiders, the more SPI turns peaceful extortion into actual raids.** The cost is deadweight (L − r per raid), and it lands mostly on the raiders and on whatever gets destroyed in a raid. T is no worse off.

**Second-order effect (capability investment):** once SPI is adopted, pure threats pay −k instead of h, so pure threateners pay to build raiding capacity whenever r − (cost) > f. **SPI pushes p up on its own.** In the limit everyone who used to threaten raids instead. That is C1's "violence in every encounter", reached without the static assumption.

**Verdict:** the objection is right in the static, fully-informed case. It fails once T has to set policy without knowing the bandit's type, or once bandits can invest. Structurally this is cluster A (the 9 − 11c threshold), with "can raid" taking the place of "outside SPI".

## 2. "Do that": formalise dream-courier #4 (harm first, then sell relief)

**Setup.** B starts harming T's real goal: h₁ per period to T, at a cost of c₁ per period to B. B then offers to stop in exchange for d. δ is the discount factor.

**No SPI.** The conditional threat dominates: harm is never carried out on the equilibrium path, and B gets up to h. Harm-first costs B c₁ up front, so B doesn't use it. **On-path harm = 0.**

**SPI with a narrow trigger** (only "pay or I will" counts as a threat). The ongoing harm isn't a threat, so it isn't redirected. T pays d ≤ δh₁/(1 − δ) to stop it. B switches to harm-first iff δh₁/(1 − δ) − c₁ > max(f, −k). **On-path harm is then h₁ in every encounter**, falling on the *real* goal. The surrogate never comes into it.

**SPI with a broad trigger** ("continuing unless you pay" counts). Continuing the harm is treated as a threat, so T refuses to pay. B gets nothing after the first period, so harm-first stops paying, *unless* the first harm is itself a sellable asset (a hostage, a seized server, a sanction already in place). In that case h₁ still lands every time, and only the continuation is covered.

**Why the surrogate can't absorb this:** Baumann's fix for the "big universe / Pascal" problems is the **dormant, threat-only surrogate** (Baumann 2017). T cares about a sphere only when it is made *as a threat*. A sphere built harm-first isn't a threat, so T doesn't care about it, which makes **the real goal the only target worth harming first.** The safety fix and this exploit are the same design choice.

**Result:** SPI takes on-path harm from 0 to h₁ per encounter whenever relief-selling pays (δh₁/(1 − δ) > c₁ + max(f, −k)). A broader trigger narrows this to one-shot assets, but at the cost of more misclassification (gambling-den, cluster B). I don't think that trade-off has a free point.

## 3. "More than it had before?" (dragon: the real channel gains signalling value)

Yes, it gains relative to the world without SPI. Without SPI, every threat is against the real goal, so threatening the real goal tells T nothing beyond the threat itself. With SPI, surrogate threats become the cheap default. Choosing the real channel then becomes a costly act that separates high-resolve threateners from the rest, which is a separating option that didn't exist before. One caveat: if the SPI contract binds B, using the real channel is a breach, not a signal. So this applies only where adopting SPI is unilateral on T's side, or where B can still opt out.

## 5. "If we can differentiate threats from trade, just don't give in to threats"

Agreed, and that's the standard updateless / FDT answer: be the kind of agent nobody gains by threatening. Two reasons SPI still exists alongside it:
1. **Commitment races.** If the threatener commits first, or both commit blind, a target that never gives in still gets its threats carried out. SPI is insurance that makes the carried-out threats cheap, for the case where "don't give in" fails.
2. **"If we can differentiate" is the whole crux.** Both models above (raid-backed demands, harm-first relief) are coercion chosen *because* it looks like trade or like unconditional action. A threatener facing a never-gives-in target picks exactly those forms, so "don't give in to threats" moves coercion into the forms that aren't classified as threats. SPI has the same problem.

So: right when it can be done, and for the same reasons SPI is fragile. The classifier carries the risk in both approaches.

