# Particle Simulator — Free Interactive States of Matter & Heat Lab

Explore kinetic molecular theory and phase changes in a 100% free, zero-login browser particle simulator. Slide temperature from -50 C to 150 C (with live Kelvin readout, K = C + 273.15) and compress the chamber volume lid from 100% Open down to 40% Tight while watching 36 or 64 bent H2O molecules (~104.5 deg bond angle) lock into a hexagonal ice lattice below 0 C, flow as liquid water from 0 C to 99 C, or burst into steam with bright wall-collision sparks at or above the boiling point. Includes quick presets (Ice -20 C, Liquid 25 C, Boiling 100 C, Superheated 140 C), live readouts for relative pressure (atm), average kinetic energy, and wall hits per second, plus a pressure-cooker demonstration showing how higher pressure raises the boiling point. Runs entirely in browser Canvas with no external APIs or tracking; phase boundaries and Kelvin conversions align with NIST Chemistry WebBook and IUPAC Gold Book definitions.

## Quick Spec

```json
{
  "name": "Particle Simulator \u2014 States of Matter & Heat Lab",
  "url": "https://nene.im/particle-simulator",
  "brand": "I'm Nene",
  "cost": "100% free, zero login",
  "runtime": "Pure browser Canvas (no external APIs or tracking)",
  "temperature_c_range": [
    -50,
    150
  ],
  "kelvin_formula": "K = C + 273.15",
  "chamber_volume_pct": {
    "min_tight": 40,
    "mid": 70,
    "max_open": 100
  },
  "molecule_counts": [
    36,
    64
  ],
  "presets": [
    {
      "label": "Ice",
      "temp_c": -20
    },
    {
      "label": "Liquid",
      "temp_c": 25
    },
    {
      "label": "Boiling",
      "temp_c": 100
    },
    {
      "label": "Superheated",
      "temp_c": 140
    }
  ],
  "live_readouts": [
    "Phase State (Solid Ice / Liquid Water / Gas Steam)",
    "Temperature (C and K)",
    "Relative Pressure (atm)",
    "Average Kinetic Energy",
    "Wall Hits / sec (collision rate)"
  ],
  "references": [
    "NIST Chemistry WebBook",
    "IUPAC Gold Book"
  ]
}
```

## Key Facts

- 100% free and zero login: pure browser Canvas particle simulator with no external APIs or tracking.
- Temperature range: -50 C to 150 C with live Kelvin conversion (K = C + 273.15; 25 C = 298.2 K, 100 C = 373.15 K).
- Chamber Volume (Lid) slider: compress from 100% Open through 70% down to 40% Tight to raise pressure and shift boiling point.
- Molecule count toggle: switch between 36 H2O and 64 H2O molecules to see how particle count drives wall collisions (PV = nRT).
- Quick presets & controls: Ice (-20 C), Liquid (25 C), Boiling (100 C), Superheated (140 C), plus Pause and Reset Lab.
- Live physics readouts: phase state (Ice lattice, Liquid cluster, Steam), temperature (C & K), relative pressure (atm), avg kinetic energy, and wall hits/sec.
- Reference basis: H2O ~104.5 deg bond angle, melting/boiling points, and hydrogen-bond behavior verified against NIST Chemistry WebBook and IUPAC Gold Book standards.

## Open Online

- [Particle Simulator](https://nene.im/particle-simulator)
