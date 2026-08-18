Cost: 0.015176875

## Mission Data Required

Provide the scenario in this format:

```text
HOSTILE PROFILE
- Target A: [Fortified / Standard / Soft], [Stationary / Moving]
- Target B:
- Additional targets:

COUNTER-BATTERY
- T_cb after first shell impact: ___ seconds
- Enemy state probabilities, if known:
  Passive scanning: ___
  Active lock-on: ___
  Defensive evasion: ___

TARGET DATA
- Target A: Bearing ___°, Range/Elevation ___
- Target B: Bearing ___°, Range/Elevation ___
- Estimated coordinate uncertainty/CEP: ___
- Expected shell time-of-flight for each target: ___ seconds

AMMUNITION
- AP: ___
- HE: ___
- Star shells: ___
- Powder-charge options: ___

INITIAL TURRET STATE
- Starting bearing: ___°
- Gun 1/Left: [unloaded or shell/charge/elevation/armed state]
- Gun 2/Right: [unloaded or shell/charge/elevation/armed state]
- Player starting location: ___
- Traverse rate: ___°/second
- Fine-wheel correction rate: ___°/second

MECHANICAL TIMINGS
- Loading/ramming duration: ___ seconds (10–15)
- Shell handling time: ___
- Powder handling time: ___
- Card-writing time: ___
- Arming and trigger time: ___
- Safety-check time: ___

MISSION REQUIREMENTS
- Required neutralization probability: ___ (default 0.95)
- Minimum acceptable survival probability: ___
- Must all impacts land before T_cb? [Yes/No]
- Known hit/kill probability by shell type and target class: ___
```

If exact timings or probabilities are unavailable, state **“use defaults.”** I will then produce:

1. A \(3\times3\) game-theoretic payoff matrix and minimax strategy  
2. Salvo-sufficiency calculations  
3. A second-by-second, dual-gun Gantt schedule  
4. Bearing and \(8^\circ\) brake-drift compensation  
5. Explicit **L/R** firing-card layouts  
6. In-simulator checklist tradeoffs and contingency trees
