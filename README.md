# Hydroelectric City Explorer

An interactive, single-file explorable web project that shows how falling water generates electricity and lights up a city at night.

## What It Does
- **Water Flow & Dam Height Controls:** Adjust sliders (or use quick presets like *Total Blackout*, *Quiet Evening*, *Busy Town*, and *Full City Power*) to see how flow rate and reservoir head multiply together.
- **Live Dam & Turbine Diagram:** Watch the reservoir level, penstock stream, spinning turbine, and generator output (`MW`) update in real time.
- **Night City Simulation:** See how many homes and windows light up based on the power generated.
- **Optional Sound:** Toggle a subtle Web Audio hum that shifts with output.

## Physics Model
Power is estimated using:

$$P = \rho \cdot g \cdot Q \cdot h \cdot \eta$$

- $\rho = 1000\text{ kg/m}^3$ (water density)
- $g = 9.81\text{ m/s}^2$ (gravity)
- $Q$ = water flow rate ($\text{m}^3/\text{s}$)
- $h$ = dam height ($\text{m}$)
- $\eta = 0.9$ (efficiency factor)

## Tech Stack
- Single-file HTML, CSS, and vanilla JavaScript (`index.html`)
- Inline SVG animations and Web Audio API
- Hosted via GitHub Pages.
