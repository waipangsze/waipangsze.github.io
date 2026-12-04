---
layout: post
title: NWP | CFD | Roughness Length K_s/z0
categories: [NWP]
tags: [NWP, MPAS, WRF, OpenFOAM, CFD, HPC, Roughness Length, K_s, z0]
author: wpsze
date: 2026-10-16 06:08:00
math: true
mathjax: true
mathjax_autoNumber: true
mermaid: true
index_img: https://i.imgur.com/tCo9ler.png
banner_img: https://i.imgur.com/tCo9ler.png
---

From Gemini

---

While both parameters quantify surface roughness in fluid dynamics and boundary layer meteorology, they are defined in fundamentally different contexts and represent different equivalent scales.

| Metric | Equivalent Sand-Grain Roughness Length ($k_s$) | Aerodynamic Roughness Length ($z_0$) |
| --- | --- | --- |
| **Primary Domain** | Pipe/conduit flow, hydraulics, engineered surfaces (Nikuradse / Moody chart) | Atmospheric boundary layer, environmental fluid mechanics, meteorology |
| **Physical Concept** | Diameter of uniform, tightly packed silica sand grains that yields the same friction loss | Height above the ground at which logarithmic velocity profile extrapolates to zero |
| **Typical Scale** | Physical grain height (millimeters to centimeters) | Micro-scale distance parameter (often $z_0 \approx k_s / 30$) |
| **Main Equation** | Used in friction factor $f(Re, k_s/D)$ (e.g., Colebrook-White) | Used in the log-law velocity profile: $u(z) = \frac{u_*}{\kappa} \ln\left(\frac{z}{z_0}\right)$ |

{% note primary %}
Aerodynamic Roughness Length ($z_0$): Height above the ground at which logarithmic velocity profile extrapolates to zero
{% endnote %}

---

## Key Conceptual Differences

### 1. Definition and Physical Origin

* **Equivalent Sand-Grain Roughness ($k_s$):** Introduced by Johann Nikuradse through experiments where uniform grains of sand were glued inside pipes. It maps any arbitrary surface roughness (corrugated walls, commercial steel, concrete) to an equivalent, uniform sand-grain size that produces the exact same hydraulic head loss or friction factor $f$ at high Reynolds numbers.
* **Aerodynamic Roughness Length ($z_0$):** Originates from Prandtl's boundary layer theory and logarithmic velocity distribution over rough boundaries. It is the virtual zero-velocity height ($u(z_0) = 0$) obtained by extrapolating the mean logarithmic wind profile down toward the wall or ground.

### 2. Relationship Between $k_s$ and $z_0$

In fully rough turbulent wall-bounded flows, the logarithmic law of the wall can be written in two equivalent standard forms:

**Pipe / Engineering Form ($k_s$):**


$$u(z)^+ = \frac{1}{\kappa} \ln\left(\frac{z}{k_s}\right) + B$$


*(where $\kappa \approx 0.41$ is the von Kármán constant, and $B \approx 8.5$ for fully rough surfaces)*

**Atmospheric / Boundary Layer Form ($z_0$):**


$$u(z)^+ = \frac{1}{\kappa} \ln\left(\frac{z}{z_0}\right)$$

Equating the two formulations yields the exact mathematical conversion:


$$B = -\frac{1}{\kappa} \ln(z_0 / k_s) \implies \frac{z_0}{k_s} = e^{-\kappa B}$$

Substituting standard boundary layer values ($\kappa = 0.40–0.41$ and $B = 8.5$):


$$\frac{z_0}{k_s} \approx \frac{1}{30} \quad \left(\text{or } z_0 \approx 0.033 \, k_s\right)$$

This means the aerodynamic roughness length $z_0$ is roughly **$1/30^{\text{th}}$** of the physical equivalent sand-grain roughness height $k_s$.

---

## Conversion Summary for Practical Engineering

* **To find $z_0$ from sand roughness $k_s$:**

$$z_0 \approx \frac{k_s}{30}$$


* **To find $k_s$ from aerodynamic roughness $z_0$:**

$$k_s \approx 30 \cdot z_0$$

![<https://www2.mmm.ucar.edu/wrf/users/tutorial/presentation_pdfs/202101/dudhia_physics_surface.pdf>](https://i.imgur.com/7Me4fSB.png)
![Abolafia-Rosenzweig, R., He, C., Burns, S. P., & Chen, F. (2021). Implementation and evaluation of a unified turbulence parameterization throughout the canopy and roughness sublayer in Noah-MP snow simulations. Journal of Advances in Modeling Earth Systems, 13, e2021MS002665. https://doi.org/10.1029/2021MS002665 ](https://i.imgur.com/tCo9ler.png)

# AIJ 建築 CFD 指的是日本建築學會（Architectural Institute of Japan, AIJ）

AIJ 建築 CFD 指的是日本建築學會（Architectural Institute of Japan, AIJ）針對建築周圍與都市行人風環境所制定的計算流體力學（CFD）模擬指引與驗證基準。它提供了一套標準化的建模規範與風洞/實測對照案例，用來確保風場模擬的可信度。你也可以直接參考[日本建築學會都市風環境 CFD 預測指南](https://www.aij.or.jp/%20jpn/publish/cfdguide/index_e.htm) 取得官方基準資料。

## 核心建模與設定重點（以高雷諾數 RANS 實務為例）

- 計算域大小：阻塞率（Blockage ratio）通常控制在 < 3%。單體建築的入口、側向與上方邊界建議 ≥ 5H（H 為建築高度），出口則建議 ≥ 15H。
- 周圍環境與評估區：周邊建築與街區建模範圍通常涵蓋水平距離 ≥ 5H，而重點評估區域（如行人高度風場）多集中在目標建築 1H 半徑內加密處理。
- 網格設定：建築各邊至少約 10 個網格，網格拉伸比（stretching ratio）建議 ≤ 1.3，近壁面需配置邊界層網格，且不建議使用一階迎風差分（first-order upwind）以避免數值擴散過大。
- 邊界與紊流模型：常見搭配冪次律（Power law）或對數律入口風剖面與地面粗糙度設定。標準 k-ε 模型在迎風撞擊區容易高估紊流動能 k，修正版 k-ε 或 DSM 等模型可改善地面風速預測，但背風區 k 可能偏低。

## 地面粗糙度設定與「剖面衰減」陷阱

在商業軟體（如 ANSYS Fluent、Star-CCM+、OpenFOAM）中使用標準壁面函數（Standard Wall Function）時，地面粗糙度通常透過等效沙粒粗糙度高度（$k_{s}$）與粗糙度常數（$C_{s}$）來控制：

- $k_{s}$ 與 z₀ 的換算關係（Blocken 等人提出，也是 AIJ/COST 實務標準）：

$$
k_{s}=\frac{9.793\,z_{0}}{C_{s}}
$$

- 若軟體預設 $C_s = 0.5$，則 $k_s \approx 19.59 \, z_0$（在 Fluent 中若限制 $k_{s}$ 不能大於第一層網格中心高度 $y_{p}$，則需調大 $C_{s}$ 來降低所需的 $k_{s}$）。
- 常見地貌的 z₀ 參考值：
  - 開闊平坦地／草地：z₀ ≈ 0.01–0.03 m
  - 郊區／低密度住宅：z₀ ≈ 0.1–0.3 m
  - 都市建築群：z₀ ≈ 0.5–2.0 m

### 實務操作建議

{% note primary %}
避免在已建立的實體建築群內重複疊加高粗糙度：

- 如果你的幾何模型已經把周邊建築一棟棟建出來了，建築群區域內的地面只需設為一般都市路面粗糙度（例如 z₀ ≈ 0.01–0.05 m），
- 在已經把周邊建築物一棟棟建出來的核心區域內，建築物本身已經提供了主要的形狀阻力（Form drag），地面只需反映「柏油路、人行道、低矮花圃」的微小摩擦
- **高粗糙度只用在沒有建立實體建築的遠場空地緩衝區**。
- 建築物外牆與屋頂的風場分離主要取決於建築的幾何銳角，表面材質摩擦的影響相對次要
{% endnote %}

{% note primary %}
先跑空流場（Empty Domain Test）：正式放入建築物前，先用相同的網格與邊界條件跑一次空計算域，

- **檢查入口剖面與目標建築位置的剖面是否一致**；
- 若誤差過大，需調整 $k_{s}$、$C_{s}$ 或第一層網格高度。
{% endnote %}

1. 避免在已建立的實體建築群內重複疊加高粗糙度：如果你的幾何模型已經把周邊建築一棟棟建出來了，建築群區域內的地面只需設為一般都市路面粗糙度（例如 z₀ ≈ 0.01–0.05 m），高粗糙度只用在沒有建立實體建築的遠場空地緩衝區。
2. 先跑空流場（Empty Domain Test）：正式放入建築物前，先用相同的網格與邊界條件跑一次空計算域，檢查入口剖面與目標建築位置的剖面是否一致；若誤差過大，需調整 $k_{s}$、$C_{s}$ 或第一層網格高度。

#### 檢查「入口剖面」與「目標建築位置的剖面」是否一致

檢查「入口剖面」與「目標建築位置的剖面」是否一致，是為了確認風吹過空地時沒有提前變形或減速（即「非預期邊界層發展」，Unintended Streamwise Gradients）。
<span style="color: blue;">如果兩者不一致，代表你的數值邊界條件和地面粗糙度設定在物理上互相打架，會直接污染後續建築周圍的模擬結果</span>：


1. 為什麼風剖面會在半路變形？

- 數學設定與壁面公式不匹配：入口給的風速剖面（例如冪次律）與地面粗糙度壁面函數（基於對數律）若沒有完美對應，氣流一進入計算域，地面摩擦力就會強行重新塑造風速分佈。
- 網格尺度衝突（$k_s > y_p$ 問題）：在多數 CFD 軟體中，如果地面粗糙度高度（$k_{s}$）大於第一層網格中心高度（$y_{p}$），壁面函數會強行把 $k_{s}$ 截斷成 $y_{p}$，導致地面阻力比預期小，近地面的風速反而會異常加速。

2. 不一致會帶來什麼嚴重後果？

- 你給的入口風速不是建築實際吹到的風速：假設你設定目標建築高度處的風速是 10 m/s，但如果風剖面在抵達建築前就已經加速到 12 m/s 或減速到 8 m/s，你算出來的所有風壓、風力與行人風速都會跟著失真。
- 無法區分「建築效應」與「數值誤差」：行人風環境評估看的是「蓋了建築之後，風速改變了多少（風速比 $U/U_0$）」。如果空流場本身的風速就在沿途變化，你就不知道目標區域的風速變化究竟是建築物引起的，還是網格與邊界設定造成的假象。

3. 實務上怎麼判斷「夠一致」？

- 在空計算域中，分別提取入口處（Inlet）與未來建築物中心位置（Incident Profile）的垂直風速 $U(z)$ 與紊流動能 $k(z)$ 曲線並疊圖比較。
- 標準做法：在建築物高度範圍內（尤其是行人高度 1.5–2 m 到屋頂高度 H），兩條曲線的誤差通常要控制在 5% 以內（越接近重合越好）。

#### 無滑移壁面（No-slip wall）

在 AIJ 與都市風環境 CFD 模擬中，無論是遠場空地還是實體建築群，所有的實體表面都必須設定為 無滑移壁面（No-slip wall），並在幾乎所有高雷諾數大氣模擬中統一選用標準壁面函數（Standard Wall Function, SWF）。
以下是各區域的邊界條件與壁面函數選擇細節：

1. 速度邊界條件：一律 No-slip（無滑移）

- 遠場空地地面：No-slip wall（搭配高粗糙度參數 $k_s, C_s$ 產生大氣邊界層阻力）。
- 實體建築群內的地面：No-slip wall（搭配低粗糙度路面參數）。
- 實體建築表面（牆面與屋頂）：No-slip wall（設為光滑壁面 $k_s = 0$）。
- 注意：在整個計算域中，只有計算域的頂部（Top）與左右兩側（Sides）會設為 Slip wall（滑移壁面） 或 Symmetry（對稱邊界），目的是避免遠場邊界產生多餘的剪應力干擾氣流。

##### 實務設定對照總表

1. 遠場緩衝區地面（Far-field Ground）
   1. 邊界類型：Wall (No-slip)
   2. 粗糙度設定：Rough Wall（輸入高 $k_{s}$ 與調整後的 $C_{s}$，維持大氣風剖面）
2. 核心街區地面（Urban Ground）
   1. 邊界類型：Wall (No-slip)
   2. 粗糙度設定：Rough Wall（輸入低 $k_s \approx 0.1\text{–}0.2\text{ m}$，$C_s = 0.5\text{–}1.0$，代表柏油路面）
3. 建築物外牆與屋頂（Buildings）
   1. 邊界類型：Wall (No-slip)
   2. 粗糙度設定：Smooth Wall（$k_s = 0\text{ m}$）
4. 計算域頂面與側面（Top & Lateral Boundaries）
   1. 邊界類型：Symmetry 或 Specified Shear = 0（Slip Wall）

#### 網格 y⁺ 的配合檢查

- 使用 Standard Wall Function 時，確保大部分壁面的無因次距離 y⁺ > 30（通常在 30 到 300 之間，<span style="color: blue;">**大尺度都市模擬有時會到數千**</span>）。
- 只要第一層網格高度控制在 0.1 m – 0.5 m 左右，通常都能自然落在這個安全區間內。

##### 為何 CFD 壁面網格可直接設 $\Delta y_1 = 0.1\text{–}0.5\text{ m}$ 而不嚴格要求 $30 < y^+ < 100$

在計算流體力學（CFD）的壁面網格劃分中，之所以可以直接設定第一層網格厚度（$\Delta y_1$）為 $0.1\text{ m}$ 或最大 $0.5\text{ m}$，而不嚴格要求無因次壁面距離落在 $30 < y^+ < 100$ 的對數律層（Log-law region），主要是基於模擬目的、幾何尺度與壁面函數（Wall Function）的適用彈性。具體原因如下：

###### 1. 巨觀流場模擬對邊界層細節要求較低

- **研究重點不同**：當模擬對象是大型幾何空間（例如建築風環境、大氣邊界層、大型工業廠房通風或大型水庫）時，分析重點通常在於整體流場分佈、主要渦流結構或遠場風速，而非壁面附近的表面摩擦力（Wall Shear Stress）或熱傳遞精確值。
- **壁面影響佔比小**：在此類大尺度模型中，黏性底層與緩衝層相對於整個計算域極為薄弱，簡化近壁面解析度對整體宏觀流場的結果影響有限。

###### 2. 高雷諾數與大尺度下的 $y^+$ 實際表現

- **網格數量的物理限制**：在尺度達數十至數百公尺的模擬中，若強制要求 $30 < y^+ < 100$，第一層網格往往需要縮小至毫米（mm）級別，這會導致總網格數量呈指數級暴增，使計算資源與時間成本無法負荷。
- **標準壁面函數的高 $y^+$ 容忍度**：在工業界常用的高雷諾數湍流模型（如標準 $k$-$\epsilon$ 模型）搭配標準壁面函數（Standard Wall Functions）時，對數律層在理論上的有效上限可延伸至 $y^+ \approx 300$ 甚至更高（視雷諾數而定）。只要 $y^+$ 仍處於對數律層的廣義範圍內，壁面函數依然能提供足夠準確的速度剖面估算。

###### 3. 可擴展壁面函數（Scalable Wall Functions）的應用

- **避免網格過密或過疏的誤差**：現代 CFD 軟體普遍採用可擴展壁面函數或全 $y^+$ 處理方式（All-$y^+$ Wall Treatment）。這類演算法能透過數學修正，自動處理較粗的近壁面網格，避免因 $y^+$ 偏高而導致邊界層計算崩潰或嚴重失真。

###### 總結：什麼時候可以這樣設定？

| 模擬情境 | 是否適合直接設為 $0.1\text{ m} \sim 0.5\text{ m}$ | 原因說明 |
|:---|:---|:---|
| 建築風場 / 城市微氣候 / 大型通風 | **適合** | 幾何尺度大，關注宏觀流線與風壓分佈，節省龐大網格成本。 |
| 阻力係數（$C_d$）/ 壁面熱傳 / 邊界層分離 | **不適合** | 必須精確解析黏性底層（$y^+ \approx 1$）或嚴格控制對數律層（$30 < y^+ < 100$），否則阻力與熱傳誤差極大。 |