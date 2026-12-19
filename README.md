# Multi-Regime Turbofan Sensor Validation & Health Monitoring (NASA CMAPSS FD002)

An end-to-end propulsion data validation, thermodynamic performance analysis, and ATP-inspired early-warning health monitoring analysis pipeline developed on the **simulated NASA CMAPSS FD002** multi-regime turbofan fleet (**260 run-to-failure engines, 53,759 flight snapshots, 6 operating conditions, single fault mode: HPC degradation**).

> **Kısa Özet (TR):** Bu proje, NASA CMAPSS FD002 simülasyon verisi üzerinde 6 farklı uçuş rejiminde çalışan 260 turbofan motorunun sensör doğrulama, termodinamik performans ($T_{50}$, $\eta_{c,\text{app}}$, $\text{OPR}$) ve erken uyarı sağlık izleme analizini içermektedir. Normalizasyon ve rejim kümeleme modelleri yalnızca 182 Referans motorunda eğitilmiş, erken dönem yanlış alarm oranı (FAR) 78 bağımsız Test motoru üzerinde değerlendirilmiş ve özet sonuçlar, Python çıktılarına formüllerle bağlı bir Excel doğrulama raporuna aktarılmıştır.

> **Data Provenance & Scope:** All analyses are performed on simulated run-to-failure turbofan trajectories from the NASA Prognostics Data Repository (distributed via the NASA Open Data Portal; *Saxena & Goebel, 2008*) — **not physical test-cell measurements**. Because every simulated unit runs to end-of-life (EOL), post-baseline threshold crossing across all units is an expected property of run-to-failure data rather than a real-world detection accuracy claim.

---

## Executive Summary & Key Results

Preprocessing models (`StandardScaler`, `K-Means` with $k=6$) and healthy operating-regime baselines (Cycles 1–20) are fitted **strictly on an independent Reference Fleet ($n=182$, 70%)** prior to transforming or evaluating the **Held-Out Test Fleet ($n=78$, 30%)**.

| Validation Metric | Held-Out Test ($n=78$) | Full Fleet ($n=260$) | Reference ($n=182$) | Engineering Notes |
| :--- | :---: | :---: | :---: | :--- |
| **$3.0\sigma_{\text{ref}}$ Alert Early-Life FAR** (Cyc 10–20) | **0.00%** (0/78) | 0.00% | 0.00% | Strict full-window MA10; small-sample 95% Wilson CI: `[0.00% – 4.69%]` |
| **$2.0\sigma_{\text{ref}}$ Caution Early-Life FAR** (Cyc 10–20) | **0.00%** (0/78) | 0.00% | 0.00% | Snapshot-level early-life FAR is also 0.00% across all cohorts |
| **Median $2.0\sigma_{\text{ref}}$ Caution Lead Time** (>Cyc 20) | **38.5 cycles** | 37.0 cycles | 37.0 cycles | Unclipped post-baseline advance window (max: 116 Test / 131 Fleet) |
| **Median $3.0\sigma_{\text{ref}}$ Alert Lead Time** (>Cyc 20) | **14.0 cycles** | 15.0 cycles | 15.0 cycles | Unclipped high-confidence alert window (max: 39 Test / 59 Fleet) |
| **Primary $3.0\sigma_{\text{ref}}$ Trigger — Thermal ($T_{50}$)** | **98.7%** (77/78) | 97.3% (253/260) | 96.7% (176/182) | Dominant thermal margin erosion (LPT outlet temperature rise) |
| **Primary $3.0\sigma_{\text{ref}}$ Trigger — Eff. ($\eta_{c,\text{app}}$)** | **1.3%** (1/78) | 2.7% (7/260) | 3.3% (6/182) | Direct aerodynamic compression efficiency loss |
| **Primary $3.0\sigma_{\text{ref}}$ Trigger — OPR** | **0.0%** (0/78) | 0.0% (0/260) | 0.0% (0/182) | Secondary pressure-ratio loss (lags $T_{50}$ and $\eta_{c,\text{app}}$) |
| **Mean EOL $\Delta T_{50}$ Shift** (Final 10 cyc) | **+11.72 K** | +11.76 K | +11.78 K | Relative to independent Reference regime baseline |
| **Mean EOL $\Delta \eta_{c,\text{app}}$ Shift** (Final 10 cyc) | **−1.33 pp** | −1.34 pp | −1.34 pp | Cold-air standard ($\gamma = 1.4$), Station 2 → 30 (Fan+LPC+HPC) |
| **Mean EOL $\Delta \text{OPR}$ Shift** (Final 10 cyc) | **−0.38%** | −0.39% | −0.39% | Relative overall pressure ratio ($P_{30}/P_2$) loss |

---

## Methodology & Modeling Assumptions

1. **SI Unit Standardization & ISA Sanity Check:** Converts raw imperial sensor outputs (`°R`, `psia`, `lbm/s`) into SI units (`K`/`°C`, `bar`, `kg/s`) and verifies sea-level static snapshots against International Standard Atmosphere (ISA) reference conditions ($T_0 = 288.15\text{ K}$, $P_0 = 1.01325\text{ bar}$).
2. **Independent Multi-Regime Normalization:** Performs a deterministic 70/30 engine-level split (`RANDOM_STATE = 42`) *before* fitting `StandardScaler` and `K-Means` ($k=6$) on altitude, Mach number, and throttle resolver angle (TRA). Healthy regime means and standard deviations are calibrated exclusively on Cycles 1–20 of the 182 Reference engines.
3. **21-Channel Instrumentation Characterization:** Audits all 21 SI sensor channels across the fleet for within-regime monotonic wear correlation (Spearman $\rho$), End-of-Life signal-to-noise ratio (SNR), high-frequency noise, quantization/static behavior, and out-of-sample early-life spike rate on the 78 Test engines. While `Ps30` ranks highest statistically in this descriptive audit, the downstream monitoring gate uses physically interpretable ATP-aligned performance quantities ($T_{50}$, $\eta_{c,\text{app}}$, and $\text{OPR}$).
4. **First-Principles Thermodynamic Tracking:** Computes Overall Pressure Ratio ($\text{OPR} = P_{30}/P_2$) and Apparent Overall Compression Efficiency ($\eta_{c,\text{app}}$, cold-air standard $\gamma = 1.4$ across Fan+LPC+HPC, Station 2 → 30). Across the fleet, $\Delta \eta_{c,\text{app}}$ and $\Delta T_{50}$ co-vary strongly ($r = -0.633$, $\rho = -0.608$, OLS slope $= -4.89\text{ K/pp}$); this co-variation is consistent with Brayton-cycle thermal compensation under HPC degradation while reflecting the shared aging trajectory.
5. **Strict Causal Early-Warning Gate:** Applies pre-specified single-cycle reference limits ($2.0\sigma_{\text{ref}}$ Caution, $3.0\sigma_{\text{ref}}$ Alert) to strict full-window causal MA10 trajectories (`min_periods=10`, leaving Cycles 1–9 as warm-up `NaN`). Because MA10 reduces high-frequency variance relative to single-cycle $\sigma_{\text{ref}}$, the effective limits in MA10 dispersion units are wider, contributing to the low observed early-life FAR. Early-life FAR (Cycles 10–20) is strictly separated from post-baseline lead times (Cycle > 20) so early exceedances never inflate lead-time tails.
6. **Automated Live-Formula Excel Workbook:** Exports a 5-sheet engineering validation workbook (`reports/FD002_Health_Monitoring_Report.xlsx`) with live Excel formulas (`COUNTIF`, `MEDIAN`, `AVERAGE`, `MIN`, `MAX`, `SUM`) and a 9-point Python-vs-Excel reconciliation audit (**9/9 `ALL PASS`**, tolerance $< 10^{-6}$).

---

## Visual Walkthrough

### 1. Six-Regime Operating Envelope
![Six-Regime Operating Envelope](figures/Fig1_Flight_Envelope_Regimes.png)

### 2. Multi-Regime Normalization & Strict Causal MA10 Filtering
![Raw vs Normalized Degradation](figures/Fig2_Raw_vs_Normalized_Degradation.png)

### 3. 21-Channel Instrumentation & Sensitivity Audit
![21-Channel Instrumentation Audit](figures/Fig3_Instrumentation_Sensor_Audit.png)

### 4. Fleet-Wide Thermodynamic Degradation Dashboard
![Thermodynamic Performance Dashboard](figures/Fig4_Thermodynamic_Performance_Dashboard.png)

### 5. Post-Baseline Early-Warning Lead Times & Trigger Breakdown
![Early-Warning Validation](figures/Fig5_Early_Warning_Validation.png)

---

## Repository Structure

```text
turbofan-health-monitoring-fd002/
├── FD002_Health_Monitoring.ipynb              # Complete 7-cell reproducible analysis pipeline
├── data/
│   └── train_FD002.txt                        # NASA CMAPSS FD002 dataset
├── figures/
│   ├── Fig1_Flight_Envelope_Regimes.png
│   ├── Fig2_Raw_vs_Normalized_Degradation.png
│   ├── Fig3_Instrumentation_Sensor_Audit.png
│   ├── Fig4_Thermodynamic_Performance_Dashboard.png
│   └── Fig5_Early_Warning_Validation.png
├── reports/
│   └── FD002_Health_Monitoring_Report.xlsx    # 5-sheet live-formula validation workbook
├── requirements.txt                           # Python dependencies
└── README.md
```

---

## How to Reproduce

1. **Clone or download the repository:** The dataset (`data/train_FD002.txt`, sourced from the [NASA Open Data Portal — CMAPSS Jet Engine Simulated Data](https://data.nasa.gov/dataset/cmapss-jet-engine-simulated-data)) is included in the `data/` folder.
2. **Install dependencies:**
   ```bash
   pip install -r requirements.txt
   ```
3. **Run the pipeline:** Open `FD002_Health_Monitoring.ipynb` from the repository root in Jupyter or Google Colab and select **Restart & Run All**. In Colab, clone the repository or upload `train_FD002.txt` to `data/` before running. All 5 figures and the 5-sheet Excel validation workbook are regenerated deterministically (`RANDOM_STATE = 42`). If LibreOffice is installed, Excel formulas are recalculated automatically; otherwise, open and save `reports/FD002_Health_Monitoring_Report.xlsx` in Microsoft Excel to update cached formula values.

---

## Limitations

- Data are simulated (NASA CMAPSS), not physical test-cell measurements.
- Early-life false-alarm rate is measured only in Cycles 10–20 (11 strongly autocorrelated MA10 values per engine) on 78 test engines; 0/78 means "none observed", with a 95% upper bound of 4.69%.
- All engines run to failure, so post-baseline threshold crossing is expected and false-alarm behaviour in mid-life cannot be assessed.
- The monitor is effectively T50-driven (T50 is the first-breach channel in 253/260 engines).
- Thresholds are expressed in single-cycle reference σ and applied to MA10; they are wider than 2σ/3σ in MA10 units.
- η_c,app uses constant γ = 1.4 over Fan+LPC+HPC and is an apparent trend indicator, not a component efficiency.
- The early-life window (Cycles 10–20) and the full-window MA10 were revised after inspecting test results, so the test fleet is not strictly untouched; the sensor audit and EOL shifts use all 260 engines and are descriptive only.

---

## Reference

- Saxena, A., & Goebel, K. (2008). *Turbofan Engine Degradation Simulation Data Set*. NASA Ames Prognostics Data Repository, NASA Ames Research Center, Moffett Field, CA.

## Author

**Yusuf Cantürk** — Aeronautical Engineering Student  
[GitHub](https://github.com/Yusuf-Canturk)
