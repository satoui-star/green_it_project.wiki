# ÉLYSIA — Complete Technical Wiki
**Full documentation: code, calculations, methodology & sources**

> Source: extracted and reformatted from the project wiki PDF provided. fileciteturn0file0

---

## Table of contents
1. [Project overview](#project-overview)  
2. [Architecture](#architecture)  
3. [Core formulas & calculations](#core-formulas--calculations)  
4. [Reference data (`reference_data_API.py`)](#reference-data-reference_data_apipy)  
5. [Calculator engine (`calculator.py`)](#calculator-engine-calculatorpy)  
6. [Screen-by-screen logic](#screen-by-screen-logic)  
7. [CO₂ methodology](#co₂-methodology)  
8. [Strategy selection algorithm](#strategy-selection-algorithm)  
9. [Fleet analysis module](#fleet-analysis-module)  
10. [ROI calculation](#roi-calculation)  
11. [Data sources & citations](#data-sources--citations)  
12. [Common issues & fixes](#common-issues--fixes)  
13. [Quick reference](#quick-reference)

---

## Project overview

### What is Élysia?
Élysia is a decision-support tool for sustainable IT procurement. It helps organizations:
- Quantify the financial and environmental impact of their IT fleet
- Compare strategies for adopting refurbished devices
- Generate executive-ready reports and action plans

### Key objectives
1. **CAPEX optimization** — Reduce IT procurement costs through refurbished adoption  
2. **CO₂ reduction** — Align with LIFE 360 sustainability targets (e.g., **-20% by 2026**)  
3. **Risk management** — Maintain quality standards (e.g., Grade A+) to protect employee satisfaction

### Target users
- IT Procurement Directors  
- CSR / Sustainability Officers  
- CFOs and finance teams  
- CIOs and IT leadership  

---

## Architecture

### File structure
```text
green_it_project/
├── main.py                 # Streamlit app entry point
├── audit_ui.py              # Main UI logic (7 screens)
├── calculator.py            # Calculation engine (all formulas)
├── reference_data_API.py    # Constants and reference data
├── credibility_ui.py        # Methodology display
├── methodology.py           # Methodology content
├── utils_ui.py              # UI helper functions
└── assets/
    └── logo.png
```

### Design principles
1. **Separation of concerns**
   - `reference_data_API.py` = data only (no logic)
   - `calculator.py` = logic only (no UI)
   - `audit_ui.py` = UI only (no hardcoded values)
2. **Single source of truth**
   - All constants are defined in `reference_data_API.py`
   - Calculator imports reference data
   - UI imports calculator
3. **Transparency**
   - Every calculation can include a “proof” object
   - Sources are cited for reference data
   - Users can trace numbers back to origins

### Data flow (conceptual)
```mermaid
flowchart TD
  U[User inputs<br/>(fleet size, refresh cycle,<br/>geography, refurb rate...)] --> R[reference_data_API.py<br/>(prices, CO₂ factors,<br/>grid factors, catalog)]
  R --> C[calculator.py<br/>(ShockCalculator, HopeCalculator,<br/>StrategySimulator, ROI...)]
  C --> UI[audit_ui.py<br/>(screen rendering, charts, exports)]
  UI --> O[Outputs<br/>(KPIs, recommendations,<br/>action plans, reports)]
```

---

## Core formulas & calculations

### Master equation — annual CAPEX savings
```text
annual_savings = (fleet_size / refresh_cycle) * refurb_rate * price_delta
```
Where:
- `fleet_size`: total number of devices (e.g., 3,000)  
- `refresh_cycle`: years between replacements (e.g., 5)  
- `refurb_rate`: refurbished share (e.g., 0.40)  
- `price_delta`: Price(new) − Price(refurb) (e.g., €1,150 − €679 = €471)

### Step-by-step breakdown
```python
annual_replacements = fleet_size / refresh_cycle
refurb_devices = annual_replacements * refurb_rate

avg_price_new = 1150                # € (Gartner 2023)
price_ratio = 0.59                  # Refurb = 59% of new (Back Market 2024)
avg_price_refurb = avg_price_new * price_ratio   # €679

price_delta = avg_price_new - avg_price_refurb   # €471
annual_savings = refurb_devices * price_delta
```

### Quick reference (examples)
| Fleet size | Cycle | Refurb rate | Replacements/yr | Refurb units/yr | Annual savings |
|---:|---:|---:|---:|---:|---:|
| 150 | 5 yr | 40% | 30 | 12 | €5,652 |
| 3,000 | 5 yr | 40% | 600 | 240 | €113,040 |
| 3,000 | 4 yr | 40% | 750 | 300 | €141,300 |
| 12,500 | 4 yr | 40% | 3,125 | 1,250 | €588,750 |
| 75,000 | 4 yr | 40% | 18,750 | 7,500 | €3,532,500 |

---

## Reference data (`reference_data_API.py`)

### Purpose
Single source of truth for all constants, prices, and reference values.

### Key structures (examples)
```python
AVERAGES = {
    "device_price_eur": 1150,                 # Gartner IT Asset Management 2023
    "device_co2_manufacturing_kg": 365,        # Dell Circular Economy Report 2023
    "device_co2_annual_kg": 50,                # Use-phase emissions (model assumption)
    "salary_eur": 65000,                       # Average employee salary (for proxies)
    "working_days_per_year": 220,
    "hours_per_day": 8,
}

REFURB_CONFIG = {
    "co2_savings_rate": 0.80,                  # 80% CO₂ saved vs new (GHG Protocol / LCA refs)
    "price_ratio": 0.59,                       # Refurb = 59% of new (Back Market 2024)
    "energy_penalty": 0.10,                    # 10% higher energy use (older hardware)
    "equivalent_age_years": 1.5,               # Refurb starts at ~1.5y equivalent age
}

GRID_CARBON_FACTORS = {
    "FR": {"factor": 0.052, "name": "France"},         # EEA 2023
    "DE": {"factor": 0.385, "name": "Germany"},
    "GB": {"factor": 0.207, "name": "United Kingdom"},
    "IT": {"factor": 0.316, "name": "Italy"},
    "US": {"factor": 0.390, "name": "United States"},
    "CN": {"factor": 0.555, "name": "China"},
}
```

### Strategy catalog (examples)
```python
STRATEGIES = {
    "do_nothing": {
        "name": "Do Nothing",
        "description": "Continue current policy with no changes",
        "refurb_rate": 0.0,
        "lifecycle_years": 4,
        "recovery_rate": 0.0,
        "implementation_months": 0,
    },
    "lifecycle_extension": {
        "name": "Lifecycle Extension",
        "description": "Extend device lifecycle from 4 to 5 years",
        "refurb_rate": 0.0,
        "lifecycle_years": 5,
        "recovery_rate": 0.0,
        "implementation_months": 6,
    },
    "refurb_25": {
        "name": "25% Refurbished",
        "description": "Conservative approach - 25% refurbished adoption",
        "refurb_rate": 0.25,
        "lifecycle_years": 4,
        "recovery_rate": 0.5,
        "implementation_months": 6,
    },
    "refurb_40": {
        "name": "40% Refurbished",
        "description": "Balanced approach - 40% refurbished adoption",
        "refurb_rate": 0.40,
        "lifecycle_years": 4,
        "recovery_rate": 0.7,
        "implementation_months": 9,
    },
    "refurb_60": {
        "name": "60% Refurbished",
        "description": "Aggressive adoption - 60% refurbished for maximum impact",
        "refurb_rate": 0.60,
        "lifecycle_years": 4,
        "recovery_rate": 0.8,
        "implementation_months": 12,
    },
}
```

---

## Calculator engine (`calculator.py`)

### Overview
The calculator module provides all computation logic. It imports constants from `reference_data_API.py` and exposes clean APIs for the UI.

### Device catalog (example)
```python
DEVICES = {
    "Laptop (Standard)": {
        "price_new_eur": 1150,
        "price_refurb_eur": 679,
        "co2_manufacturing_kg": 365,
        "power_kw": 0.03,
        "lifespan_months": 48,
        "category": "Laptop",
        "refurb_available": True,
    },
    "Laptop (Performance)": {
        "price_new_eur": 1800,
        "price_refurb_eur": 1062,
        "co2_manufacturing_kg": 450,
        "power_kw": 0.045,
        "lifespan_months": 48,
        "category": "Laptop",
        "refurb_available": True,
    },
    "Desktop (Standard)": {
        "price_new_eur": 900,
        "price_refurb_eur": 531,
        "co2_manufacturing_kg": 280,
        "power_kw": 0.08,
        "lifespan_months": 60,
        "category": "Desktop",
        "refurb_available": True,
    },
}
```

### Disposal costs
```python
DISPOSAL_COST_WITH_DATA = 14   # € per device (LVMH refurb partner Jan 2025)
DISPOSAL_COST_NO_DATA = 25     # € per device (standard WEEE processing)
```

### Main classes

#### `ShockCalculator` (Act 1 — Shock)
Purpose: calculate **Cost of Inaction** metrics (Screen 2)

**Stranded value** (residual value of current fleet):
```python
def calculate_stranded_value(fleet_size, avg_age, avg_price):
    # Formula: Fleet × Price × Remaining Value %
    # Remaining Value = 0.70 ** age  # 30% depreciation per year
    remaining_value_pct = 0.70 ** avg_age
    value = fleet_size * avg_price * remaining_value_pct
    return {
        "value": value,
        "calculation": {
            "fleet_size": fleet_size,
            "avg_price": avg_price,
            "avg_age": avg_age,
            "remaining_value_pct": remaining_value_pct,
        }
    }
```
Example (from the spec):
```text
3,000 × €1,150 × 0.70^3.5 ≈ €990K
```

**Avoidable CO₂** (switching to refurbished):
```python
def calculate_avoidable_co2(fleet_size, refresh_cycle, refurb_rate):
    # Annual Replacements × Refurb Rate × CO₂/Device × Savings Rate
    annual_replacements = fleet_size / refresh_cycle
    co2_per_device = 365     # kg manufacturing
    savings_rate = 0.80      # 80% saved vs new
    avoidable_kg = annual_replacements * refurb_rate * co2_per_device * savings_rate
    return {
        "value_kg": avoidable_kg,
        "value_tonnes": avoidable_kg / 1000,
        "calculation": {
            "annual_replacements": annual_replacements,
            "refurb_rate": refurb_rate,
            "co2_per_device_kg": co2_per_device,
            "savings_rate": savings_rate,
        }
    }
```
Example (3,000 devices, 5-year cycle, 40% refurb):
```text
(3,000 ÷ 5) × 0.40 × 365 × 0.80 = 70,080 kg ≈ 70 t CO₂
```

#### `HopeCalculator` (Act 2 — Hope)
Purpose: compare baseline vs one strategy (Screen 3)

Core idea:
- Baseline = **100% new** replacement stream
- Strategy = mix of new + refurb using `refurb_rate` and `price_ratio`
- Output = cost savings and CO₂ reduction vs baseline

#### `StrategySimulator` (Act 4 — Strategy)
Purpose: compare all strategies side-by-side (Screen 4)

Outputs per strategy typically include:
- `co2_reduction_pct`
- `annual_savings_eur`
- `time_to_target_months`
- `reaches_target` (e.g., reaches **-20%**)

Example for 3,000 devices:
| Strategy | Refurb rate | CO₂ reduction | Annual savings | Reaches -20%? |
|---|---:|---:|---:|---|
| Do Nothing | 0% | 0% | €0 | No |
| Lifecycle Extension | 0% | ~0% | €0 | No |
| 25% Refurbished | 25% | -16% | €56,520 | No |
| 40% Refurbished | 40% | -32% | €113,040 | Yes |
| 60% Refurbished | 60% | -48% | €169,560 | Yes |

#### `FleetInsightsGenerator`
Purpose: generate executive insights from uploaded fleet data (Screen 5)

Benchmark-style constants (examples):
```python
BENCHMARKS = {
    "avg_fleet_age_years": 3.2,
    "age_risk_threshold_years": 4.0,
    "productivity_cost_per_old_device_eur": 450,  # Gartner 2023 (proxy)
    "typical_refurb_eligible_pct": 0.65,
}
```

Refurb savings proof (correct approach):
```python
annual_replacements = fleet_size / refresh_cycle
refurb_devices_per_year = annual_replacements * strategy_refurb_rate
price_delta = AVERAGES["device_price_eur"] * (1 - REFURB_CONFIG["price_ratio"])
potential_savings = refurb_devices_per_year * price_delta
```

#### `SimpleROICalculator`
Purpose: compute return multiple + payback (Screen 7)

```python
annual_replacements = fleet_size / refresh_cycle_years
incremental_rate = refurb_rate - current_refurb_rate
devices_switching = annual_replacements * incremental_rate

annual_savings = devices_switching * savings_per_device
transition_cost = devices_switching * DISPOSAL_COST_WITH_DATA

return_multiple = (annual_savings * years) / transition_cost
payback_months = int((transition_cost / annual_savings) * 12)
```

Example (3,000 devices, 5-year cycle, 40% refurb):
```text
Devices switching: 600 × 40% = 240
Annual savings: 240 × €471 = €113,040
Transition cost: 240 × €14 = €3,360
5-year savings: €565,200
Return multiple: 168×
Payback: ~0.35 month
```

---

## Screen-by-screen logic

### Screen 1 — Calibration
Purpose: collect inputs
- Fleet size (Small/Medium/Large/Enterprise)
- Refresh cycle (3–6 years)
- Current refurb adoption (0–50%)
- Geography (FR/DE/GB/IT/US)
- Target reduction (-10% to -50%)

Stored in session state (example):
```python
st.session_state.calibration = {
    "fleet_size": 3000,
    "refresh_rate_years": 5,
    "current_refurb_pct": 0.0,
    "geography": "FR",
    "target_pct": -20,
}
```

### Screen 2 — Cost of Inaction
Purpose: show consequences of doing nothing
- Stranded value (€, big number)
- Avoidable CO₂ (t, big number)
- Warning if target unreachable

### Screen 3 — What’s Possible
Purpose: compare baseline vs recommended
- Cost bar chart (baseline vs strategy)
- Delta savings
- CO₂ reduction + timeline (months)

### Screen 4 — Strategy Selection
Purpose: choose a strategy
- Conservative / Balanced / Aggressive cards
- Highlight recommended (usually 40%)

### Screen 5 — Fleet Upload
Purpose: refine estimates with real data
- Validation report (rows, columns)
- Summary stats (fleet size, avg age, at-risk devices)
- Insights with proofs
- Confidence upgrade: MEDIUM → HIGH

### Screen 6 — Device Simulator
Purpose: individual device-level recommendations
- KEEP / NEW / REFURBISHED
- TCO breakdown
- CO₂ breakdown

### Screen 7 — Executive Dashboard
Purpose: leadership-ready summary
- 3 KPIs (CAPEX savings, CO₂ reduction, return multiple)
- Strategy cards recap
- 90-day action plan
- Export buttons

---

## CO₂ methodology

### Manufacturing vs usage
Total lifecycle CO₂ ≈ **Manufacturing + Usage**

Why manufacturing dominates (typical laptop):
- Manufacturing: **~365 kg**
- Usage: often **small** (depends on grid and power)

Usage example (France grid):
```python
power_kw = 0.03
hours_per_year = 1600
grid_factor_fr = 0.052  # kg CO2 / kWh
annual_usage_co2 = power_kw * hours_per_year * grid_factor_fr
# 0.03 * 1600 * 0.052 = ~2.5 kg/year
```

### Refurb processing footprint
Refurb processing CO₂ (example): **~73 kg**, covering:
- Inspection & testing
- Data wiping
- Cleaning / cosmetic refresh
- Minor repairs
- Repackaging & certification

Savings rate:
```text
(365 − 73) / 365 ≈ 80% saved vs new
```

---

## Strategy selection algorithm

### Risk-based selector (concept)
Goal: present **3 distinct options** (Conservative / Balanced / Ambitious), and recommend one based on risk appetite.

```python
class RiskBasedSelector:
    @staticmethod
    def pick_by_risk_appetite(results, risk_appetite="balanced"):
        sorted_by_refurb = sorted(results, key=lambda r: get_refurb_rate(r))
        conservative = sorted_by_refurb[0]
        ambitious = sorted_by_refurb[-1]
        balanced = sorted_by_refurb[len(sorted_by_refurb)//2]

        if risk_appetite == "conservative":
            recommended = conservative
        elif risk_appetite == "aggressive":
            recommended = ambitious
        else:
            recommended = balanced

        return {
            "conservative": conservative,
            "recommended": recommended,
            "ambitious": ambitious,
        }
```

---

## Fleet analysis module

### Device category extraction (example logic)
```python
class DeviceCategoryExtractor:
    LAPTOP_PATTERNS = [
        "laptop", "macbook", "thinkpad", "latitude", "elitebook",
        "xps", "spectre", "zenbook", "ideapad", "yoga", "carbon"
    ]
    DESKTOP_PATTERNS = [
        "desktop", "imac", "optiplex", "elitedesk", "prodesk",
        "thinkcentre", "workstation", "mac mini", "mac pro"
    ]

    @staticmethod
    def categorize_device(device_name: str) -> str:
        name = device_name.lower()
        if any(p in name for p in DeviceCategoryExtractor.LAPTOP_PATTERNS):
            return "Laptop"
        if any(p in name for p in DeviceCategoryExtractor.DESKTOP_PATTERNS):
            return "Desktop"
        return "Other"
```

---

## ROI calculation

### What we measure
**Investment (transition cost)**
- Disposal/data wipe: **€14/device** (partner rate, when real fleet data is provided)

**Returns (savings)**
- Price delta per device: **€471**
- Annual savings: devices switching × €471

### Why “return multiple” (not ROI%)
ROI% can look misleadingly huge for tiny transition costs.  
Return multiple is clearer for leadership:  
> “For every €1 invested, you get €X back over Y years.”

Formula:
```python
return_multiple = (annual_savings * years) / transition_cost
```

---

## Data sources & citations

### Pricing data
| Data point | Value | Source | Year |
|---|---:|---|---:|
| Average new laptop price | €1,150 | Gartner IT Asset Management Report | 2023 |
| Refurbished price ratio | 59% | Back Market Business Pricing | 2024 |
| Disposal cost (with data wipe) | €14 | LVMH refurb partner | Jan 2025 |

### Environmental data
| Data point | Value | Source | Year |
|---|---:|---|---:|
| Laptop manufacturing CO₂ | 365 kg | Dell Circular Economy Report | 2023 |
| Refurbished CO₂ savings | 80% | GHG Protocol / Back Market LCA | 2023 |
| Grid carbon (France) | 0.052 kg/kWh | European Environment Agency | 2023 |
| Grid carbon (Germany) | 0.385 kg/kWh | European Environment Agency | 2023 |

### Productivity data (proxy)
| Data point | Value | Source | Year |
|---|---:|---|---:|
| Productivity loss for devices >4 years | 3–5% | Gartner IT Productivity Study | 2023 |
| Estimated cost per old device | €450/year | Derived from salary proxies | — |

### Quality standards (examples)
| Standard | Description | Source |
|---|---|---|
| Grade A+ | Zero defects at 30cm, 52-point test | Back Market certification |
| Battery | >85% capacity or replaced | Industry standard |
| Data wipe | DoD 5220.22-M | Military specification |
| Warranty | Next Business Day on-site | Vendor SLA |

---

## Common issues & fixes

### Issue: “€5,658 vs €113,000” mismatch
**Cause:** fleet size differs between screens (demo upload vs calibration).  
**Fix:** explain it explicitly:
> “€5,658 is based on the 150-device demo sample. On the 3,000-device fleet, it’s €113,040. Same formula, different scale.”

### Issue: insight shows wrong savings number
**Cause:** calculation used hardcoded values (e.g., refresh cycle fixed at 4) or wrong denominator.  
**Fix:** always use:
- the **selected** `refresh_cycle`
- the **selected strategy** `refurb_rate`
- the **price delta**, not a percentage of price

### Issue: CO₂ calculations don’t match
Checklist:
```python
# WRONG:
annual_replacements = fleet_size / 4  # hardcoded cycle

# CORRECT:
annual_replacements = fleet_size / refresh_cycle
refurb_devices = annual_replacements * strategy_refurb_rate
potential_savings = refurb_devices * price_delta

# Baseline (100% new):
baseline_co2 = annual_replacements * 365

# With refurbished:
new_co2 = annual_replacements * (1 - refurb_rate) * 365
refurb_co2 = annual_replacements * refurb_rate * 73
total_co2 = new_co2 + refurb_co2

reduction_pct = (total_co2 - baseline_co2) / baseline_co2 * 100
```

---

## Quick reference

### Master formulas
```text
ANNUAL SAVINGS  = (Fleet ÷ Cycle) × Refurb Rate × €471
CO₂ AVOIDED     = (Fleet ÷ Cycle) × Refurb Rate × 292 kg
```
Notes:
- €471 = €1,150 − €679  
- 292 kg = 365 kg − 73 kg (≈80% saved)

### Key constants
**Prices**
- New laptop: €1,150  
- Refurb laptop: €679 (59% of new)  
- Price delta: €471  

**CO₂**
- New manufacturing: 365 kg  
- Refurb processing: 73 kg  
- Savings per unit: 292 kg (≈80%)  

**Costs**
- Disposal/data wipe: €14/device  

### Strategy summary
| Strategy | Refurb rate | Savings (3,000 devices, 5y cycle) | CO₂ reduction | Risk |
|---|---:|---:|---:|---|
| Lifecycle extension | 0% | €0 | ~0% | None |
| Conservative | ~20–25% | ~€57K | ~-16% | Low |
| Balanced (recommended) | 40% | €113K | -32% | Medium |
| Aggressive | 60% | €170K | -48% | Higher |

### Verification checklist
- [ ] Fleet size matches across screens  
- [ ] Refresh cycle is consistent (4 vs 5 years)  
- [ ] Price delta is €471 (from reference data)  
- [ ] CO₂ savings rate is 80%  
- [ ] Refurb rate matches selected strategy  

---

**Wiki prepared for Élysia — LVMH Green IT Project**  
_Last updated in source document: January 2025._
