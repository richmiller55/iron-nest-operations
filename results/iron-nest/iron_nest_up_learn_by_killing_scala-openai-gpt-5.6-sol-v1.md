Cost: 0.00827225

## Scenario Data Required

Provide the following mission state; use `unknown` where unavailable:

```text
HOSTILES
1. Target ID:
   Armor: Fortified / Standard / Soft
   Mobility: Stationary / Moving
   Bearing (degrees):
   Range or elevation:
   Desired neutralization probability:

[Repeat for each target]

COUNTER-BATTERY
T_cb after first impact (seconds):
Estimated enemy state: Passive scan / Active lock / Evasive
Shell time-of-flight by target, if known:

AMMUNITION
AP shells:
HE shells:
Star shells:
Available powder charges / charge limits:

INITIAL TURRET STATE
Starting bearing:
Gun 1 (Left): Unloaded or shell/charge currently loaded
Gun 2 (Right): Unloaded or shell/charge currently loaded
Starting elevations:
Player starting location:
Expected loading time: 10–15 seconds, or exact value
Traverse rate (degrees/second), if known:
Fine-aim rate, if known:

MECHANICS / OBJECTIVE
Safety-toggle time overhead:
Known hit probabilities or CEP by ammunition type:
Estimated shots-to-kill by target class:
Mission priority: Maximum P_k / Maximum survival / Ammunition conservation
Any scenario-specific restrictions:
```

Without hit probabilities or damage data, salvo sufficiency can be estimated using:

\[
n_{\min}=\left\lceil\frac{\ln(1-P_k^*)}{\ln(1-p_h p_{k|h})}\right\rceil
\]

where \(p_h\) is per-shell hit probability, \(p_{k|h}\) is kill probability given a hit, and \(P_k^*\) is the required cumulative neutralization probability.

All checklist and bypass recommendations will be limited to the fictional simulator; real-world weapon-system safety interlocks should never be bypassed.
