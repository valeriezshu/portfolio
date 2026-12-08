---
layout: project
title: Automotive A/C Refrigerant Conversion
description: Thermodynamic analysis of converting an automotive air-conditioning system from R-134a to R-1234yf
technologies:
  - Thermodynamics
  - Vapor-Compression Cycle Analysis
  - Refrigerant Property Tables
featured: false   # change to true to always show this project on your home page
image: /assets/images/r1234yf-ac-conversion.jpg
imagealt: Pressure–enthalpy diagram of the R-1234yf vapor-compression refrigeration cycle
---

For MAE 2210 (Thermodynamics) at Cornell, I analyzed what happens when an automotive
air-conditioning system designed around R-134a is converted to R-1234yf, the
low-global-warming-potential refrigerant now required in new vehicles. The goal was to
hold the operating conditions and cooling capacity fixed, swap the working fluid, and
quantify how the cycle and the compressor would have to change.

## Problem setup

The system is modeled as a standard vapor-compression refrigeration cycle with the same
operating conditions for both refrigerants:

- **Evaporator temperature:** 5 °C (saturated vapor leaving the evaporator)
- **Condenser temperature:** 50 °C (saturated liquid leaving the condenser)
- **Cooling capacity:** 6.50 kW
- **Compressor isentropic efficiency:** 75%
- **Expansion valve:** isenthalpic throttling

## Approach

**1. Operating pressures.** I found the evaporator and condenser pressures as the
saturation pressures of R-1234yf at 5 °C and 50 °C, interpolating linearly in the
property tables: 3.729 bar and 13.02 bar. That gives a compressor pressure ratio of
3.492, about 4.1% lower than the R-134a system's 3.64.

**2. The four states.**

- **State 1 (compressor inlet):** saturated vapor at 5 °C, so h₁ = 366.52 kJ/kg,
  s₁ = 1.5987 kJ/(kg·K), and v₁ = 0.04822 m³/kg.
- **State 2s (ideal compressor exit):** setting s₂ₛ = s₁ at 13.02 bar puts the state
  between s_f and s_g, giving a quality of 0.972 and h₂ₛ = 388.59 kJ/kg.
- **State 2 (actual compressor exit):** applying the 75% isentropic efficiency gives
  h₂ = 395.95 kJ/kg, a slightly superheated vapor at about 53.1 °C.
- **State 3 (condenser exit):** saturated liquid at 50 °C, so h₃ = 269.85 kJ/kg.
- **State 4 (evaporator inlet):** throttling keeps h₄ = h₃, giving a two-phase mixture
  at 5 °C with a quality of 0.396.

| State | Phase | Pressure (bar) | Temp (°C) | Enthalpy (kJ/kg) |
|---|---|---|---|---|
| 1 | Saturated vapor | 3.729 | 5 | 366.52 |
| 2s | Two-phase mixture | 13.02 | 50 | 388.59 |
| 2 | Superheated vapor | 13.02 | 53.13 | 395.95 |
| 3 | Saturated liquid | 13.02 | 50 | 269.85 |
| 4 | Two-phase mixture | 3.729 | 5 | 269.85 |

**3. System performance.** From the states, I calculated the refrigeration effect
(q = h₁ − h₄), the mass flow needed to meet the 6.50 kW load, compressor power,
COP, condenser heat rejection, and the volumetric flow the compressor has to swallow
at its inlet.

## Results: R-134a vs. R-1234yf

| Quantity | R-134a | R-1234yf | Change |
|---|---|---|---|
| Evaporator pressure (bar) | 3.626 | 3.729 | +2.8% |
| Condenser pressure (bar) | 13.189 | 13.02 | −1.3% |
| Pressure ratio | 3.64 | 3.49 | −4.1% |
| Refrigeration effect (kJ/kg) | 129.20 | 96.67 | −25.2% |
| Mass flow rate (kg/s) | 0.05031 | 0.06724 | +33.7% |
| Compressor power (kW) | 1.79 | 1.98 | +10.5% |
| Cooling COP | 3.63 | 3.285 | −9.5% |
| Condenser heat rejection (kW) | 8.29 | 8.478 | +2.3% |
| Compressor inlet volume flow (m³/h) | 10.19 | 11.67 | +14.6% |

## What I learned

Even with identical temperatures and cooling load, changing the refrigerant reshapes
the whole cycle. R-1234yf absorbs about 25% less heat per kilogram in the evaporator, so
the system has to circulate roughly a third more refrigerant to deliver the same
cooling. That higher mass flow means the compressor needs about 15% more displacement
(a displacement ratio of 1.146), and it draws about 10% more power, which drops the COP
by roughly 9.5%.

The operating pressures barely move, which is a big part of why R-1234yf works as a
near drop-in replacement. The real cost of the switch shows up in compressor sizing and
efficiency: the trade for a far lower-GWP refrigerant is a bigger compressor and a bit
more energy for the same comfort.
