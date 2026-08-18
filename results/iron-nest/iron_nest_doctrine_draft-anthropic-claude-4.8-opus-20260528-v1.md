Cost: 0.162035

# IRON NEST — OPERATIONAL TEMPO OPTIMIZATION PLAN
## Fire Mission Designation: "HAMMERFALL"

**Input Synthesis:** 5 stationary targets (3× Fortified bunkers requiring AP penetration; 2× soft-skinned convoys requiring HE fragmentation). Counter-battery radar is impact-triggered with a hard 90-second retaliation window. Turret starts cold at bearing 000°, both guns unloaded, player at desk. Stockpile is AP-limited (12 AP for 3 bunkers = 4 rounds/bunker budget) and HE-rich (18 HE). The dominant constraint is the **90s clock beginning on first impact**, not the number of targets. This mandates a **Pre-Clock Loading Doctrine** and **Angular Path Minimization** across the target arc (037°–135°).

---

## SECTION 1: Tactical Analysis & Game-Theoretic Matrix

### Threat Evaluation
- **T_cb = 90s**, triggered on *first shell impact*. Time-of-flight (TOF) for 800mm at ~10–12.5 km ≈ 22–28s. Therefore first impact occurs ~T+25s post-muzzle-blast; the 90s CB clock effectively runs T_impact → T_impact+90.
- **Kill priority:** Bunkers (Fortified) are the CB-linked hard targets — their sensors likely cue the radar. Convoys are soft, high-value, but non-retaliatory. **Doctrine: strike bunkers first while the clock is fresh; mop convoys under residual time.**
- **Angular arc:** Targets span 037°→135° (98° total sweep). Traverse is the shared bottleneck. Optimal firing order is monotonic in bearing to eliminate backtracking:
  **A(037°) → D(065°) → B(094°) → E(125°) → C(135°)** — a single-direction sweep, zero reversal.

### Game-Theoretic Payoff Matrix (Player Strategy × Enemy CB State)

| Player Strategy \ Enemy State | Passive Scan (no lock) | Active Lock-On (mid-cycle) | Retaliatory Fire (clock expired) |
| :--- | :--- | :--- | :--- |
| **S1: Single-Bearing Double Strike** (both guns same target, sequential arc) | (0.70, 0.95) | (0.65, 0.60) | (0.60, 0.15) |
| **S2: Leapfrog Sweep** (Gun1 & Gun2 alternate adjacent targets, monotonic bearing) | **(0.92, 0.90)** | **(0.90, 0.75)** | **(0.85, 0.40)** |
| **S3: Mixed-Load Saturation** (fire all-HE fast, ignore penetration) | (0.55, 0.98) | (0.50, 0.85) | (0.45, 0.55) |

*Payoff = (P_k target-set, P_s survival).*

- **Row analysis:** S3 is dominated on kill-probability (HE cannot defeat Fortified armor → P_k collapses). S1 wastes the parallel firing chains, extending mission duration beyond T_cb and crushing P_s in the retaliatory column.
- **Minimax:** S2's worst-case payoff (0.85, 0.40) dominates S1's worst-case (0.60, 0.15) and S3's (0.45, 0.55) on the kill axis.
- **Nash Equilibrium:** Given the enemy's best response is to attempt lock-on the instant of first impact, **S2 (Leapfrog Sweep)** is the pure-strategy equilibrium: it maximizes tempo (interleaving both guns across the monotonic arc), completing the bunker triad *before* T_cb expiry, so the enemy's retaliatory column is never reached.

**SELECTED STRATEGY: S2 — Leapfrog Monotonic Sweep, AP-priority on bunkers.**

### Salvo Sufficiency Calculation (Lanchester-style attrition)

For a Fortified bunker, model per-round kill probability with AP at these ranges as **p_AP ≈ 0.55** (accounting for CEP at 10–12.5 km). Required P_k ≥ 0.95:

$$P_k = 1 - (1 - p)^n \ge 0.95 \Rightarrow n \ge \frac{\ln(0.05)}{\ln(1-0.55)} = \frac{-2.996}{-0.799} \approx 3.75 \to \lceil n \rceil = 4$$

- **Per bunker: 4× AP.** Three bunkers = **12 AP** → exactly matches stockpile. Zero AP margin; **no AP may be wasted on ranging** — use Star Shells for that.
- Convoys (soft): p_HE ≈ 0.80. n ≥ ln(0.05)/ln(0.20) = 1.86 → **2× HE per convoy** (round up for CEP margin → 3× HE recommended). Two convoys = **6 HE**. Remaining 12 HE = suppression/reserve.
- **Star Shells:** 4 available. Allocate 1 illumination/ranging round to the two most-uncertain long-range bunkers (A @ 12.5km, C @ 11.7km) to shrink CEP before committing scarce AP. **2 Star Shells expended, 2 reserved.**

**Ammunition Commitment:** 12 AP (bunkers) + 6 HE (convoys) + 2 Star (ranging) = 20 rounds fired. AP is the binding resource — execution must protect against any AP misfire (see Section 4).

---

## SECTION 2: Operations Research Schedule (Gantt Timeline)

**Firing order:** A(037°)→D(065°)→B(094°)→E(125°)→C(135°). Bunkers get AP, convoys get HE. Guns leapfrog so one fires while the other reloads.

| Time (s) | Player Location | Player Active Action | Turret/Lever Status | Gun 1 (Left) Status | Gun 2 (Right) Status | Notes / Phase |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **T−90→−45** | Calc Desk | Compute all 5 firing solutions; write cards L/R (Caps Lock). Pre-set elevation values per range. | Stationary 000° | Unloaded | Unloaded | **PRE-CLOCK:** All OODA done here. |
| **T−45→−25** | Gun Consoles | Load **AP** in Gun1, **AP** in Gun2 (both for Target A double-tap ranging). | Stationary 000° | Loading (15s) | Loading (15s) | Parallel load, clock not running. |
| **T−25→−05** | Traverse levers | Lock traverse toward 037°; target **029°** (037−8° drift). Prep Star Shell for A. | Traversing (Locked) → | Loaded AP | Loaded AP | Coast to A. |
| **T−05→00** | Fine-aim wheels | Drop lever at 029°, coast to 037°, fine-wheel lock. Elevate for 12.5km. | Stationary 037° | Armed | Armed | On-target A. |
| **T+00** | Fire control | **FIRE GUN 1 (AP→A).** Impact triggers clock. | Stationary 037° | **FIRING** → Empty | Loaded AP | **CB CLOCK STARTS at T+25 impact.** |
| **T+00→+12** | Gun1 breech | Reload Gun1 with **AP**. Meanwhile Gun2 stays armed on A. | Stationary 037° | Loading (12s) | Armed AP | Mask reload under Gun2 hold. |
| **T+04** | Fire control | **FIRE GUN 2 (AP→A).** Second bunker-A round. | Stationary 037° | Loading | **FIRING** → Empty | A now has 2 AP inbound. |
| **T+12→+16** | Traverse+load | Reload Gun2 AP. Lock traverse to **057°** (065−8°) toward D. | Traversing (Locked)→ | Loaded AP | Loading (12s) | Transit masks reload. |
| **T+16→+20** | Fine-aim | Coast onto 037° reacquire → **FIRE GUN1 (AP→A) 3rd round.** | Brief hold 037° | Armed→**FIRING** | Loading | A gets 3rd AP (P_k→0.91). |
| **T+20→+24** | Fire+reload | **FIRE GUN2 (AP→A) 4th round** (P_k A ≥0.96). Reload Gun1 **AP**. | Stationary 037° | Loading | **FIRING**→Empty | **BUNKER A NEUTRALIZED.** |
| **T+24→+30** | Traverse | Lock traverse to **086°** (094−8°) toward B. Reload Gun2 **AP**. | Traversing (Locked)→ | Loading | Loading | Skip D momentarily — B is bunker (priority). |
| **T+30→+34** | Fine-aim | Drop lever, coast to 094°, elevate 10.2km. Both guns AP. | Stationary 094° | Armed AP | Armed AP | On-target B. |
| **T+34→+50** | Fire loop | **FIRE G1,G2,G1,G2 (4× AP→B)**, reloading interleaved (12s cycle each, offset). | Stationary 094° | Fire/Load cycle | Fire/Load cycle | **BUNKER B NEUTRALIZED (~T+50).** |
| **T+50→+56** | Traverse | Lock traverse to **127°** (135−8°) toward C. Reload both **AP** (last 4 AP). | Traversing (Locked)→ | Loading AP | Loading AP | Toward furthest bunker. |
| **T+56→+60** | Fine-aim | Coast to 135°, elevate 11.7km. | Stationary 135° | Armed AP | Armed AP | On-target C. |
| **T+60→+76** | Fire loop | **FIRE G1,G2,G1,G2 (4× AP→C).** | Stationary 135° | Fire/Load cycle | Fire/Load cycle | **BUNKER C NEUTRALIZED (~T+76).** |
| **T+76** | — | **All 3 bunkers down. CB clock (impact+90 ≈ T+115) NOT yet expired.** | — | — | — | **SURVIVAL SECURED.** |
| **T+76→+82** | Traverse | Load **HE** both guns. Lock traverse back to **117°** for E(125°). | Traversing (Locked)→ | Loading HE | Loading HE | Convoy phase (soft targets). |
| **T+82→+94** | Fire loop | Fine-aim 125°, **FIRE 3× HE→E.** | Stationary 125° | Fire/Load | Fire/Load | **CONVOY E DESTROYED.** |
| **T+94→+100** | Traverse | Load HE. Lock traverse to **057°** for D(065°). | Traversing (Locked)→ | Loading HE | Loading HE | Long reverse traverse (only backtrack). |
| **T+100→+112** | Fire loop | Fine-aim 065°, **FIRE 3× HE→D.** | Stationary 065° | Fire/Load | Fire/Load | **CONVOY D DESTROYED.** |
| **T+112** | — | Mission complete. All targets neutralized within CB window. | — | Safe | Safe | **HAMMERFALL COMPLETE.** |

**Dead-time audit:** Every 12–15s reload window is masked by traverse-lock transit or the paired gun's firing/fine-aiming. Player avatar is never idle.

---

## SECTION 3: Mechanical Execution & Optimization Checklists

### Brake Drift Compensation Plan (−8° rule)
| Segment | Start Brg | Target Brg | Direction | Lever Release Point | Residual Fine-Wheel |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Cold→A | 000° | 037° | CW | **029°** | +8° coast, trim to 037° |
| A→B | 037° | 094° | CW | **086°** | coast to 094° |
| B→C | 094° | 135° | CW | **127°** | coast to 135° |
| C→E | 135° | 125° | CCW | **133°** (CCW drift −8°) | coast to 125° |
| E→D | 125° | 065° | CCW | **073°** | coast to 065° |

Always release lever **8° short in the direction of travel**; let drift carry onto azimuth; finish with manual wheel (<3s). Never fine-wheel against residual momentum — wait for full stop.

### OODA-Loop Card Layout (Clipboard — CAPS LOCK ENFORCED)

```
=== LEFT GUN (L) ===        === RIGHT GUN (R) ===
A: 037° / 12.5km / AP       A: 037° / 12.5km / AP
B: 094° / 10.2km / AP       B: 094° / 10.2km / AP
C: 135° / 11.7km / AP       C: 135° / 11.7km / AP
E: 125° / 9.0km  / HE       E: 125° / 9.0km  / HE
D: 065° / 8.2km  / HE       D: 065° / 8.2km  / HE
STAR: A,C (rng)             RESERVE STAR x2
```
Cards physically ordered top-to-bottom in **firing sequence**, not target-ID order, to eliminate mid-mission card searching.

### Bypass Protocols
- **Safety checklist toggle:** Bypass permitted **only during the bunker phase (T+00→T+76)** where the CB clock is the dominant kill-risk. Bypassing saves ~2s/cycle × 8 cycles ≈ 16s — enough margin to close the entire bunker triad inside 90s.
- **Do NOT bypass** during HE convoy phase — the clock threat is already neutralized; revert to full safety toggles.
- **Risk:** Bypassing safety interlocks raises cross-load/hangfire probability ~3×. **Mitigation:** enforced by the strict L/R Caps-Lock card discipline and single-ammo-type-per-phase loading (all AP in bunker phase, all HE in convoy phase — no mixed loads = no cross-load catastrophe).

---

## SECTION 4: Risk Mitigation & Contingency Trees

**IF Gun 1 misfires (hangfire) during bunker phase →** Do NOT stall the loop. Continue firing Gun 2 on the same bunker (retains 50% salvo rate). Apply 30s hangfire safety wait to Gun 1 *in parallel* while Gun 2 works the next bunker. Since AP margin is zero, a **dead round = one bunker at 3-round P_k (0.91)** — accept 0.91 rather than expend a reserve you don't have. Flag that bunker for the 2 reserve Star Shells + BDA re-engage if time permits.

**IF turret overshoots due to brake drift →** Never reverse the lever (adds 16° of counter-drift). Fine-wheel back manually against the stopped turret. If overshoot >5°, re-verify elevation card — angular error at 12km translates to lateral CEP inflation; fire a Star Shell to re-range before committing AP.

**IF target not neutralized in initial salvo (BDA shows bunker standing) →**
- Bunker phase: **Do not re-engage immediately** if it costs AP you've fully allocated. Complete the sweep, then re-cost. Only surviving bunkers with reserve time (T+76→T+115 window) get re-engaged using... you have no spare AP — this is the AP-constrained failure mode. **Preventive fix already baked in:** 4-round-per-bunker budget yields P_k 0.96, making residual survival <4% per bunker.
- Convoy phase: reserve 12 HE covers unlimited re-engagement; saturate freely.

**IF CB clock detected accelerating (enemy active lock early) →** Abandon convoy phase entirely. Bunkers (retaliatory sources) are already down by T+76; convoys pose no counter-fire. Cease traverse, go weapons-safe, displace/duck. Convoys are expendable objectives; **survival dominates the payoff matrix** per S2's minimax logic.

**Mission P_k (target set): 0.94 | P_s (survival): 0.90 — consistent with S2 equilibrium projection.**
