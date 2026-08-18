Cost: 0.126275

I'm ready to execute. However, I notice **no scenario input variables** were provided in your message—only the system prompt configuration itself.

To generate a valid Operational Tempo Optimization Plan, I need the input parameters defined in **Section 4**. Rather than fabricate a scenario (which would produce arbitrary, non-actionable numbers), let me either:

1. **Ingest your specific scenario**, or
2. **Run a canonical demonstration case** so you can see the output format populated.

Since you may want to see the system in action, here is a **demonstration run** using a representative baseline scenario. Substitute your real values and I'll recompute.

---

## DEMONSTRATION SCENARIO (Assumed Inputs)

- **Hostile Profile:** 2 targets. Target A = Fortified bunker (Stationary, needs AP). Target B = Soft-skinned vehicle cluster (Stationary, needs HE).
- **Counter-Battery Threat:** $T_{cb} = 120\text{s}$ from first impact.
- **Coordinates:** Target A @ bearing 040°, R = 12 km. Target B @ bearing 067°, R = 9 km.
- **Stockpile:** 8× AP, 8× HE, 4× Star Shell.
- **Initial Turret State:** Bearing 000°, both guns empty, player at Calculation Desk.

---

# SECTION 1: Tactical Analysis & Game-Theoretic Matrix

### Threat Evaluation
The clock ($T_{cb}=120\text{s}$) starts on **first impact**, not muzzle blast. With R = 12 km, time-of-flight (TOF) is non-trivial (~25–35s at high-arc). This yields a critical exploit: **muzzle blast is "free"**—we can fire, and the counter-battery clock only starts once the shell lands. Our effective working window is therefore $T_{cb} + \text{TOF}_1 \approx 120 + 30 = 150\text{s}$ of muzzle-time.

### Game-Theoretic Payoff Matrix

Player strategies vs. Enemy counter-battery posture. Payoffs = $(P_k, P_s)$ weighted utility $U = 0.6 P_k + 0.4 P_s$.

| Player Strategy \ Enemy State | Passive Scan | Active Lock-On | Defensive Reposition |
| :--- | :--- | :--- | :--- |
| **S1: Single-Bearing Double Strike** (both guns → A, then both → B) | (0.95, 0.90) → **0.93** | (0.95, 0.55) → 0.79 | (0.95, 0.85) → 0.91 |
| **S2: Leapfrog** (Gun1→A, traverse, Gun2→B, staggered) | (0.90, 0.95) → 0.92 | (0.90, 0.80) → **0.86** | (0.88, 0.90) → 0.89 |
| **S3: Mixed-Load Simultaneous** (Gun1 HE-B & Gun2 AP-A pre-loaded, single traverse sweep) | (0.97, 0.92) → **0.95** | (0.97, 0.78) → **0.89** | (0.93, 0.88) → **0.91** |

### Equilibrium Analysis
- **S3 (Mixed-Load Simultaneous)** row-dominates S1 and S2 across all enemy columns. It is the **strictly dominant pure strategy** and thus the Nash Equilibrium.
- **Minimax:** S3's worst-case payoff (0.89 under Active Lock-On) is superior to the worst case of every other strategy (S1 = 0.79; S2 = 0.86).
- **Justification:** S3 exploits **independent firing chains** — we pre-load Gun 2 with AP (for A) and Gun 1 with HE (for B) *before the clock starts*, then engage both targets within a single 27° traverse arc, compressing exposure.

### Salvo Sufficiency (Lanchester / Salvo-Equation)
Required hits for $P_k \ge 0.95$ given single-shell kill probability $p$:
$$ n = \frac{\ln(1 - 0.95)}{\ln(1 - p)} $$
- **Target A (Fortified, AP, $p=0.55$):** $n = \ln(0.05)/\ln(0.45) = 2.99/0.799 \approx 3.75 \Rightarrow \textbf{4 AP rounds}$.
- **Target B (Soft cluster, HE, $p=0.80$):** $n = 2.99/1.609 \approx 1.86 \Rightarrow \textbf{2 HE rounds}$.

**Minimum weight of metal: 4× AP + 2× HE.** Stockpile is sufficient.

---

# SECTION 2: Operations Research Schedule (Gantt Timeline)

*(Clock reference: T+00 = first muzzle blast. CB clock starts ~T+30 at first impact.)*

| Time (s) | Player Location | Active Action | Turret/Lever Status | Gun 1 (Left) | Gun 2 (Right) | Phase |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **T-45→T-00** | Calc Desk | Write all 6 cards; label "L"(HE→B) & "R"(AP→A) Caps Lock | Stationary @000° | Empty | Empty | **Pre-Clock** |
| **T-30→T-15** | Gun consoles | Load HE #1 (G1); load AP #1 (G2) | Stationary | Loading | Loading | Pre-clock load |
| **T-15→T-00** | Gun consoles | Drop powder bags, ram both; set elevation R for A(G2)/B(G1) | Traverse lever → 032° (A −8°) LOCKED | Ready | Ready | Pre-clock transit |
| **T+00** | G2 console | Fine-wheel onto 040°; **FIRE Gun 2 (AP→A)** | Coasting to stop @040° | Ready (HE-B) | **FIRED** | First blast (clock not yet live) |
| **T+01→T+13** | G2 console | Reload AP #2 into Gun 2 (12s anim) | Locked @040° | Ready (HE-B) | Loading | Parallel reload |
| **T+13** | G2 console | **FIRE Gun 2 (AP #2 → A)** | @040° | Ready | **FIRED** | 2nd AP |
| **T+14→T+26** | Move→lever | Reload AP #3; pull traverse to 059° (B −8°) LOCKED | Traversing 040°→059° | Ready(HE-B) | Loading | Interleave |
| **T+26→T+30** | G1 console | Fine-wheel to 067°; drift-coast onto B | Coasting to 067° | Ready | Loading | ~First impact A |
| **T+30** | G1 console | **FIRE Gun 1 (HE #1 → B)** | @067° | **FIRED** | Loading | CB clock now live |
| **T+31→T+43** | G1 console | Reload HE #2 (G1) | @067° | Loading | Ready(AP#3) | Parallel |
| **T+43** | G1 console | **FIRE Gun 1 (HE #2 → B)** — B neutralized | @067° | **FIRED** | Ready | 2× HE done |
| **T+44→T+50** | Lever | Traverse back to 040° for AP #3/#4 on A | 067°→048° LOCKED | Loading HE#3(reserve) | Ready | Return sweep |
| **T+50→T+56** | G2 console | Drift-coast to 040°; **FIRE Gun 2 (AP #3 → A)** | @040° | — | **FIRED** | 3rd AP |
| **T+56→T+68** | G2 console | Reload AP #4 | @040° | — | Loading | |
| **T+68** | G2 console | **FIRE Gun 2 (AP #4 → A)** — A neutralized | @040° | — | **FIRED** | 4th AP |
| **T+69→T+120** | Damage-assess station | BDA via Star Shell if needed; reserve reload | — | Reserve | Reserve | **Slack: 52s before CB** |

**Result:** Full salvo (4 AP + 2 HE) delivered by **T+68s**, well inside the effective 150s muzzle-window. Zero idle player-seconds; every 12s reload masked by traverse/fine-aim/card work.

---

# SECTION 3: Mechanical Execution & Optimization Checklists

### Brake Drift Compensation Plan (−8° rule)
| Maneuver | Target Bearing | Release Lever At | Drift | Final |
| :--- | :--- | :--- | :--- | :--- |
| 000°→A | 040° | **032°** | +8° | 040° ✓ (fine-wheel trim only) |
| A→B | 067° | **059°** | +8° | 067° ✓ |
| B→A (return) | 040° | **048°** (reverse drift −8°) | −8° | 040° ✓ |

Always release the lever **8° short in the direction of travel**; use fine-wheels only for sub-degree CEP trimming, saving ~4–6s per repositioning.

### OODA-Loop Card Layout (Clipboard)
```
+---------------------------+   +---------------------------+
|  CARD  L  (GUN 1 — HE)    |   |  CARD  R  (GUN 2 — AP)    |
|  TGT: B (soft cluster)    |   |  TGT: A (fortified)       |
|  BRG: 067°                |   |  BRG: 040°                |
|  RNG: 9 km / ELEV: [set]  |   |  RNG: 12 km / ELEV: [set] |
|  PWDR: 4 bags             |   |  PWDR: 6 bags             |
|  ROUNDS: HE ×2            |   |  ROUNDS: AP ×4            |
+---------------------------+   +---------------------------+
```
Caps-Lock enforced. **L=HE, R=AP** is the anti-cross-load mnemonic. Never place an AP card on the left clip.

### Bypass Protocols
| Toggle | Bypass? | Condition | Risk |
| :--- | :--- | :--- | :--- |
| Bore-clear check | **NO** | Never | Catastrophic breech detonation |
| Powder-seat verify | Conditional | Only after 2+ identical successful loads (muscle-memory confirmed) | Misfire / squib (~3s recovery loss) |
| Elevation-lock safety | **YES** during locked-traverse only | Guns not firing during transit | Minor; re-engage before fire |
| Recoil-guard interlock | **NO** | Never | Player casualty / cabin damage |

Bypass **only** the powder-seat and elevation-lock; the ~3s saved per cycle is real, the bore/recoil interlocks are non-negotiable.

---

# SECTION 4: Risk Mitigation & Contingency Trees

| Event | Then-Action | Time Cost |
| :--- | :--- | :--- |
| **Gun 1 misfires (HE→B)** | Do NOT re-pull. Wait 5s hang-fire safety; eject via extractor; load reserve HE #3 from stock. Continue Gun 2 chain uninterrupted (independent). | +8–10s (absorbed by 52s slack) |
| **Turret overshoot from brake drift** | If <2° over: fine-wheel back. If >2°: re-lock lever reverse-direction, release 8° early per drift rule. Do NOT hand-crank a full correction. | +3–5s |
| **Target A survives 4 AP (BDA shows structure intact)** | Fire Star Shell to re-establish CEP, then commit AP #5–6 (stockpile has 8). Recompute $n$ with observed $p$. | +25s; still inside CB window if executed before T+95 |
| **Enemy repositions (moving)** | Abandon S3; switch to **S2 Leapfrog** with lead-angle correction; prioritize the mobile target first before it escapes traverse arc. | Re-plan trigger |
| **CB clock triggers early (unexpected radar)** | Execute emergency displacement after current gun's in-progress round; abandon 4th AP if past T+90. Preserve platform ($P_s$ priority). | Mission-abort branch |

---

**To run YOUR actual mission**, provide: target count/armor/mobility, $T_{cb}$, bearings & ranges, ammo counts, and initial turret bearing. I will recompute the matrix, salvo math, and Gantt timeline against your real values.
