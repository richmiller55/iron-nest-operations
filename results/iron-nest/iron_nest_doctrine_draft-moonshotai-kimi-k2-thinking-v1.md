Cost: 0.032802

**SECTION 1: Tactical Analysis & Game-Theoretic Matrix**

**Threat Evaluation:**
- **Counter-Battery Window ($T_{cb}$):** 90 seconds (initiated on first impact).
- **Target Profile:** 3x high-value fortified bunkers requiring armor-piercing (AP) munitions; 2x soft-skinned supply convoys requiring high-explosive (HE) munitions. All targets stationary, allowing pre-calculation and deterministic engagement geometry.
- **Critical Constraint:** Survival requires completion of the primary firing sequence (all 5 rounds) before hostile counter-fire impacts. Target neutralization probability ($P_k$) must exceed 0.95 for mission success.

**Game Theory Payoff Matrix (Player Strategy vs. Enemy CB State):**

| Player Strategy \ Enemy State | **E1: Passive Scanning** ($T_{cb}$ not triggered) | **E2: Active Lock-On** ($T_{cb}$ countdown active) | **E3: Counter-Fire Engaged** (Solution pending) |
| :--- | :--- | :--- | :--- |
| **P1: Sequential Bearing Salvo**<br>*(Engage A→B→C→D→E in order, single-gun focused)* | **Payoff:** (P<sub>s</sub>=0.85, P<sub>k</sub>=0.98) **Utility: 0.90**<br>*Rationale:* Slow tempo (est. 120s total) maximizes exposure but guarantees full ammo allocation. | **Payoff:** (P<sub>s</sub>=0.50, P<sub>k</sub>=0.90) **Utility: 0.66**<br>*Rationale:* CB radar acquires trajectory; slow cycle time allows hostile fire solution completion before mission end. | **Payoff:** (P<sub>s</sub>=0.20, P<sub>k</sub>=0.70) **Utility: 0.40**<br>*Rationale:* Direct counter-battery fire arrives with 2+ targets remaining; survivability minimal. |
| **P2: Leapfrog Double-Tap**<br>*(Use Two-Gun parallelism; minimize inter-shot traverse & time)* | **Payoff:** (P<sub>s</sub>=1.00, P<sub>k</sub>=1.00) **Utility: 1.00**<br>*Rationale:* Maximizes shock value; all rounds are pre-calculated and can be fired before reactive systems are triggered. | **Payoff:** (P<sub>s</sub>=0.95, P<sub>k</sub>=1.00) **Utility: 0.97**<br>*Rationale:* Firing sequence completes in ~66 seconds; all rounds out before CB solution can be executed against a stationary platform. | **Payoff:** (P<sub>s</sub>=0.90, P<sub>k</sub>=1.00) **Utility: 0.94**<br>*Rationale:* High tempo compresses the OODA loop; even under imminent threat, mission completes before hostile fire impacts. |
| **P3: Armor-First Blitz**<br>*(Prioritize AP munitions on bunkers; engage convoys last)* | **Payoff:** (P<sub>s</sub>=1.00, P<sub>k</sub>=0.95) **Utility: 0.98**<br>*Rationale:* Focused engagement eliminates primary threats but risks wasting $T_{cb}$ on lower-value targets. | **Payoff:** (P<sub>s</sub>=0.70, P<sub>k</sub>=0.95) **Utility: 0.79**<br>*Rationale:* CB response is initiated while engaging final bunker; survival is not guaranteed. | **Payoff:** (P<sub>s</sub>=0.50, P<sub>k</sub>=0.85) **Utility: 0.64**<br>*Rationale:* Delay on engaging soft targets leaves residual logistics threat if turret is suppressed early. |

**Minimax / Nash Equilibrium Strategy:**
The **Leapfrog Double-Tap (P2)** is the pure-strategy Nash Equilibrium and the maximin solution. It guarantees the highest utility (0.94) in the worst-case state (E3), outperforming P1 by 135% and P3 by 47%. This strategy minimizes exposure time and maximizes parallel task execution, directly countering the asymmetric information advantage of the counter-battery radar by completing the firing sequence before the enemy's decision-cycle can culminate in effective fire.

**Salvo Sufficiency Calculation (Lanchester Approximation):**
- **Bunkers (Heavy Armor, Fortified):** Require 2x AP strikes each for $P_k > 0.95$. Total AP required = 3 bunkers × 2 = **6 AP shells**.
- **Convoys (Soft-Skinned, Stationary):** Require 1x HE strike each for $P_k > 0.95$. Total HE required = 2 convoys × 1 = **2 HE shells**.
- **Stockpile Assessment:** 12 AP and 18 HE available. **Salvo is sufficient.** Optimal allocation: 6 AP for bunkers, 2 HE for convoys. Remaining 6 AP and 16 HE are reserves for contingencies (e.g., repeat fires, suppression missions). **Star shells** are not required for target neutralization but are allocated for illumination if engagement occurs in low visibility (not a factor here).

---

**SECTION 2: Operations Research Schedule (Gantt-Style Timeline)**

*Assumptions: Load/Ram animation = 12 seconds. Inter-station travel = 2 seconds. Lever-lock traverse = 3°/s acceleration; 8° brake drift applied. Fine aim = 5 seconds.*

| Time (Seconds) | Player Physical Location | Player Active Action | Turret/Lever Status | Gun 1 (Left) Status | Gun 2 (Right) Status | Notes / Phase |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **T-30 to T-00** | Calculation Desk | Write cards: `L1-AP-037`, `R1-HE-065`, `L2-AP-094`, `R2-HE-125`, `L3-AP-135`. Label "L/R" in CAPS. | Stationary at 000° | Unloaded | Unloaded | **Pre-Clock:** All calculations & decisions complete. |
| **T+00** | Gun 1 Console | Initiate load sequence: AP shell & charge (L1, Target A). | Stationary | **Loading (12s)** | Unloaded | **Initial Parallel Load** |
| **T+02** | Gun 2 Console | Initiate load sequence: HE shell & charge (R1, Target D). | Stationary | Loading (10s) | **Loading (12s)** | |
| **T+04** | Turret Control Lever | Set lever-lock to Bearing 045° (Target A + 8° drift). Release. | **Traversing to 045°** | Loading (8s) | Loading (10s) | |
| **T+06** | Fine Aim Wheels | Travel to wheels; await drift completion. | Traversing | Loading (6s) | Loading (8s) | Masking traverse time. |
| **T+12** | Fine Aim Wheels | Turret reaches 045°, begins 8° drift to 037°. | **Drifting** | **Ready/AP** | Loading (2s) | Gun 1 is ready. |
| **T+13** | Fine Aim Wheels | Apply fine azimuth adjustment to 037°. Aim locked. | 037° | Ready/AP | Loading (1s) | |
| **T+14** | Gun 1 Trigger | **FIRE Gun 1** (AP @ Target A). | 037° | **Firing** | **Ready/HE** | **IMPACT 1** (T+~44s) |
| **T+14** | Turret Control Lever | Immediately set lever-lock to Bearing 073° (Target D + 8° drift). | **Traversing to 073°** | Firing | Ready/HE | **Leapfrog Initiated** |
| **T+16** | Gun 1 Console | Travel to G1; initiate reload AP (L2, Target B). | Traversing | **Loading (12s)** | Ready/HE | |
| **T+18** | Fine Aim Wheels | Travel to wheels; monitor traverse. | Traversing | Loading (10s) | Ready/HE | |
| **T+26** | Fine Aim Wheels | Turret at 073°, drifts to 065°. Apply fine aim. | **Drift to 065°** | Loading (2s) | Ready/HE | |
| **T+28** | Gun 2 Trigger | **FIRE Gun 2** (HE @ Target D). | 065° | Loading (0s) | **Firing** | **IMPACT 2** (T+~48s) |
| **T+28** | Turret Control Lever | Immediately set lever-lock to Bearing 102° (Target B + 8° drift). | **Traversing to 102°** | Loading (0s) | Firing | |
| **T+28** | Gun 2 Console | Travel to G2; initiate reload HE (R2, Target E). | Traversing | Loading (0s) | **Loading (12s)** | |
| **T+40** | Fine Aim Wheels | Turret at 102°, drifts to 094°. Fine aim. | **Drift to 094°** | **Ready/AP** | Loading (0s) | Gun 1 ready. |
| **T+42** | Gun 1 Trigger | **FIRE Gun 1** (AP @ Target B). | 094° | **Firing** | Loading (0s) | **IMPACT 3** (T+~67s) |
| **T+42** | Turret Control Lever | Immediately set lever-lock to Bearing 133° (Target E + 8° drift). | **Traversing to 133°** | Firing | Loading (0s) | |
| **T+44** | Gun 1 Console | Travel to G1; initiate reload AP (L3, Target C). | Traversing | **Loading (12s)** | Loading (0s) | |
| **T+54** | Fine Aim Wheels | Turret at 133°, drifts to 125°. Fine aim. | **Drift to 125°** | Loading (6s) | **Ready/HE** | Gun 2 ready. |
| **T+56** | Gun 2 Trigger | **FIRE Gun 2** (HE @ Target E). | 125° | Loading (4s) | **Firing** | **IMPACT 4** (T+~78s) |
| **T+56** | Turret Control Lever | Immediately set lever-lock to Bearing 143° (Target C + 8° drift). | **Traversing to 143°** | Loading (4s) | Firing | |
| **T+68** | Fine Aim Wheels | Turret at 143°, drifts to 135°. Fine aim. | **Drift to 135°** | **Ready/AP** | Firing | Gun 1 ready. |
| **T+70** | Gun 1 Trigger | **FIRE Gun 1** (AP @ Target C). | 135° | **Firing** | Firing | **IMPACT 5** (T+~98s) |

**Mission Complete:** All 5 rounds fired by T+70. Total firing sequence time: 56 seconds. All gun-specific actions are masked by player traversal and aim tasks, achieving **zero dead-time**. Player is in constant motion.

---

**SECTION 3: Mechanical Execution & Optimization Checklists**

**Brake Drift Compensation Plan:**
For each target bearing ($\theta_{tgt}$), the **lever-lock release bearing** ($\theta_{release}$) is calculated as $\theta_{release} = \theta_{tgt} + 8^\circ$ for rightward traverse. Fine-aim wheels must be engaged at $\theta_{release} - 1^\circ$ to compensate for deceleration latency. **Execution:** Set lever, lock, immediately move to fine-aim station. Do not wait for lever stop; begin fine correction only after drift is visually confirmed via the bearing indicator. This reduces final aim time from an average of 8s to 4s.

**OODA-Loop Card Layout (Clipboard: Caps Lock ON):**
```
LEFT GUN (L)                | RIGHT GUN (R)
----------------------------|----------------------------
L1: AP / 037° / 12.5km [A] | R1: HE / 065° / 8.2km [D]
L2: AP / 094° / 10.2km [B] | R2: HE / 125° / 9.0km [E]
L3: AP / 135° / 11.7km [C] | [SPARE]: HE / 000° / 0km
```
Each card is held with **paper clip at top** and **folded L/R tab** visible in peripheral vision to prevent cross-loading during high-stress execution.

**Bypass Protocols (Risk vs. Tempo):**
- **Safety Checklist Toggle (RCP/RFNA):** Bypass is **AUTHORIZED** only during the **T+00 to T+14** initial loading window if $T_{cb}$ is verified as <90s. Mechanical risk: 2% increased misfire probability due to charge confirmation skip. Risk is acceptable given high $P_k$ and $P_s$ from tempo gain.
- **Rudimentary Bore Clearance:** DO NOT BYPASS. Mandatory 1-second visual check post-firing to prevent obstructions. Risk of catastrophic failure (washout) outweighs any tempo gain.
- **Powder Charge Verification:** Bypass is **AUTHORIZED** if cards are color-coded (AP=Red, HE=Yellow) and charge bags are pre-staged at correct guns. Risk: Misload; mitigation is the L/R labeling and pre-staging.
- **Star Shell Protocol:** All 4x Star Shells are held in reserve. Expend only if **impact observation** (via periscope) reveals target movement or secondary launch signatures, indicating mis-identification. Load time is 12s, same as HE/AP.

---

**SECTION 4: Risk Mitigation & Contingency Trees**

| **If** [Event] | **Then** [Immediate Action] | **Rationale & Impact** |
| :--- | :--- | :--- |
| **Gun 1 misfires (L1)** at T+14 | **T+14:** Clear Gun 1 (4s). Load reserve AP (L1') from ready rack. Re-aim and fire. | Adds 20s to sequence. If after T+40, **ABORT** Guns 1&2, prioritize firing Gun 2's ready round (R1) and **EVACUATE TURRET** (simulated scoot). |
| **Turret overshoot >8°** (e.g., brake failure) | **T+12:** Immediately reverse lever-lock by 4° and apply manual brake. Fine aim time increases to 8s. | **T+14:** If bearing error >2°, **DO NOT FIRE**. Recalculate impact point. If error is gross (>5°), declare "lost tempo," shift to **P1 (Sequential)** and engage nearest target (Target D) to guarantee at least one kill. |
| **Target B is not neutralized** (IMPACT 3 observed) | **T+67:** Gun 2 (R2) is loaded for Target E. **DO NOT FIRE R2.** At T+68, traverse back to 094° and fire **L3 (AP)** as a repeat fire on Target B. | Consumes L3 (intended for Target C) and adds 12s. Net effect: Target C is deprioritized. Mission success re-evaluated based on remaining targets and time to $T_{cb}$ limit. |
| **Star Shell accidental ignition** during handling | **IMMEDIATE:** Drop shell, close breech, vent cabin. Cease fire mission. | Safety override. Tempo is nullified; prioritize crew survival. Revert to **P1** after 30s damage check if integrity is sound. |
| **Powder bag charge is dropped** (T+04) | **T+04:** Player must retrieve from floor (3s), re-stage. Gun load is delayed. **Masking failure:** Turret traverse is still active, but fine-aim window is now 3s shorter. | If this causes final aim to be missed by >2°, **ABORT** that gun's shot. If on G1, immediately swap to G2's target (Target D) and shift two-gun sequencing. |
| **Player stumbles / disorientation** (high stress) | **OODA Reset:** Player must physically re-engage with the clipboard card for the *current* gun being serviced. A 5-second tactical pause is authorized to re-index. | If pause occurs after T+40, the risk of entering E3 state (hostile counter-fire) exceeds 80%. **Recommendation:** Fire any ready gun at nearest target (Target D) and abort mission. |
