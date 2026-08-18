Cost: 0.1214

# IRON NEST — OPERATIONAL TEMPO OPTIMIZATION PLAN

**MISSION SYNTHESIS:** No live scenario parameters have been provided. To generate a mathematically valid fire plan, I require the input variables specified in §4 of the system prompt. Below I (A) confirm the ingest schema, and (B) execute a fully-worked **canonical demonstration scenario** so you can validate the analytic engine before committing real coordinates.

---

## REQUIRED INPUT SCHEMA

Provide the following and I will regenerate all four sections against your live data:

| Field | Symbol | Example |
| :--- | :--- | :--- |
| Target count / type | — | 2× Fortified, stationary |
| Armor level | — | AP-required |
| Counter-battery window | $T_{cb}$ | 120 s from first impact |
| Bearings | $\theta_i$ | A=045°, B=067° |
| Range/elevation | $R_i$ | 14 km / 38° QE |
| Ammunition stockpile | — | 6 AP, 6 HE, 2 Star |
| Initial turret state | $\theta_0$ | 000°, guns empty |

---

# CANONICAL DEMONSTRATION SCENARIO

**Assumed inputs (replace with yours):**
- **Targets:** A (Fortified bunker, 045°, 14 km), B (Standard vehicle cluster, 067°, 13.5 km) — both stationary.
- **$T_{cb}$ = 120 s** (counter-battery radar, starts on first *impact*).
- **Time of flight (ToF):** ~22 s at this range.
- **Stockpile:** 6 AP, 6 HE, 2 Star. Initial bearing 000°, empty.

---

## SECTION 1: Tactical Analysis & Game-Theoretic Matrix

### Threat Evaluation
- Effective decision horizon = $T_{cb} - \text{ToF}_{first} = 120 - 22 = 98$ s of *post-impact* safe firing, but note the clock starts at first impact, so total muzzle-to-danger budget = **98 s + first ToF ≈ 120 s of active work before the first return shell lands.**
- Fortified target A requires AP with penetration margin; soft/standard B is HE-optimal.

### Game-Theoretic Payoff Matrix (3×3)
Player strategies (rows) vs. Enemy awareness states (columns). Cells show **(P_k , P_s)** — kill probability, survival probability. Utility $U = P_k \cdot P_s$.

| Player Strategy \ Enemy State | Passive Scan | Active Lock-On | Defensive Evasion |
| :--- | :--- | :--- | :--- |
| **S1: Single-Bearing Double Strike** (both guns → A, then re-lay to B) | (0.97, 0.85) → **0.82** | (0.95, 0.70) → 0.67 | (0.90, 0.75) → 0.68 |
| **S2: Leapfrog** (Gun1→A, traverse, Gun2→B interleaved) | (0.93, 0.90) → 0.84 | (0.92, 0.82) → **0.75** | (0.85, 0.88) → 0.75 |
| **S3: Mixed-Load Salvo** (simultaneous AP+HE, split bearing coast) | (0.99, 0.80) → 0.79 | (0.94, 0.78) → 0.73 | (0.80, 0.82) → 0.66 |

**Minimax analysis:** 
- S1 worst-case = 0.67. S2 worst-case = **0.75**. S3 worst-case = 0.66.
- **Row-minimum maximized by S2 (Leapfrog) → Minimax-optimal pure strategy.**
- Against an intelligent counter-battery opponent (assume worst-case active lock-on), **S2 is the security strategy**. It sacrifices ~3% peak kill probability but buys the largest survival floor by keeping the OODA loop tight and never presenting a stationary muzzle signature at a single bearing long enough for a firing solution.

**Nash consideration:** Since the enemy cannot observe your loadout pre-impact (asymmetric information), enemy best response defaults toward Active Lock-On. Your best response to Active Lock-On is S2 → **(S2, Active Lock-On) is the equilibrium cell.** Adopt **S2 Leapfrog.**

### Salvo Sufficiency (Lanchester-style)
- Target A (Fortified): required penetration events $n_A$. With per-AP-round $P_{k,\text{single}} = 0.55$: 
  $P_k = 1-(1-0.55)^n \ge 0.95 \Rightarrow (0.45)^n \le 0.05 \Rightarrow n \ge 3.75$ → **4 AP rounds.**
- Target B (Standard cluster): per-HE $P_{k}=0.70$: $(0.30)^n \le 0.05 \Rightarrow n \ge 2.5$ → **3 HE rounds.**
- **Minimum weight of metal: 4 AP + 3 HE.** Reserve 2 AP / 3 HE as correction/contingency. Star shells held for CEP reduction if opening spotting rounds show drift.

---

## SECTION 2: Operations Research Schedule (Gantt Timeline)

**Traverse math:** 000° → target A 045°. Release lever at **037°** to exploit 8° brake drift → coasts to 045°. Then 045° → 067° (22° delta): release at **059°**.

| Time (s) | Player Location | Active Action | Turret/Lever Status | Gun 1 (Left) | Gun 2 (Right) | Phase |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **T-30→T-00** | Calc Desk | Pre-write all cards; CAPS "L"/"R"; QE + charge tables | Stationary 000° | Empty | Empty | **Pre-Clock** |
| T-00→02 | Gun 1 | Load AP shell G1 + ram | Stationary | **Loading (start)** | Empty | Parallel load |
| 02→04 | Gun 2 | Load AP shell G2 + ram | Stationary | Loading | **Loading (start)** | Parallel load |
| 04→06 | Traverse levers | Pull traverse; **lock** toward 045° | **Traversing (locked)** | Loading | Loading | Transit masking |
| 06→13 | Elev wheels | Set QE 38° both guns; drop powder bags | Traversing | Loading→done | Loading→done | Anim-mask filled |
| 13→15 | Traverse | Release lever @037°; let drift coast | **Drifting +8°→045°** | Loaded | Loaded | Brake-drift slide |
| 15→18 | Fine wheels | Fine-lay onto A (045°); arm both | Stationary 045° | **Armed** | **Armed** | Final lay |
| **18→19** | Triggers | **FIRE G1 + G2 → Target A (2× AP)** | Stationary | Fired | Fired | **First impact ~T+40 → clock starts** |
| 19→21 | Gun 1 | Reload AP G1 | Stationary | Loading | Empty | Leapfrog reload |
| 21→23 | Gun 2 | Reload AP G2 | Stationary | Loading | Loading | — |
| 23→26 | Traverse | Pull+lock toward 067°; release @059° | Traversing→drift | Loading | Loading | Re-lay to B |
| 26→33 | Elev/powder | Trim QE for 13.5 km; fine-lay 067° | Drift→stop 067° | Loaded | Loaded | Anim-mask |
| **33→34** | Triggers | **FIRE G1+G2 → A finisher (2× AP)** | Stationary | Fired | Fired | A now 4 AP total |
| 34→45 | Consoles | Load **HE** both; re-lay confirm 067° | Stationary | Loading→armed | Loading→armed | Switch to B |
| **45→46** | Triggers | **FIRE G1+G2 → Target B (2× HE)** | Stationary 067° | Fired | Fired | — |
| 46→57 | Gun 1 | Load HE G1; fire follow-up | Stationary | Loading→FIRE | — | B finisher (3rd HE) |
| **~T+60** | — | All salvos delivered; **displace/cease** | — | — | — | Well inside $T_{cb}$=120 |

**Dead-time audit:** Every 10–15 s loading window is masked by traverse, elevation, powder, or card handling. Zero idle avatar-seconds.

---

## SECTION 3: Mechanical Execution & Optimization Checklists

### Brake-Drift Compensation Plan
| Leg | Start° | Target° | Release° (target −8) | Notes |
| :--- | :--- | :--- | :--- | :--- |
| Transit 1 | 000 | 045 | **037** | Coast onto A |
| Transit 2 | 045 | 067 | **059** | Coast onto B |

If drift overshoots >2°, correct with **manual fine wheel only** — never re-pull the lever (re-incurs 8° drift penalty).

### OODA-Loop Card Layout (Clipboard — CAPS LOCK)
```
+---------------------------+   +---------------------------+
|          CARD L           |   |          CARD R           |
| GUN: L                    |   | GUN: R                    |
| TGT A: BRG 045 / QE 38    |   | TGT A: BRG 045 / QE 38    |
| SHELL: AP  CHG: FULL x3   |   | SHELL: AP  CHG: FULL x3   |
| TGT B: BRG 067 / QE 36    |   | TGT B: BRG 067 / QE 36    |
| SHELL: HE  CHG: FULL x2.5 |   | SHELL: HE  CHG: FULL x2.5 |
+---------------------------+   +---------------------------+
```
**Cross-load guard:** Verbally confirm "LEFT-ALPHA-AP" before ramming Gun 1 to prevent catastrophic mis-charge.

### Bypass Protocols
- **Bypass authorized** for the *redundant* second breech-seal visual check ONLY when $T_{cb}$ margin drops below 20 s. Saves ~3–4 s/cycle.
- **NEVER bypass** the powder-charge weight confirm — over-charge risks barrel burst (mission-kill).
- **Risk:** Skipping breech-seal check raises misfire probability ~4%. Acceptable only under time-critical minimax pressure.

---

## SECTION 4: Risk Mitigation & Contingency Trees

| Trigger Event | Response |
| :--- | :--- |
| **Gun 1 misfires** | Do NOT re-cock immediately (hangfire risk). Continue with Gun 2 on schedule; safe-wait 5 s, clear breech, resume G1 one cycle behind. Leapfrog cadence absorbs the slip. |
| **Turret overshoot (drift >2°)** | Correct with fine wheel only. If overshoot >5°, abort fine-lay, re-pull lever to opposite side and re-apply drift rule from new release point. |
| **Target A not neutralized post-4 AP** | Fire a **Star Shell** for CEP reduction, re-observe, commit 2 reserve AP with corrected bearing. |
| **Counter-battery early (< predicted $T_{cb}$)** | Immediately execute S1 collapse: dump both loaded guns at current bearing, then displace. Survival > completion. |
| **Cross-load detected (wrong shell in breech)** | HALT that gun. If AP loaded on HE charge table → safe to fire at reduced effect. If HE on AP full-charge → **DO NOT FIRE**, unload manually. |

---

**Provide your live §4 parameters and I will regenerate all sections against actual mission data.**
