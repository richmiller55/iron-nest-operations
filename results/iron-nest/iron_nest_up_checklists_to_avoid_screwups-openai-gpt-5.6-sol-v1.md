Cost: 0.00807725

## Mission Input Required

Provide the following scenario data. All safety-bypass analysis will be treated strictly as **in-game simulator mechanics**.

```text
HOSTILE PROFILE
- Target count:
- Target A: armor / stationary or moving
- Target B:
- Target C:
- Additional targets:
- Estimated enemy awareness state:
  [Passive scanning / Active lock-on / Defensive evasion]

COUNTER-BATTERY
- T_cb after first shell impact:
- Estimated shell time-of-flight, if modeled:
- Minimum acceptable survival probability P_s:

TARGET DATA
- Target A: bearing ___°, range/elevation ___
- Target B: bearing ___°, range/elevation ___
- Target C: bearing ___°, range/elevation ___
- Target-coordinate uncertainty or CEP, if known:

AMMUNITION
- AP:
- HE:
- Star shells:
- Known per-hit kill probabilities by target class, if available:
- Maximum/minimum powder charges:

INITIAL TURRET STATE
- Starting bearing:
- Gun 1 (Left): loaded shell / charge / elevation / armed status
- Gun 2 (Right): loaded shell / charge / elevation / armed status
- Player starting location:
- Traverse rate, degrees/second:
- Fine-wheel adjustment rate, degrees/second:
- Exact loading duration: 10–15 seconds, or variable?
- Time required for arming, card writing, charge adjustment, and firing:

MISSION OBJECTIVE
- Required P_k, default 0.95:
- Priority targets:
- Ammunition-conservation requirement:
- Deadline or scenario-specific constraints:
```

If simulator-specific probabilities are unavailable, state **“use assumptions.”** I will then declare a probability model, calculate salvo sufficiency, construct the \(3\times3\) payoff matrix, and produce the second-by-second two-gun schedule and contingency tree.
