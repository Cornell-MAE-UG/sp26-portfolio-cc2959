---
layout: project
title: Automobile Air-Conditioning System
description: Conversion from R-134a to R-1234yf
technologies: [Thermodynamics, Refrigeration]
---

<style>
main.container {
    width: 94% !important;
    max-width: 750px !important;
    margin-left: auto;
    margin-right: auto;
}

main h2 {
    margin-left: 0 !important;
    padding-left: 0 !important;
    text-indent: 0 !important;
}
</style>

<h2 style="margin-left: 0; padding-left: 0; text-indent: 0;">Project Overview</h2>

The objective of this project is to redesign an automobile air-conditioning system using R-1234yf instead of R-134a while maintaining the same cooling capacity and evaporator and condenser temperatures. The performance of the two refrigerants is compared to determine what changes would be necessary for the conversion.

## Design Requirements and Assumptions

| Parameter | Value |
|---|---:|
| Evaporator cooling capacity | 6.50 kW |
| Evaporator temperature | 5°C |
| Condenser temperature | 50°C |
| Compressor isentropic efficiency | 75% |
| Suction superheat | 0 K |
| Liquid subcooling | 0 K |

The system operates at steady state with negligible pressure losses and negligible changes in kinetic and potential energy. Saturated vapor enters the compressor, saturated liquid leaves the condenser, and the expansion valve is isenthalpic.

## Part A: Operating Pressures

Using the R-1234yf saturated-temperature table:

- At 5°C: P₁ = P₄ = 3.73 bar
- At 50°C: P₂ = P₃ = 13.02 bar

The compressor pressure ratio is:

rₚ = P₂ / P₁ = 13.02 / 3.73 = **3.49**

The pressure ratio decreases from 3.64 for R-134a to 3.49 for R-1234yf.

## Part B: Thermodynamic States

### State 1: Compressor Inlet

Using saturated vapor properties at 5°C:

- h₁ = 366.520 kJ/kg
- s₁ = 1.5987 kJ/(kg·K)
- v₁ = 0.0482 m³/kg

### State 3: Condenser Outlet

Using saturated liquid properties at 50°C:

h₃ = 269.850 kJ/kg

### State 4: Expansion Valve Outlet

The expansion valve is isenthalpic:

h₄ = h₃ = 269.850 kJ/kg

From the saturated-temperature table at 5°C:

- h_f = 206.510 kJ/kg
- h_fg = 160.010 kJ/kg

The vapor quality is:

x₄ = (h₄ − h_f) / h_fg

x₄ = (269.850 − 206.510) / 160.010

**x₄ = 0.3959**

State 4 is a saturated liquid-vapor mixture.

### State 2s: Isentropic Compressor Outlet

For isentropic compression:

s₂s = s₁ = 1.5987 kJ/(kg·K)

P₂s = 13.02 bar

Using the saturated-pressure table, interpolate between 13.00 and 13.20 bar.

| Property | 13.00 bar | 13.20 bar |
|---|---:|---:|
| h_f (kJ/kg) | 269.7354 | 270.7084 |
| h_g (kJ/kg) | 391.9461 | 392.2233 |
| s_f (kJ/kg·K) | 1.2309 | 1.2338 |
| s_g (kJ/kg·K) | 1.6093 | 1.6093 |

Interpolation factor:

f = (13.02 − 13.00) / (13.20 − 13.00) = 0.10

Interpolated properties:

- h_f = 269.7354 + 0.10(270.7084 − 269.7354) = 269.8327 kJ/kg
- h_g = 391.9461 + 0.10(392.2233 − 391.9461) = 391.9738 kJ/kg
- s_f = 1.2309 + 0.10(1.2338 − 1.2309) = 1.23119 kJ/(kg·K)
- s_g = 1.6093 kJ/(kg·K)

Since s_f < s₂s < s_g, state 2s is inside the saturation dome rather than in the superheated region.

x₂s = (s₂s − s_f) / (s_g − s_f)

x₂s = (1.5987 − 1.23119) / (1.6093 − 1.23119)

x₂s = 0.9720

h₂s = h_f + x₂s(h_g − h_f)

h₂s = 269.8327 + 0.9720(391.9738 − 269.8327)

**h₂s = 388.55 kJ/kg**

### State 2: Actual Compressor Outlet

Using the compressor isentropic efficiency:

η_c = (h₂s − h₁) / (h₂ − h₁)

h₂ = h₁ + (h₂s − h₁) / η_c

h₂ = 366.520 + (388.55 − 366.520) / 0.75

**h₂ = 395.89 kJ/kg**

Since h₂ > h_g at the condenser pressure, the actual compressor outlet is superheated vapor.

### State Table

| State | P (bar abs.) | Temperature or phase | h (kJ/kg) |
|---|---:|---|---:|
| 1 | 3.73 | 5°C, saturated vapor | 366.520 |
| 2s | 13.02 | Saturated mixture | 388.55 |
| 2 | 13.02 | Superheated vapor | 395.89 |
| 3 | 13.02 | 50°C, saturated liquid | 269.850 |
| 4 | 3.73 | 5°C, saturated mixture | 269.850 |

Additional properties:

- s₁ = s₂s = 1.5987 kJ/(kg·K)
- v₁ = 0.0482 m³/kg
- x₄ = 0.3959
- x₂s = 0.9720

## Part C: System Performance

### 1. Refrigeration Effect

q_e = h₁ − h₄

q_e = 366.520 − 269.850

**q_e = 96.67 kJ/kg**

### 2. Refrigerant Mass Flow Rate

ṁ = Q̇_e / q_e

ṁ = 6.50 / 96.67

**ṁ = 0.06724 kg/s**

### 3. Compressor Power

Ẇ_c = ṁ(h₂ − h₁)

Ẇ_c = 0.06724(395.89 − 366.520)

**Ẇ_c = 1.975 kW**

### 4. Cooling COP

COP = Q̇_e / Ẇ_c

COP = 6.50 / 1.975

**COP = 3.29**

### 5. Condenser Heat Rejection

Q̇_c = Q̇_e + Ẇ_c

Q̇_c = 6.50 + 1.975

**Q̇_c = 8.475 kW**

### 6. Compressor Inlet Volumetric Flow Rate

V̇₁ = ṁv₁

V̇₁ = 0.06724(0.0482)

V̇₁ = 0.003241 m³/s

**V̇₁ = 11.67 m³/h**

## Part D: Evaluation of Refrigerant Conversion

### Performance Comparison

| Quantity | R-134a | R-1234yf |
|---|---:|---:|
| Evaporator pressure (bar abs.) | 3.626 | 3.73 |
| Condenser pressure (bar abs.) | 13.189 | 13.02 |
| Refrigeration effect (kJ/kg) | 129.20 | 96.67 |
| Mass flow rate (kg/s) | 0.05031 | 0.06724 |
| Compressor discharge enthalpy (kJ/kg) | 286.22 | 395.89 |
| Compressor power (kW) | 1.79 | 1.975 |
| Cooling COP | 3.63 | 3.29 |
| Condenser heat rejection (kW) | 8.29 | 8.475 |
| Inlet volumetric flow (m³/h) | 10.19 | 11.67 |
| Pressure ratio | 3.64 | 3.49 |

### 1. Mass Flow Rate

Percent change = (0.06724 − 0.05031) / 0.05031 × 100

**33.65% increase**

R-1234yf has a lower refrigeration effect per unit mass, so a greater mass flow rate is required to maintain the same cooling capacity.

### 2. Volumetric Flow Rate

Percent change = (11.67 − 10.19) / 10.19 × 100

**Approximately 14.5% increase**

### 3. Compressor Displacement

Assuming constant compressor speed and volumetric efficiency:

V_d,yf / V_d,134a = 11.67 / 10.19 = 1.145

The compressor displacement must increase by approximately **14.5%**.

### 4. Compressor Power

Percent change = (1.975 − 1.79) / 1.79 × 100

**10.34% increase**

### 5. Cooling COP

Percent change = (3.29 − 3.63) / 3.63 × 100

**Approximately 9.4% decrease**

The replacement system requires more compressor power to provide the same cooling capacity, resulting in a lower COP.

### 6. Condenser Heat Rejection

Percent change = (8.475 − 8.29) / 8.29 × 100

**2.23% increase**

The condenser must reject slightly more heat because of the increased compressor power.

### 7. Operating Pressures

Evaporator pressure change:

3.73 − 3.626 = +0.104 bar

Percent change = 0.104 / 3.626 × 100 = **+2.87%**

Condenser pressure change:

13.02 − 13.189 = −0.169 bar

Percent change = −0.169 / 13.189





