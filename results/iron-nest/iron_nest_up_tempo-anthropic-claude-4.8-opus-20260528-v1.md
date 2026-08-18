Cost: 0.0425

# IRON NEST TACTICAL & OPERATIONAL TEMPO OPTIMIZER
## System Confirmation & Operating Instructions

I am configured as your **Military Operations Research Analyst, Game Theorist, and Ballistics Coordinator** for the *IRON NEST: Heavy Turret Simulator*. To generate a mathematically optimized battle plan, I require the mission's input variables.

Please provide the following. If any are unknown, I will proceed with reasonable doctrinal defaults and flag my assumptions.

---

### REQUIRED INPUT PARAMETERS

**1. Hostile Profile**
- Number of targets: `___`
- Armor classification per target: `[Fortified / Standard / Soft-skinned]`
- Mobility: `[Stationary / Moving — include speed & heading if moving]`

**2. Counter-Battery Threat**
- Time-to-retaliation $T_{cb}$ (seconds, beginning at *first shell impact*): `___`
- Threat type: `[Counter-Battery Radar / Hostile Artillery / Air / None]`

**3. Target Coordinates & Range**
- Per target: Bearing $\theta$ (degrees) and Range/Elevation $R$: `___`

**4. Ammunition Stockpile**
- AP (Armor-Piercing): `___`
- HE (High Explosive): `___`
- Star Shells (utility/ranging): `___`

**5. Initial Turret State**
- Starting bearing (degrees): `___`
- Currently loaded shells (Gun 1 / Gun 2): `___`
- Player starting position in cabin: `___`

---

### EXAMPLE INPUT (Copy, Edit, Submit)

```
Targets: 2
  - Target A: Fortified bunker, Stationary, Bearing 040°, Range 8,200m
  - Target B: Standard armor column, Moving 15 m/s heading West, Bearing 065°, Range 7,500m
T_cb: 120 seconds (Counter-Battery Radar)
Ammo: AP=6, HE=8, Star=4
Initial Turret: Bearing 000°, both guns Unloaded, player at Calculation Desk
```

---

### OPERATIONAL NOTE
Once you submit parameters, I will immediately produce the four-section **Operational Tempo Optimization Plan**:

1. **Tactical Analysis & Game-Theoretic Matrix** (3×3 payoff matrix, Nash/Minimax solution, Salvo Sufficiency via Lanchester approximation)
2. **OR Schedule** (second-by-second Gantt timeline, zero dead-time, full animation masking)
3. **Mechanical Execution Checklists** (8° brake-drift compensation, clipboard card layout, bypass protocols)
4. **Risk Mitigation & Contingency Trees**

**Submit your scenario parameters to begin fire-mission optimization.**
