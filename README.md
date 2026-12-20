# Power Gating for Leakage Reduction (180 nm CMOS)

Header (PMOS sleep transistor) power gating on an inverter, NAND, NOR and
a 4-inverter chain in LTspice, 180 nm, VDD = 1.2 V. Sleep transistor width
swept from 3.5 to 10 µm to study the leakage vs delay trade-off.

## Key results
| Circuit | Leakage (no PG) | Leakage (PG, Wsleep = 3.5 µm) | Reduction | Delay penalty |
|---|---|---|---|---|
| 4-inverter chain | 1.63 nA | 0.94 nA | 42% | 114 → 132 ps |
| Single inverter | 0.304 nA | 0.296 nA | 2.6% | 79.8 → 87.7 ps |

**Finding:** power gating saves little on a single gate, because the wide sleep
transistor leaks more than the gate's own off transistor. It is effective when
one sleep transistor is shared by a larger block. A smaller sleep transistor
gives lower leakage but higher delay.

Full results (NAND, NOR, width sweep): `results/power_gating_comparison.xlsx`

![Power-gated chain](results/inv_chain4_pg_schematic.png)

## Files
- `circuits/` – LTspice schematics (.asc), with and without power gating
- `models/` – 180 nm MOSFET models
- `results/` – comparison table and screenshots

