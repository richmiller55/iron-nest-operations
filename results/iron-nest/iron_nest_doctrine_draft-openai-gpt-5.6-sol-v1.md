Cost: 0.130008125

## SECTION 1: Tactical Analysis & Game-Theoretic Matrix

**Scenario:** 3 stationary fortified bunkers, 2 stationary soft convoys, 90-second counter-battery window beginning at first impact, 12 AP / 18 HE / 4 star shells, both guns initially unloaded at bearing 000°.

### Threat Evaluation

- **Primary threat:** Active impact-triggered counter-battery radar.
- **Hard deadline:** Final relevant impact should occur before  
  \[
  I_0+90\text{ s}
  \]
  where \(I_0\) is the first friendly shell impact.
- **Recommended bearing order:**  
  \[
  A(037^\circ)\rightarrow D(065^\circ)\rightarrow B(094^\circ)
  \rightarrow E(125^\circ)\rightarrow C(135^\circ)
  \]
  This is the shortest monotonic sweep: **135° total traverse**, with no reversal.
- **Illumination:** Star shells have no modeled benefit against known, stationary coordinates. Preserve all four.
- **Priority:** Bunkers consume the scarce AP stock; convoy engagements must not delay bunker salvos past the counter-battery deadline.

### Game-Theory Payoff Matrix

Because the simulator’s empirical hit/kill and counter-battery probabilities were not supplied, the following values are normalized utilities on a 0–100 scale. Higher is better and combines target damage, completion speed, and survival.

| Player strategy | Passive scan | Active radar lock | Defensive hardening / damage control | Worst case |
|---|---:|---:|---:|---:|
| **S1: Monotonic bearing sweep with paired loads** | 92 | **78** | 84 | **78** |
| S2: Bunkers first, then reverse for convoys | 88 | 70 | 90 | 70 |
| S3: Mixed-load leapfrog / frequent ammunition changes | 86 | 74 | 76 | 74 |

### Minimax / Nash Result

**S1 is the maximin strategy.** Its worst-case payoff is 78, exceeding the alternatives’ worst-case payoffs of 70 and 74.

The cell **S1 versus Active Radar Lock** is also a pure-strategy saddle point:

- Active lock is the enemy’s strongest response to S1.
- S1 remains the player’s best response under active lock.

Therefore, the operational equilibrium is:

> **Pre-clock preparation followed by one continuous clockwise sweep, paired same-type loads, and no bearing reversals.**

---

### Salvo Sufficiency Calculation

For independent shots with per-shell kill probability \(p\):

\[
P_k(n)=1-(1-p)^n
\]

and the shells required for target-level probability \(P^*\) are:

\[
n=\left\lceil\frac{\ln(1-P^*)}{\ln(1-p)}\right\rceil
\]

No simulator damage table was supplied. Using illustrative values only:

- AP against fortified bunker: \(p=0.65\)
- HE against stationary soft convoy: \(p=0.85\)

#### Target-level \(P_k\)

| Allocation | Modeled target \(P_k\) |
|---|---:|
| 3 AP against bunker | \(1-0.35^3=0.957\) |
| 4 AP against bunker | \(1-0.35^4=0.985\) |
| 2 HE against convoy | \(1-0.15^2=0.978\) |
| 4 HE against convoy | \(1-0.15^4=0.9995\) |

For a **mission-level** probability of at least 0.95 across all five independent targets, each target would need approximately:

\[
P_{k,target}\ge 0.95^{1/5}=0.9898
\]

Five AP per bunker would be required under the illustrative bunker model, exceeding the 12-AP stockpile. Thus, a mission-level \(P_k\ge0.95\) cannot be guaranteed from the supplied information.

### Recommended Allocations

#### Minimax deadline plan — recommended

- A: 4 AP
- B: 4 AP
- C: 4 AP
- D: 2 HE
- E: 2 HE

**Consumption:** 12 AP, 4 HE  
**Eight paired salvos; final muzzle event at T+70 with a 10-second cycle.**

Illustrative mission probability:

\[
(0.985)^3(0.978)^2\approx0.913
\]

#### Probability-maximizing plan — only if timing is verified

- A/B/C: 4 AP each
- D/E: 4 HE each

**Consumption:** 12 AP, 8 HE  
**Ten paired salvos; final muzzle event at T+90 with a 10-second cycle.**

Illustrative mission probability:

\[
(0.985)^3(0.9995)^2\approx0.954
\]

This second plan has essentially **zero counter-battery margin** and is not the minimax choice.

---

## SECTION 2: Operations Research Schedule

### Timing Feasibility Condition

Let:

- \(c\) = actual reload cycle,
- \(\tau_A\) = flight time to A,
- \(\tau_C\) = flight time to C.

For the recommended eight-salvo plan:

\[
7c+\tau_C-\tau_A\le90
\]

At \(c=10\) seconds, the final C impact occurs approximately:

\[
70+\tau_C-\tau_A
\]

seconds after the first A impact, leaving roughly 20 seconds or more if flight time increases with range.

If the observed reload cycle approaches 15 seconds:

\[
7(15)=105\text{ s}
\]

and the plan cannot be certified inside the 90-second window without a sufficiently large flight-time advantage. **Measure the actual reload cycle during pre-clock preparation.**

### Recommended Eight-Salvo Timeline

| Time | Player Physical Location | Player Active Action | Turret/Lever Status | Gun 1 — Left | Gun 2 — Right | Notes |
|---|---|---|---|---|---|---|
| **T-60 to T-45** | Calculation desk | Write all cards; separate and mark every card **L** or **R** | Stationary at 000° | Unloaded | Unloaded | Pre-clock decision work |
| **T-45 to T-35** | Loading stations | Load AP in both guns; verify card/ammunition match | Traverse locked clockwise | Loading AP | Loading AP | Release traverse at 029° |
| **T-35 to T-25** | Bearing controls | Observe drift to 037°; brake and fine-aim | Settling at A | Loaded AP, safe | Loaded AP, safe | No coarse correction after 029° release |
| **T-25 to T-10** | Elevation stations | Set A range/elevation independently; verify cards | Bearing 037° | Set for A | Set for A | Confirm both marked A and correct side |
| **T-10 to T-01** | Gun consoles | Complete normal safety checks; arm only when clear | Holding 037° | Armed last | Armed last | No safety-interlock bypass |
| **T+00** | Firing controls | Fire paired AP salvo at A | Holding 037° | **Fired AP 1** | **Fired AP 1** | Counter-clock has not begun until impact |
| **T+00 to +10** | Loading stations | Reload both AP; stage B cards while loaders run | Holding 037° | Reloading AP | Reloading AP | Entire animation used |
| **T+10** | Firing controls | Fire second paired AP salvo at A | Holding 037° | **Fired AP 2** | **Fired AP 2** | A total: 4 AP |
| **T+10 to +20** | Traverse, then loading/elevation | Lock traverse toward D; load HE; release at 057°; set 8.2 km | Traversing to 065° | Reloading HE | Reloading HE | Traverse and loading parallelized |
| **T+20** | Firing controls | Fire paired HE salvo at D | Holding 065° | **Fired HE 1** | **Fired HE 1** | D total: 2 HE |
| **T+20 to +30** | Traverse/loading stations | Lock clockwise; load AP; release at 086°; set 10.2 km | Traversing to 094° | Reloading AP | Reloading AP | Stage B cards during mechanical motion |
| **T+30** | Firing controls | Fire first paired AP salvo at B | Holding 094° | **Fired AP 3** | **Fired AP 3** |  |
| **T+30 to +40** | Loading stations | Reload both AP; stage E cards | Holding 094° | Reloading AP | Reloading AP | No traverse required |
| **T+40** | Firing controls | Fire second paired AP salvo at B | Holding 094° | **Fired AP 4** | **Fired AP 4** | B total: 4 AP |
| **T+40 to +50** | Traverse/loading stations | Lock clockwise; load HE; release at 117°; set 9.0 km | Traversing to 125° | Reloading HE | Reloading HE |  |
| **T+50** | Firing controls | Fire paired HE salvo at E | Holding 125° | **Fired HE 2** | **Fired HE 2** | E total: 2 HE |
| **T+50 to +60** | Traverse/loading stations | Lock clockwise; load AP; release at 127°; set 11.7 km | Traversing to 135° | Reloading AP | Reloading AP | Only 10° bearing change |
| **T+60** | Firing controls | Fire first paired AP salvo at C | Holding 135° | **Fired AP 5** | **Fired AP 5** |  |
| **T+60 to +70** | Loading stations | Reload both AP; monitor counter-battery timer | Holding 135° | Reloading AP | Reloading AP | Final reload cycle |
| **T+70** | Firing controls | Fire final paired AP salvo at C | Holding 135° | **Fired AP 6** | **Fired AP 6** | C total: 4 AP; AP exhausted |
| **T+70 onward** | Protected controls | Safe both chains; assess damage and threat state | Hold or return to protected bearing | Safe/empty | Safe/empty | 14 HE and 4 stars remain |

### Critical Path

The critical path is:

\[
\text{Fire}\rightarrow\text{Reload completion}\rightarrow
\text{aim confirmation}\rightarrow\text{next fire}
\]

All traverse, card staging, ammunition verification, and elevation work must remain inside each reload interval. If traverse plus fine-aim exceeds the reload interval, traverse becomes the new bottleneck and the schedule slips.

---

## SECTION 3: Mechanical Execution & Optimization Checklists

### Brake-Drift Compensation

For clockwise movement with an 8° coast:

\[
\theta_{\text{release}}=\theta_{\text{target}}-8^\circ
\]

| Target | Desired bearing | Coarse-lever release |
|---|---:|---:|
| A | 037° | **029°** |
| D | 065° | **057°** |
| B | 094° | **086°** |
| E | 125° | **117°** |
| C | 135° | **127°** |

Execution rule:

1. Lock clockwise traverse.
2. Move immediately to loading/card/elevation work.
3. Return before the release bearing.
4. Drop the lever at the listed bearing.
5. Let the turret coast.
6. Apply the brake as it settles at target bearing.
7. Use manual wheels only for residual correction.

For counterclockwise corrections:

\[
\theta_{\text{release}}=\theta_{\text{target}}+8^\circ
\]

Avoid reversing direction unless overshoot exceeds the practical fine-wheel correction envelope.

---

### OODA-Loop Card Layout

Use separate cards for every gun and every salvo. Do not rely on memory or ditto marks.

```text
MISSION: IRON NEST SWEEP
TARGET: A
GUN: L
BEARING: 037°
RANGE: 12.5 km
AMMO: AP
SALVO: 1 OF 2
```

```text
MISSION: IRON NEST SWEEP
TARGET: A
GUN: R
BEARING: 037°
RANGE: 12.5 km
AMMO: AP
SALVO: 1 OF 2
```

Repeat with the following card pairs:

| Sequence | Target | Bearing | Range | Ammunition | Salvo |
|---:|---|---:|---:|---|---|
| 1 | A | 037° | 12.5 km | AP | 1 of 2 |
| 2 | A | 037° | 12.5 km | AP | 2 of 2 |
| 3 | D | 065° | 8.2 km | HE | 1 of 1 |
| 4 | B | 094° | 10.2 km | AP | 1 of 2 |
| 5 | B | 094° | 10.2 km | AP | 2 of 2 |
| 6 | E | 125° | 9.0 km | HE | 1 of 1 |
| 7 | C | 135° | 11.7 km | AP | 1 of 2 |
| 8 | C | 135° | 11.7 km | AP | 2 of 2 |

Every entry must exist twice: one explicitly marked **L**, one explicitly marked **R**.

### Final Five-Point Verification

Before each paired trigger event:

1. Correct target letter.
2. Correct **L/R** card at each chain.
3. Correct ammunition type.
4. Bearing settled and traverse lever neutral.
5. Correct range/elevation and normal safety indication.

### Safety Checklist / Interlock Policy

**Do not bypass safety toggles or mechanical interlocks.**

The correct time-saving method is to move verification work into pre-clock and reload windows, not to remove safeguards. Bypassing them risks:

- cross-loading AP/HE,
- firing while traverse remains engaged,
- wrong-gun elevation settings,
- out-of-battery discharge,
- loss of both guns from one preventable malfunction.

If a checklist cannot be completed before the planned firing second, delay that chain and fire the verified gun only.

---

## SECTION 4: Risk Mitigation & Contingency Trees

| Event | Immediate response | Schedule adaptation | Prohibited response |
|---|---|---|---|
| **Gun 1 misfires** | Keep Gun 1 pointed safely downrange; mark it unavailable; fire Gun 2 only if independently verified | Convert subsequent pairs into alternating single-gun shots; prioritize remaining AP against bunkers | Do not repeatedly trigger or open the firing chain before the simulator’s misfire procedure |
| **Gun 2 misfires** | Same procedure, mirrored | Continue with Gun 1; abandon lower-value convoy follow-up before reducing bunker allocation | Do not cross-use an R card on the left chain |
| **Turret overshoots by ≤2°** | Neutralize traverse and use fine wheel | Absorb correction inside remaining reload time | Do not reverse the coarse lever immediately |
| **Overshoot exceeds fine-wheel envelope** | Use a short counterclockwise correction and release 8° above the desired bearing | Skip convoy follow-up if correction threatens the deadline | Do not oscillate between coarse directions |
| **Target survives initial salvo** | Use preplanned reserve only after all primary bunker salvos are committed | Convoy survivor: allocate 2 HE; bunker survivor: no AP remains under the primary plan, so use HE only if the game models meaningful bunker damage | Do not steal AP from an unengaged bunker |
| **Reload cycle exceeds 12–13 seconds** | Recalculate the deadline using \(7c+\tau_C-\tau_A\) | Maintain the eight-salvo plan only if the inequality remains ≤90; otherwise reduce to seven salvos or accept deadline breach | Do not assume the nominal 10-second cycle |
| **Wrong shell staged but not rammed** | Stop that chain and replace it | Fire the correctly loaded gun alone if necessary | Do not ram merely to preserve schedule |
| **Wrong shell already rammed** | Mark chain/ammunition state explicitly; do not substitute the wrong firing card | Reassign only if that ammunition is valid for the current target | Do not conceal the mismatch |
| **First impact occurs earlier than expected** | Start the 90-second clock immediately and compare elapsed time to the schedule | Drop optional convoy follow-ups first | Do not alter bunker sequence impulsively |
| **Counter-battery warning before C is complete** | Finish only a loaded, verified chain if time permits; then safe the system | Survival takes precedence over a reload that cannot complete before retaliation | Do not begin a fresh cycle without deadline margin |
| **Target coordinates become uncertain** | Hold fire on that target and reassess | Star shells are justified only if the simulator explicitly reduces coordinate uncertainty or reveals concealed targets | Do not expend illumination against already confirmed stationary coordinates |

## Final Execution Decision

**Adopt the eight-salvo monotonic sweep:**

\[
A\times2 \rightarrow D\times1 \rightarrow B\times2
\rightarrow E\times1 \rightarrow C\times2
\]

- Final planned muzzle event: **T+70** at a verified 10-second cycle.
- Ammunition remaining: **14 HE, 4 star shells, 0 AP**.
- Upgrade to the ten-salvo probability plan only if the actual cycle and impact timing prove that the final C impact remains safely inside \(I_0+90\), with additional margin for human error.
