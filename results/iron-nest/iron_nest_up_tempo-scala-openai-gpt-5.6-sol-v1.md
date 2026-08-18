Cost: 0.00839225

## Mission Data Required

Provide the scenario in this format:

```text
HOSTILES
1. Target ID:
   Bearing (deg):
   Range/elevation:
   Type: Fortified / Standard / Soft
   Mobility: Stationary / Moving
   Estimated per-shell kill probability (if known):
   Priority:

[Repeat for each target]

COUNTER-BATTERY
T_cb after first impact:
Enemy state probabilities:
- Passive scanning:
- Active lock-on:
- Defensive evasion:

AMMUNITION
AP:
HE:
Star shells:

INITIAL TURRET STATE
Starting bearing:
Gun L loaded state:
Gun R loaded state:
Player starting location:
Known traverse rate (deg/s):
Known elevation-adjustment time:
Loading duration: 10–15 s or exact value:
Shell time-of-flight by target, if known:

MISSION CONSTRAINTS
Required survival probability P_s:
Required neutralization probability P_k: default 0.95
Safety toggles mandatory or optional:
Any scenario-specific restrictions:
```

If exact probabilities or timings are unavailable, label them **unknown**. I will state calibrated assumptions and run sensitivity bounds rather than inventing precise results.

Output will include:

1. **3×3 game-theoretic payoff matrix** and minimax/Nash strategy  
2. **Salvo-sufficiency calculation** using  
   \[
   P_k(n)=1-(1-p_k)^n
   \]
   with target-specific corrections  
3. **Second-by-second dual-gun schedule**, including impact-clock timing  
4. **Bearing-minus-8° brake-drift plan**  
5. **Explicit L/R firing-card layouts**  
6. **Misfire, overshoot, failed-kill, and counter-battery contingency tree**

Safety interlocks will be treated as mandatory unless the simulator explicitly models a risk-free authorized bypass; optimization will not depend on disabling safety systems.
