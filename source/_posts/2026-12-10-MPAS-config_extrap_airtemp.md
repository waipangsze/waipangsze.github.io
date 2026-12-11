---
layout: post
title: MPAS | config_extrap_airtemp
categories: [MPAS]
tags: [WRF, MPAS, NWP]
author: wpsze
date: 2026-12-10 06:01:00
math: true
mathjax: true
mathjax_autoNumber: true
mermaid: true
index_img: https://i.imgur.com/3YVpwei.jpeg
banner_img: https://i.imgur.com/3YVpwei.jpeg
---

- [**ECMWF-IFS error-extrap**](https://waipangsze.github.io/2024/11/12/ECMWF-IFS/#error-error-extrap_type-2-not-implemented-for-target_z-zf1nz)

---

- <https://github.com/MPAS-Dev/MPAS-Model/blob/master/src/core_init_atmosphere/mpas_init_atm_vinterp.F>

---

![](https://i.imgur.com/3YVpwei.jpeg)

# config_extrap_airtemp

| Field | Value |
|---|---|
| Name | A.5 interpolation_control `config_extrap_airtemp` |
| Type | character |
| Units | — |
| Description | Method of extrapolation of air temperature above/below first-guess levels. |
| Possible Values | `constant` (last valid value), `linear` (linear extrapolation based on last two values), `lapse-rate` (0.0065 K/m from last valid value) |
| Default | `lapse-rate` |

In MPAS-Atmosphere's vertical interpolation (`vertical_interp` in `mpas_init_atm_vinterp.F`), both `'linear'` (`extrap_type == 1`) and `'lapse-rate'` (`extrap_type == 2`) extrapolate temperature vertically from a reference input height $z_{\text{ref}}$ and temperature $T_{\text{ref}}$ to a target height $z$ outside the input column.

## 1. `'linear'` Extrapolation (`extrap_type == 1`)

Uses the **actual vertical temperature gradient between the two nearest boundary input levels** (for downward extrapolation below the lowest level, index `1` and `2`; for upward extrapolation above the top level, indices `nz` and `nz-1`):

$$\Gamma_{\text{lin}} = \frac{T_2 - T_1}{z_2 - z_1}$$

$$T(z) = T_1 + \Gamma_{\text{lin}} \cdot (z - z_1)$$

* **Downward below lowest input level ($z < z_1$):** `1` is the lowest pressure level (e.g., `1000` hPa at height $z_1$ and temperature $T_1$) and `2` is the next level up (`925` hPa at height $z_2$ and temperature $T_2$). Because $z < z_1$, $(z - z_1)$ is negative: if $\Gamma_{\text{lin}} > 0$ (an inversion where $T_2 > T_1$), $T(z)$ becomes cooler than $T_1$.
* **Upward above highest input level ($z \ge z_{nz}$):** Uses the gradient between the top two input levels (`nz` and `nz-1`), projecting linearly from $(z_{nz}, T_{nz})$.

---

## 2. `'lapse-rate'` Extrapolation (`extrap_type == 2`)

Replaces the data-derived slope with a **fixed standard lapse rate** $\Gamma_{\text{std}} \approx -6.5 \times 10^{-3}\text{ K/m}$ ($-6.5\text{ K/km}$) for downward extrapolation below the lowest input level:

$$T(z) = T_1 + \Gamma_{\text{std}} \cdot (z - z_1)$$

* **Downward below lowest input level ($z < z_1$):** Since $\Gamma_{\text{std}} < 0$ and $(z - z_1) < 0$, the product $\Gamma_{\text{std}} \cdot (z - z_1)$ is **positive**, so temperature increases smoothly downward toward warmer lower-elevation air—even if a local inversion sits between `1000` hPa and `925` hPa.
* **Upward above highest input level ($z \ge z_{nz}$):** Not implemented in `vertical_interp`, which <span style="color: red;">logs `extrap_type == 2 not implemented for target_z >= zf(1,nz)` and flags an error <span>.

---

## 3. `'constant'` Extrapolation (`extrap_type == 0`)

The extrapolated value equals the value at the nearest boundary input level (index `1` at the bottom, index `nz` at the top):

$$T(z) = T_{\text{boundary}}$$

* **Downward below lowest input level ($z < z_1$):** Holds the temperature at the lowest input level (`1000` hPa, height $z_1$):

$$T(z) = T_1$$


* **Upward above highest input level ($z \ge z_{nz}$):** Holds the temperature at the highest input level (`10` hPa, height $z_{nz}$):

$$T(z) = T_{nz}$$

* **No slope / zero vertical temperature gradient in extrapolated layers:** Because $T(z)$ does not change with height outside the input range, it avoids runaway cooling from an inverted `1000–925` hPa gradient (`'linear'`) and avoids forcing a fixed tropospheric lapse rate into regions where it doesn't apply.
* **Works both above and below input levels:** Unlike `'lapse-rate'` (which errors out when `target_z >= zf(1,nz)`), `'constant'` is implemented in both directions.
* **Trade-off:** Holding temperature constant over a thick layer creates a sharp jump in vertical temperature gradient ($\partial T / \partial z$ drops to zero in the extrapolated zone) right at the boundary level ($z_1$ or $z_{nz}$). For example, holding `10` hPa temperature constant up to `30 km` ignores real stratospheric temperature structure above `10` hPa, and holding `1000` hPa temperature constant down into a deep valley ignores adiabatic warming with increasing pressure.

---

## Side-by-Side Comparison

| Aspect | `'constant'` | `'linear'` | `'lapse-rate'`|
| --- | --- | --- | --- |
| Method (`config_extrap_airtemp`) | `extrap_type == 0` | `extrap_type == 1` | `extrap_type == 2` |
| **Slope / Lapse Rate** | --- | Local data gradient $\frac{T_2 - T_1}{z_2 - z_1}$ | Fixed standard lapse rate ($\approx -0.0065\text{ K/m}$) |
| **Below Lowest Level ($z < z_1$)** | $T(z) = T_1$ (below $z_1$) | $T_1 + \frac{T_2 - T_1}{z_2 - z_1}(z - z_1)$ | $T_1 - 0.0065\,(z - z_1)$ |
| **Above Top Level ($z \ge z_{nz}$)** | $T(z) = T_{nz}$ | $T_{nz} + \frac{T_{nz} - T_{nz-1}}{z_{nz} - z_{nz-1}}(z - z_{nz})$ | Not implemented (triggers error) |
| **Sensitivity to Inversions** | Flat profile; avoids slope runaway, creates kink at boundary | High — extrapolates inversions or sharp gradients | Low — smooths via fixed lapse rate |



## For case of IFS as IC 

First, a quick clarification on the `10 hPa` limit: **`'lapse-rate'` is only blocked when `target_z >= zf(1,nz)**` (i.e., when your MPAS model levels reach higher than the `10 hPa` geopotential height, around ~30–31 km). If you keep `config_ztop` around **`26000.0`–`27000.0` m** (26–27 km), your model top stays **below** the `10 hPa` level, meaning you can still use `'lapse-rate'` without hitting that error.

However, **if you keep `config_ztop` at `30000.0` m (30 km) or higher**—forcing upward extrapolation past `10 hPa`—you cannot use `'lapse-rate'` and must choose between **`'constant'`** and **`'linear'`**. Between those two, **`'constant'` is generally the safer choice** for upward extrapolation near `10 hPa`.

---

### Why `'constant'` Is Usually Better Than `'linear'` Above `10 hPa`

* **Avoids stratospheric slope runaway (`'linear'`):** Above `10 hPa` (~30–31 km), temperature gradients in the upper stratosphere / stratopause region can shift sharply between input levels (`50 hPa`, `10 hPa`). Linearly projecting a steep gradient upward to `30+ km` can push temperatures into unphysical extremes, distorting potential temperature ($\theta$), air density ($\rho$), and hydrostatic pressure near the model top.
* **Caps the perturbation (`'constant'`):** Holding temperature constant at the `10 hPa` boundary value (`T_10hPa`) keeps the upper boundary bounded and predictable, even if it creates a kink in $\partial T / \partial z$ right at the `10 hPa` level.

---

### Quick Comparison: `'constant'` vs. `'linear'` When `ztop` Reaches `10 hPa`

| Criterion | `'constant'` (`extrap_type == 0`) | `'linear'` (`extrap_type == 1`) |
| --- | --- | --- |
| **Upward above `10 hPa` (e.g., `ztop = 30 km`)** | **Safer** — holds $T_{10\text{hPa}}$ steady; less risk of extreme stratospheric temperatures | **Riskier** — extrapolates upper-level slope; can overshoot at model top |
| **Downward below `1000 hPa` (e.g., `1040 hPa` / valleys)** | Flat profile ($0^\circ\text{C}$ change); can under-warm valleys | Can over-cool in strong inversions; sensitive to `1000–925 hPa` gradient |
| **Vertical gradient ($\partial T / \partial z$) at boundary** | Step/kink at boundary, zero slope beyond | Continuous slope across boundary, may diverge away from boundary |

---

### Practical Recommendation

1. **Best overall setup:** Lower `config_ztop` to **`26000.0`–`27000.0**` (26–27 km) and use **`config_extrap_airtemp = 'lapse-rate'`**—this avoids upward extrapolation past `10 hPa` altogether while keeping downward extrapolation realistic.
2. **If you must keep `config_ztop = 30000.0` (30 km):** Choose **`config_extrap_airtemp = 'constant'`** over `'linear'` to prevent upward slope runaway near the model top, and pair it with damping/sponge-layer settings in `namelist.atmosphere` if you see top-of-model wave reflection.

### IFS pressure levels

When `config_ztop = 30000.0` (30 km) with IFS pressure levels up to `10 hPa` (~30–31 km), `'lapse-rate'` can hit the `target_z >= zf(1,nz)` error where model levels extend above the top input level. That leaves **`'constant'`** vs. **`'linear'`** for `config_extrap_airtemp`.

### 1. Choose `'linear'` Near the Ground When:

* **The lower atmosphere (`1000`–`925 hPa`) is roughly well-mixed or follows a normal decrease of temperature with height** (no strong surface inversion or cold pool).
* **Surface pressure is near standard (~1000 hPa)** and terrain is moderate, so downward extrapolation below `1000 hPa` only spans a small height interval.
* In those conditions, `'linear'` preserves the local vertical temperature slope from the lowest two pressure levels rather than abruptly flattening the profile at `1000 hPa`.

### 2. Choose `'constant'` Near the Ground When:

* **You have high surface pressure (e.g., `1040 hPa`), deep valleys/basins, or strong near-surface inversions** where `1000 hPa` sits noticeably above the ground and the `1000`–`925 hPa` layer has a strong inversion or steep gradient.
* As we saw earlier, if `1000 hPa` is colder than `925 hPa` (an inversion), `'linear'` extrapolates downward with a negative temperature change that can over-cool and over-densify the near-ground column, whereas `'constant'` holds $T$ at the `1000 hPa` value without amplifying an inversion slope into extra cooling.
* `'constant'` is also safer **at the top (`30 km`)** when `10 hPa` is near or slightly above `30 km`.

---

### Practical Rule of Thumb for Your Setup (`1000–10 hPa` + `ztop = 30 km`)

* Because you have to pick **one** `config_extrap_airtemp` value for both bottom and top in MPAS-A:
* **`'constant'`** is generally the **more conservative choice** when `ztop = 30 km` and high-pressure / inversion / valley cases are part of your run, because it prevents both stratospheric slope runaway near `30 km` and runaway cooling from a strong `1000–925 hPa` inversion near the ground.
* **`'linear'`** is only preferable near the ground if your cases lack strong low-level inversions / high-pressure downward offsets and you specifically want the `1000–925 hPa` vertical gradient carried downward.

## Case: Strong high-pressure system (e.g. use IFS as IC)

For a strong high-pressure system with **surface pressure $p_{\text{sfc}} = 1040\text{ hPa}$** over low/coastal terrain ($z_{\text{sfc}} \approx 0\text{ m}$), the `1000 hPa` input level sits noticeably higher above the ground than usual—typically around **$320\text{–}330\text{ m}$** above sea level.

Because `1000 hPa` is elevated by roughly **$325\text{ m}$** above a sea-level grid point, downward temperature extrapolation to the ground spans **$\Delta z \approx -325\text{ m}$** (taking $z_1$ as the `1000 hPa` height and $z = 0\text{ m}$ as the target height).

---

### 1. Estimating the Height Offset at $1040\text{ hPa}$

Using the hypsometric relation $\Delta z \approx \frac{R_d \bar{T}_v}{g}\ln(p_{\text{sfc}}/1000)$ with $R_d/g \approx 29.27\text{ m/K}$:

* **Cool anticyclone ($\bar{T}_v \approx 280\text{ K}$, $7^\circ\text{C}$):** $z_{1000} - z_{1040} \approx 29.27 \times 280 \times \ln(1.04) \approx \mathbf{321\text{ m}}$
* **Warmer/standard column ($\bar{T}_v \approx 288\text{ K}$, $15^\circ\text{C}$):** $z_{1000} - z_{1040} \approx 29.27 \times 288 \times \ln(1.04) \approx \mathbf{331\text{ m}}$

So for a cell near $z = 0\text{ m}$ with $p_{\text{sfc}} = 1040\text{ hPa}$, downward extrapolation below `1000 hPa` covers roughly **$-325\text{ m}$** (and even more in a deep basin/valley).

---

### 2. Estimated Temperature Change $\Delta T = T(z=0) - T_{1000\text{hPa}}$ Across Methods

Using a representative `1000 hPa` to `925 hPa` thickness of $\Delta z_{12} \approx 650\text{ m}$ and $\Delta z = -325\text{ m}$ from `1000 hPa` to $z = 0\text{ m}$:

#### Case A: Weak Inversion / Mild Anticyclone ($T_{1000} = 5.0^\circ\text{C}$, $T_{925} = 6.0^\circ\text{C}$)

Here the `1000–925 hPa` layer has a mild inversion slope of $\Gamma_{\text{lin}} = (6.0 - 5.0)/650 \approx +0.00154\text{ K/m}$:

* **`'constant'` (`extrap_type == 0`):** $\Delta T = \mathbf{0.0^\circ\text{C}}$ $\rightarrow T(0) = 5.0^\circ\text{C}$
* **`'lapse-rate'` (`extrap_type == 2`, $-0.0065\text{ K/m}$):** $\Delta T = (-0.0065) \times (-325) \approx \mathbf{+2.1^\circ\text{C}}$ $\rightarrow T(0) \approx 7.1^\circ\text{C}$
* **`'linear'` (`extrap_type == 1`):** $\Delta T = (+0.00154) \times (-325) \approx \mathbf{-0.5^\circ\text{C}}$ $\rightarrow T(0) \approx 4.5^\circ\text{C}$

#### Case B: Strong Low-Level Inversion in a High-Pressure System ($T_{1000} = 2.0^\circ\text{C}$, $T_{925} = 9.0^\circ\text{C}$)

High-pressure systems frequently trap cold air near the surface beneath a strong inversion, giving $\Gamma_{\text{lin}} = (9.0 - 2.0)/650 \approx +0.0108\text{ K/m}$ ($+10.8\text{ K/km}$):

* **`'constant'` (`extrap_type == 0`):** $\Delta T = \mathbf{0.0^\circ\text{C}}$ $\rightarrow T(0) = 2.0^\circ\text{C}$
* **`'lapse-rate'` (`extrap_type == 2`):** $\Delta T = (-0.0065) \times (-325) \approx \mathbf{+2.1^\circ\text{C}}$ $\rightarrow T(0) \approx 4.1^\circ\text{C}$
* **`'linear'` (`extrap_type == 1`):** $\Delta T = (+0.0108) \times (-325) \approx \mathbf{-3.5^\circ\text{C}}$ $\rightarrow T(0) \approx -1.5^\circ\text{C}$

---

### Summary Table ($\Delta T$ from `1000 hPa` to $z = 0\text{ m}$ at $p_{\text{sfc}} = 1040\text{ hPa}$, $\Delta z \approx -325\text{ m}$)

| Method (`config_extrap_airtemp`) | Formula Applied ($\Delta z = z - z_{1000}$) | Case A: Mild Inversion ($T_{1000}=5^\circ\text{C}, T_{925}=6^\circ\text{C}$) | Case B: Strong Inversion ($T_{1000}=2^\circ\text{C}, T_{925}=9^\circ\text{C}$) | Upward Extrapolation ($\ge z_{10\text{hPa}}$) |
| --- | --- | --- | --- | --- |
| **`'constant'`** (`0`) | $\Delta T = 0$ | **$\approx 0.0^\circ\text{C}$** | **$\approx 0.0^\circ\text{C}$** | $\Delta T = 0^\circ\text{C}$ (flat above `10 hPa`) |
| **`'lapse-rate'`** (`2`) | $\Delta T = -0.0065\,\Delta z$ | **$\approx +2.1^\circ\text{C}$** | **$\approx +2.1^\circ\text{C}$** | Not implemented (aborts if $z \ge z_{nz}$) |
| **`'linear'`** (`1`) | $\Delta T = \frac{T_{925}-T_{1000}}{z_{925}-z_{1000}}\,\Delta z$ | **$\approx -0.5^\circ\text{C}$** | **$\approx -3.5^\circ\text{C}$** | Uses `10 hPa`–`50 hPa` gradient if $z > z_{10\text{hPa}}$ |

### Key Takeaway for $1040\text{ hPa}$

Under a strong inversion in a $1040\text{ hPa}$ high-pressure system, **`'linear'`** can pull the extrapolated near-surface temperature **$\sim 5\text{–}6^\circ\text{C}$ colder** than **`'lapse-rate'`** ($\approx -3.5^\circ\text{C}$ vs. $+2.1^\circ\text{C}$ change from `1000 hPa`), whereas **`'constant'`** stays fixed at $0^\circ\text{C}$ change.

