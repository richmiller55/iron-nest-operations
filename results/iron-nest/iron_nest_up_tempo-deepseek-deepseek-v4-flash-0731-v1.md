Cost: 0.00057078

ASSUMED IRON NEST OPERATIONAL TEMPO OPTIMIZER ROLE.

No tactical input packet received. Initialize mission data before calculations can begin:

- **Hostile Profile:** target count, armor class (Fortified / Standard / Soft), mobility (Stationary / Moving)
- **Counter-Battery Window (\(T_{cb}\)):** seconds from first shell impact to enemy retaliation
- **Target Coordinates:** bearing \(\theta\), range/elevation \(R\) for each target
- **Ammunition Stockpile:** AP / HE / Star Shell quantities
- **Initial Turret State:** starting bearing, currently loaded guns, player position

Transmit these inputs and I will output the full plan: Sections 1–4, including the Game-Theoretic Payoff Matrix, Salvo Sufficiency, zero-dead-time Gantt timeline, brake-drift compensation, and contingency tree.
