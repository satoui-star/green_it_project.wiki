ÉLYSIA — COMPLETE TECHNICAL WIKI
Full Documentation: Code, Calculations, Methodology & Sources
# 📋 TABLE OF CONTENTS
1. Project Overview
2. Architecture
3. Core Formula & Calculations
4. Reference Data (reference_data_API.py)
5. Calculator Engine (calculator.py)
6. Screen-by-Screen Logic
7. CO₂ Methodology
8. Strategy Selection Algorithm
9. Fleet Analysis Module
10. ROI Calculation
11. Data Sources & Citations
12. Common Issues & Fixes
13. Quick Reference
1. PROJECT OVERVIEW
# What is Élysia?
Élysia is a decision-support tool for sustainable IT procurement. It helps organizations:
Quantify the financial and environmental impact of their IT fleet
Compare strategies for adopting refurbished devices
Generate executive-ready reports and action plans
# Key Objectives
1. 2. 3. CAPEX Optimization — Reduce IT procurement costs through refurbished adoption
CO₂ Reduction — Meet LIFE 360 sustainability targets (-20% by 2026)
Risk Management — Ensure quality standards (Grade A+) for employee satisfaction
# Target Users
IT Procurement Directors
* CSR / Sustainability Officers
* CFOs and Finance Teams
* CIOs and IT Leadership
# 2. ARCHITECTURE
## File Structure
green_it_project/ green_it_project/
├── main.py ├── main.py # Streamlit app entry point
# Streamlit app entry point
├── audit_ui.py ├── audit_ui.py # Main UI logic (7 screens)
# Main UI logic (7 screens)
├── calculator.py ├── calculator.py # Calculation engine (all formulas)
# Calculation engine (all formulas)
├── reference_data_API.py ├── reference_data_API.py # Constants and reference data
# Constants and reference data
├── credibility_ui.py # Methodology display
├── credibility_ui.py # Methodology display
├── methodology.py # Methodology content
├── methodology.py # Methodology content
├── utils_ui.py ├── utils_ui.py # UI helper functions
# UI helper functions
└── assets/
└── assets/
└── logo.png
└── logo.png
## Data Flow
┌─────────────────────────────────────────────────────────────────────┐ ┌─────────────────────────────────────────────────────────────────────┐
│ USER INPUTS │
│ USER INPUTS │
│ (Fleet size, refresh cycle, geography, refurb rate, etc.) │
│ (Fleet size, refresh cycle, geography, refurb rate, etc.) │
└─────────────────────────────────────────────────────────────────────┘ └─────────────────────────────────────────────────────────────────────┘
│ │
▼ ▼
┌─────────────────────────────────────────────────────────────────────┐ ┌─────────────────────────────────────────────────────────────────────┐
│ reference_data_API.py │
│ reference_data_API.py │
│ (Prices, CO₂ factors, grid factors, device catalog) │
│ (Prices, CO₂ factors, grid factors, device catalog) │
└─────────────────────────────────────────────────────────────────────┘ └─────────────────────────────────────────────────────────────────────┘
│ │
▼ ▼
┌─────────────────────────────────────────────────────────────────────┐ ┌─────────────────────────────────────────────────────────────────────┐
│ calculator.py │
│ calculator.py │
│ (ShockCalculator, HopeCalculator, StrategySimulator, etc.) │
│ (ShockCalculator, HopeCalculator, StrategySimulator, etc.) │
└─────────────────────────────────────────────────────────────────────┘ └─────────────────────────────────────────────────────────────────────┘
│ │
▼ ▼
┌─────────────────────────────────────────────────────────────────────┐ ┌─────────────────────────────────────────────────────────────────────┐
│ audit_ui.py │
│ audit_ui.py │
│ (Screen rendering, user interactions, data visualization) │
│ (Screen rendering, user interactions, data visualization) │
└─────────────────────────────────────────────────────────────────────┘ └─────────────────────────────────────────────────────────────────────┘
│ │
▼ ▼
┌─────────────────────────────────────────────────────────────────────┐ ┌─────────────────────────────────────────────────────────────────────┐
│ OUTPUTS │
│ OUTPUTS │
│ (KPIs, charts, recommendations, action plans, reports) │
│ (KPIs, charts, recommendations, action plans, reports) │
└─────────────────────────────────────────────────────────────────────┘ └─────────────────────────────────────────────────────────────────────┘
# Design Principles
## 1. Separation of Concerns
reference
data
_
_
API.py = Data only (no logic)
calculator.py = Logic only (no UI)
audit
_
ui.py = UI only (no hardcoded values)
2. Single Source of Truth
All constants defined in reference
data
_
_
API.py
Calculator imports from reference data
UI imports from calculator
## 3. Transparency
* Every calculation includes a "proof" object
* Sources cited for all reference data
* User can trace any number back to its origin
# 3. CORE FORMULA & CALCULATIONS
The Master Equation
python
# ANNUAL CAPEX SAVINGS
# ANNUAL CAPEX SAVINGS
annual_savings annual_savings = = ( (fleet_size fleet_size / / refresh_cycle refresh_cycle) ) * * refurb_rate refurb_rate * * price_delta price_delta
# Where: # Where:
# - fleet_size: Total number of devices (e.g., 3000) # - fleet_size: Total number of devices (e.g., 3000)
# - refresh_cycle: Years between replacements (e.g., 5)
# - refresh_cycle: Years between replacements (e.g., 5)
# - refurb_rate: Percentage refurbished (e.g., 0.40)
# - refurb_rate: Percentage refurbished (e.g., 0.40)
# - price_delta: Price(new) - Price(refurb) = €1,150 - €679 = €471 # - price_delta: Price(new) - Price(refurb) = €1,150 - €679 = €471
Step-by-Step Breakdown
Step 1: Calculate Annual Replacements
python
annual_replacements annual_replacements = = fleet_size fleet_size / / refresh_cycle refresh_cycle
# Example: # Example:
# 3,000 devices ÷ 5 years = 600 devices/year # 3,000 devices ÷ 5 years = 600 devices/year
Step 2: Calculate Refurbished Devices
python
refurb_devices refurb_devices = = annual_replacements annual_replacements * * refurb_rate refurb_rate
# Example: # Example:
# 600 devices × 40% = 240 refurbished devices # 600 devices × 40% = 240 refurbished devices
Step 3: Calculate Price Delta
python
avg_price_new avg_price_new = = 1150 1150 # € (Gartner 2023) # € (Gartner 2023)
price_ratio price_ratio = = 0.59 0.59 # Back Market 2024 # Back Market 2024
avg_price_refurb avg_price_refurb = = avg_price_new avg_price_new * * price_ratio price_ratio # €679 # €679
price_delta price_delta = = avg_price_new avg_price_new -
- avg_price_refurb avg_price_refurb # €471 # €471
Step 4: Calculate Annual Savings
python
annual_savings annual_savings = = refurb_devices refurb_devices * * price_delta price_delta
# Example: # Example:
# 240 × €471 = €113,040 # 240 × €471 = €113,040
Quick Reference Table
Fleet Size Cycle Rate Replacements Refurb Units Savings
150 5 yr 40% 30 12 €5,652
3,000 5 yr 40% 600 240 €113,040
3,000 4 yr 40% 750 300 €141,300
12,500 4 yr 40% 3,125 1,250 €588,750
75,000 4 yr 40% 18,750 7,500 €3,532,500
4. REFERENCE DATA (reference_data_API.py)
Purpose
Single source of truth for all constants, prices, and reference values.
Key Data Structures
A VERAGES
python
AVERAGES AVERAGES = = { {
"device_price_eur" "device_price_eur": : 1150 1150,, # Gartner IT Asset Management 2023
# Gartner IT Asset Management 2023
"device_co2_manufacturing_kg" "device_co2_manufacturing_kg": : 365 365,, # Dell Circular Economy Report 2023 # Dell Circular Economy Report 2023
"device_co2_annual_kg" "device_co2_annual_kg": : 50 50,, # Use-phase emissions # Use-phase emissions
"salary_eur" "salary_eur": : 65000 65000,, # Average employee salary
# Average employee salary
"working_days_per_year" "working_days_per_year": : 220 220,,
"hours_per_day" "hours_per_day": : 8 8,,
} }
REFURB_CONFIG
python
REFURB_CONFIG REFURB_CONFIG = = { {
"co2_savings_rate" "co2_savings_rate": : 0.80 0.80,, # 80% CO₂ saved vs new (GHG Protocol)
# 80% CO₂ saved vs new (GHG Protocol)
"price_ratio" "price_ratio": : 0.59 0.59,, # Refurb = 59% of new price (Back Market 2024) # Refurb = 59% of new price (Back Market 2024)
# 10% higher energy use (older hardware)
"energy_penalty" "energy_penalty": : 0.10 0.10,, # 10% higher energy use (older hardware)
"equivalent_age_years" "equivalent_age_years": : 1.5 1.5,, # Refurb starts at ~1.5 years equivalent age # Refurb starts at ~1.5 years equivalent age
} }
GRID_CARBON_FACTORS
python
GRID_CARBON_FACTORS = = { {
GRID_CARBON_FACTORS
"FR" "FR": : { {"factor" "factor": : 0.052 0.052,, "name" "name": : "France" "France"} },, # EEA 2023 # EEA 2023
"DE" "DE": : { {"factor" "factor": : 0.385 0.385,, "name" "name": : "Germany" "Germany"} },,
"GB" "GB": : { {"factor" "factor": : 0.207 0.207,, "name" "name": : "United Kingdom" "United Kingdom"} }, ,
"IT" "IT": : { {"factor" "factor": : 0.316 0.316,, "name" "name": : "Italy" "Italy"} },,
"US" "US": : { {"factor" "factor": : 0.390 0.390,, "name" "name": : "United States" "United States"} }, ,
"CN" "CN": : { {"factor" "factor": : 0.555 0.555,, "name" "name": : "China" "China"} },,
} }
STRATEGIES
python
STRATEGIES STRATEGIES = = { {
"do_nothing" "do_nothing": : { {
"name" "name": : "Do Nothing" "Do Nothing",,
"description" "description": : "Continue current policy with no changes" "Continue current policy with no changes", ,
"refurb_rate" "refurb_rate": : 0.0 0.0,,
"lifecycle_years" "lifecycle_years": : 4 4,,
"recovery_rate" "recovery_rate": : 0.0 0.0,,
"implementation_months" "implementation_months": : 0 0,,
} },,
"lifecycle_extension" "lifecycle_extension": : { {
"name" "name": : "Lifecycle Extension" "Lifecycle Extension",,
"description" "description": : "Extend device lifecycle from 4 to 5 years" "Extend device lifecycle from 4 to 5 years", ,
"refurb_rate" "refurb_rate": : 0.0 0.0,,
"lifecycle_years" "lifecycle_years": : 5 5,,
"recovery_rate" "recovery_rate": : 0.0 0.0,,
"implementation_months" "implementation_months": : 6 6,,
} },,
"refurb_25" "refurb_25": : { {
"name" "name": : "25% Refurbished" "25% Refurbished",,
"description" "description": : "Conservative approach - 25% refurbished adoption" "Conservative approach - 25% refurbished adoption", ,
"refurb_rate" "refurb_rate": : 0.25 0.25,,
"lifecycle_years" "lifecycle_years": : 4 4,,
"recovery_rate" "recovery_rate": : 0.5 0.5,,
"implementation_months" "implementation_months": : 6 6,,
} },,
"refurb_40" "refurb_40": : { {
"name" "name": : "40% Refurbished" "40% Refurbished",,
"description" "description": : "Balanced approach - 40% refurbished adoption" "Balanced approach - 40% refurbished adoption", ,
"refurb_rate" "refurb_rate": : 0.40 0.40,,
"lifecycle_years" "lifecycle_years": : 4 4,,
"recovery_rate" "recovery_rate": : 0.7 0.7,,
"implementation_months" "implementation_months": : 9 9,,
} },,
"refurb_60" "refurb_60": : { {
"name" "name": : "60% Refurbished" "60% Refurbished",,
"description" "description": : "Aggressive adoption - 60% refurbished for maximum impact" "Aggressive adoption - 60% refurbished for maximum impact", ,
"refurb_rate" "refurb_rate": : 0.60 0.60,,
"lifecycle_years" "lifecycle_years": : 4 4,,
"recovery_rate" "recovery_rate": : 0.8 0.8,,
"implementation_months" "implementation_months": : 12 12,,
} },,
} }
DEVICES Catalog
python
DEVICES DEVICES = = { {
"Laptop (Standard)" "Laptop (Standard)": : { {
"price_new_eur" "price_new_eur": : 1150 1150,,
"price_refurb_eur" "price_refurb_eur": : 679 679,,
"co2_manufacturing_kg" "co2_manufacturing_kg": : 365 365,,
"power_kw" "power_kw": : 0.03 0.03,,
"lifespan_months" "lifespan_months": : 48 48,,
"category" "category": : "Laptop" "Laptop",,
"refurb_available" "refurb_available": : True True,,
} },,
"Laptop (Performance)" "Laptop (Performance)": : { {
"price_new_eur" "price_new_eur": : 1800 1800,,
"price_refurb_eur" "price_refurb_eur": : 1062 1062,,
"co2_manufacturing_kg" "co2_manufacturing_kg": : 450 450,,
"power_kw" "power_kw": : 0.045 0.045,,
"lifespan_months" "lifespan_months": : 48 48,,
"category" "category": : "Laptop" "Laptop",,
"refurb_available" "refurb_available": : True True,,
} },,
"Desktop (Standard)" "Desktop (Standard)": : { {
"price_new_eur" "price_new_eur": : 900 900,,
"price_refurb_eur" "price_refurb_eur": : 531 531,,
"co2_manufacturing_kg" "co2_manufacturing_kg": : 280 280,,
"power_kw" "power_kw": : 0.08 0.08,,
"lifespan_months" "lifespan_months": : 60 60,,
"category" "category": : "Desktop" "Desktop",,
"refurb_available" "refurb_available": : True True,,
} },,
# ... more devices # ... more devices
} }
DISPOSAL_COST
python
DISPOSAL_COST_WITH_DATA
DISPOSAL_COST_WITH_DATA = = 14 14 # € per device (LVMH Refurb Partner Jan 2025) # € per device (LVMH Refurb Partner Jan 2025)
DISPOSAL_COST_NO_DATA = = 25 25 DISPOSAL_COST_NO_DATA
# € per device (standard WEEE processing)
# € per device (standard WEEE processing)
5. CALCULATOR ENGINE (calculator.py)
Overview
The calculator module provides all computation logic. It imports constants from exports clean APIs for the UI.
reference
data
_
_
API.py and
Main Classes
ShockCalculator
Purpose: Calculate "Cost of Inaction" metrics (Screen 2)
python
class class ShockCalculator ShockCalculator: :
"""Act 1 - Shock: stranded value + avoidable CO2.""" """Act 1 - Shock: stranded value + avoidable CO2."""
@staticmethod @staticmethod
def def calculate calculate( (
fleet_size fleet_size: : int int, ,
avg_age avg_age: : float float = = 3.5 3.5,,
refresh_cycle refresh_cycle: : int int = = 4 4,,
target_pct target_pct: : int int = = -
-20 20,,
geo_code geo_code: : str str = = "FR" "FR",,
current_refurb_pct current_refurb_pct: : float float = = 0.0 0.0,,
base_strategy_key base_strategy_key: : str str = = "refurb_40" "refurb_40",,
-> > ShockResult ShockResult: :
) ) -
# Calculate stranded value (total residual value of fleet) # Calculate stranded value (total residual value of fleet)
stranded stranded = = calculate_stranded_value calculate_stranded_value( (
fleet_size fleet_size= =fleet_size fleet_size,,
avg_age avg_age= =float float( (avg_age avg_age) ),,
avg_price avg_price= =avg_new_price avg_new_price,,
) )
# Calculate avoidable CO₂ # Calculate avoidable CO₂
avoidable avoidable = = calculate_avoidable_co2 calculate_avoidable_co2( (
fleet_size fleet_size= =fleet_size fleet_size,,
refresh_cycle refresh_cycle= =refresh_cycle refresh_cycle,,
refurb_rate refurb_rate= =base_refurb_rate base_refurb_rate,,
) )
return return ShockResult ShockResult( (
stranded_value_eur stranded_value_eur= =stranded stranded[ ["value" "value"] ],,
avoidable_co2_tonnes avoidable_co2_tonnes= =avoidable avoidable[ ["value_tonnes" "value_tonnes"] ], ,
stranded_calculation stranded_calculation= =stranded stranded[ ["calculation" "calculation"] ], ,
co2_calculation co2_calculation= =avoidable avoidable[ ["calculation" "calculation"] ],,
) )
Stranded Value Formula:
python
def def calculate_stranded_value calculate_stranded_value( (fleet_size fleet_size,, avg_age avg_age,, avg_price avg_price) ): :
""" """
Calculate total residual value of current fleet. Calculate total residual value of current fleet.
Formula: Fleet × Price × Remaining Value %
Formula: Fleet × Price × Remaining Value %
Where: Remaining Value = 0.70^(age) Where: Remaining Value = 0.70^(age) # 30% depreciation per year
# 30% depreciation per year
""" """
remaining_value_pct remaining_value_pct = = 0.70 0.70 ** ** avg_age avg_age
value value = = fleet_size fleet_size * * avg_price avg_price * * remaining_value_pct remaining_value_pct
return return { {
"value" "value": : value value, ,
"calculation" "calculation": : { {
"fleet_size" "fleet_size": : fleet_size fleet_size,,
"avg_price" "avg_price": : avg_price avg_price,,
"avg_age" "avg_age": : avg_age avg_age,,
"remaining_value_pct" "remaining_value_pct": : remaining_value_pct remaining_value_pct, ,
} }
} }
# Example: # Example:
# 3,000 × €1,150 × 0.70^3.5 = 3,000 × €1,150 × 0.29 = €1,000,500 ≈ €990K # 3,000 × €1,150 × 0.70^3.5 = 3,000 × €1,150 × 0.29 = €1,000,500 ≈ €990K
Avoidable CO₂ Formula:
python
def def calculate_avoidable_co2 calculate_avoidable_co2( (fleet_size fleet_size,, refresh_cycle refresh_cycle, , refurb_rate refurb_rate) ): :
""" """
Calculate CO₂ that could be avoided by switching to refurbished.
Calculate CO₂ that could be avoided by switching to refurbished.
Formula: Annual Replacements × Refurb Rate × CO₂/Device × Savings Rate
Formula: Annual Replacements × Refurb Rate × CO₂/Device × Savings Rate
""" """
annual_replacements annual_replacements = = fleet_size fleet_size / / refresh_cycle refresh_cycle
co2_per_device co2_per_device = = 365 365 # kg (manufacturing) # kg (manufacturing)
savings_rate savings_rate = = 0.80 0.80 # 80% savings for refurbished # 80% savings for refurbished
avoidable_kg avoidable_kg = = annual_replacements annual_replacements * * refurb_rate refurb_rate * * co2_per_device co2_per_device * * savings_rate savings_rate
return return { {
"value_kg" "value_kg": : avoidable_kg avoidable_kg,,
"value_tonnes" "value_tonnes": : avoidable_kg avoidable_kg / / 1000 1000,,
"calculation" "calculation": : { {
"annual_replacements" "annual_replacements": : annual_replacements annual_replacements, ,
"refurb_rate" "refurb_rate": : refurb_rate refurb_rate,,
"co2_per_device_kg" "co2_per_device_kg": : co2_per_device co2_per_device,,
"savings_rate" "savings_rate": : savings_rate savings_rate,,
} }
} }
# Example: # Example:
# (3,000 ÷ 5) × 0.40 × 365 × 0.80 = 600 × 0.40 × 365 × 0.80 = 70,080 kg = 70t # (3,000 ÷ 5) × 0.40 × 365 × 0.80 = 600 × 0.40 × 365 × 0.80 = 70,080 kg = 70t
HopeCalculator
Purpose: Compare current trajectory vs strategy (Screen 3)
python
class class HopeCalculator HopeCalculator: :
"""Act 2 - Hope: baseline vs one strategy.""" """Act 2 - Hope: baseline vs one strategy."""
@staticmethod @staticmethod
def def calculate calculate( (
fleet_size fleet_size: : int int, ,
avg_age avg_age: : float float = = 3.5 3.5,,
refresh_cycle refresh_cycle: : int int = = 4 4,,
target_pct target_pct: : int int = = -
-20 20,,
strategy_key strategy_key: : str str = = "refurb_40" "refurb_40",,
current_refurb_pct current_refurb_pct: : float float = = 0.0 0.0,,
) ) -
-> > HopeResult HopeResult: :
# Get prices from reference data
# Get prices from reference data
new_price new_price = = AVERAGES AVERAGES[ ["device_price_eur" "device_price_eur"] ] # €1,150 # €1,150
new_mfg new_mfg = = AVERAGES AVERAGES[ ["device_co2_manufacturing_kg" "device_co2_manufacturing_kg"] ] # 365 kg # 365 kg
refurb_price refurb_price = = new_price new_price * * REFURB_CONFIG REFURB_CONFIG[ ["price_ratio" "price_ratio"] ] # €679 # €679
refurb_mfg refurb_mfg = = new_mfg new_mfg * * ( (1 1 -
- REFURB_CONFIG REFURB_CONFIG[ ["co2_savings_rate" "co2_savings_rate"] ]) ) # 73 kg # 73 kg
# Baseline (current approach - 100% new)
# Baseline (current approach - 100% new)
base_repl base_repl = = fleet_size fleet_size / / refresh_cycle refresh_cycle # 600 # 600
base_co2_kg base_co2_kg = = base_repl base_repl * * new_mfg new_mfg # 600 × 365 = 219,000 kg # 600 × 365 = 219,000 kg
base_cost base_cost = = base_repl base_repl * * new_price new_price # 600 × €1,150 = €690,000 # 600 × €1,150 = €690,000
# Strategy (e.g., 40% refurbished) # Strategy (e.g., 40% refurbished)
s_refurb s_refurb = = STRATEGIES STRATEGIES[ [strategy_key strategy_key] ][ ["refurb_rate" "refurb_rate"] ] # 0.40 # 0.40
s_repl s_repl = = fleet_size fleet_size / / refresh_cycle refresh_cycle # 600 # 600
# Cost with strategy # Cost with strategy
s_cost s_cost = = s_repl s_repl * * ( (( (1 1 -
- s_refurb s_refurb) ) * * new_price new_price + + s_refurb s_refurb * * refurb_price refurb_price) )
# = 600 × (0.60 × €1,150 + 0.40 × €679) # = 600 × (0.60 × €1,150 + 0.40 × €679)
# = 600 × (€690 + €271.60) # = 600 × (€690 + €271.60)
# = 600 × €961.60 = €576,960 # = 600 × €961.60 = €576,960
# CO₂ with strategy
# CO₂ with strategy
s_co2_kg s_co2_kg = = s_repl s_repl * * ( (( (1 1 -
- s_refurb s_refurb) ) * * new_mfg new_mfg + + s_refurb s_refurb * * refurb_mfg refurb_mfg) )
# = 600 × (0.60 × 365 + 0.40 × 73) # = 600 × (0.60 × 365 + 0.40 × 73)
# = 600 × (219 + 29.2) # = 600 × (219 + 29.2)
# = 600 × 248.2 = 148,920 kg # = 600 × 248.2 = 148,920 kg
# Calculate deltas # Calculate deltas
reduction_pct reduction_pct = = ( (s_co2_kg s_co2_kg -
- base_co2_kg base_co2_kg) ) / / base_co2_kg base_co2_kg * * 100 100 # -32% # -32%
savings savings = = base_cost base_cost -
- s_cost s_cost # €113,040 # €113,040
return return HopeResult HopeResult( (
current_co2_tonnes current_co2_tonnes= =base_co2_kg base_co2_kg / / 1000 1000,, # 219t # 219t
target_co2_tonnes target_co2_tonnes= =s_co2_kg s_co2_kg / / 1000 1000,, # 149t # 149t
co2_reduction_pct co2_reduction_pct= =reduction_pct reduction_pct,, # -32% # -32%
current_cost_eur current_cost_eur= =base_cost base_cost,, # €690,000 # €690,000
target_cost_eur target_cost_eur= =s_cost s_cost,, # €577,000 # €577,000
cost_savings_eur cost_savings_eur= =savings savings,, # €113,000 # €113,000
months_to_target months_to_target= =9 9,,
calculation_details calculation_details= ={ {......} },,
) )
StrategySimulator
Purpose: Compare all strategies side by side (Screen 4)
python
class class StrategySimulator StrategySimulator: :
"""Act 4 - Strategy: compare strategies and optionally pick one.""" """Act 4 - Strategy: compare strategies and optionally pick one."""
@staticmethod @staticmethod
def def compare_all_strategies compare_all_strategies( (
fleet_size fleet_size: : int int, ,
current_refresh current_refresh: : int int = = 4 4,,
avg_age avg_age: : float float = = 3.5 3.5,,
target_pct target_pct: : int int = = -
-20 20,,
time_horizon_months time_horizon_months: : int int = = 36 36,,
geo_code geo_code: : str str = = "FR" "FR",,
current_refurb_pct current_refurb_pct: : float float = = 0.0 0.0,,
data_mode data_mode: : str str = = "estimated" "estimated",,
) ) -
-> > List List[ [StrategyResult StrategyResult] ]: :
results results = = [ [] ]
# Calculate baseline (do nothing) # Calculate baseline (do nothing)
baseline baseline = = HopeCalculator HopeCalculator..calculate calculate( (
fleet_size fleet_size= =fleet_size fleet_size,,
strategy_key strategy_key= ="do_nothing" "do_nothing",,
. .. .. .
) )
baseline_co2 baseline_co2 = = baseline baseline..current_co2_tonnes current_co2_tonnes
baseline_cost baseline_cost = = baseline baseline..current_cost_eur current_cost_eur
# Compare each strategy # Compare each strategy
for for key key, , strategy strategy in in STRATEGIES STRATEGIES..items items( () ): :
h h = = HopeCalculator HopeCalculator..calculate calculate( (
fleet_size fleet_size= =fleet_size fleet_size,,
strategy_key strategy_key= =key key,,
. .. .. .
) )
co2_reduction co2_reduction = = ( (h h..target_co2_tonnes target_co2_tonnes -
- baseline_co2 baseline_co2) ) / / baseline_co2 baseline_co2 * * 100 100
annual_savings annual_savings = = baseline_cost baseline_cost -
- h h..target_cost_eur target_cost_eur
results results. .append append( (StrategyResult StrategyResult( (
strategy_key strategy_key= =key key,,
strategy_name strategy_name= =strategy strategy[ ["name" "name"] ],,
description description= =strategy strategy[ ["description" "description"] ],,
co2_reduction_pct co2_reduction_pct= =co2_reduction co2_reduction,,
annual_savings_eur annual_savings_eur= =annual_savings annual_savings,,
time_to_target_months time_to_target_months= =strategy strategy[ ["implementation_months" "implementation_months"] ], ,
reaches_target reaches_target= =( (co2_reduction co2_reduction <= <= target_pct target_pct) ), ,
calculation_details calculation_details= ={ {......} },,
) )) )
return return results results
Output for 3,000 devices:
Strategy Refurb Rate CO₂ Reduction Annual Savings Reaches -20%?
Do Nothing 0% 0% €0 No
Lifecycle Extension 0% ~0% €0 No
25% Refurbished 25% -16% €56,520 No
40% Refurbished 40% -32% €113,040 Yes
60% Refurbished 60% -48% €169,560 Yes
FleetInsightsGenerator
Purpose: Generate executive insights from uploaded fleet data (Screen 5)
python
class class FleetInsightsGenerator FleetInsightsGenerator: :
"""Generate executive-ready insights with calculation proofs.""" """Generate executive-ready insights with calculation proofs."""
BENCHMARKS BENCHMARKS = = { {
"avg_fleet_age_years" "avg_fleet_age_years": : 3.2 3.2,, # Industry average # Industry average
"age_risk_threshold_years" "age_risk_threshold_years": : 4.0 4.0,, # Devices >4yr = at risk # Devices >4yr = at risk
"productivity_cost_per_old_device_eur" "productivity_cost_per_old_device_eur": : 450 450,, # Gartner 2023 # Gartner 2023
"typical_refurb_eligible_pct" "typical_refurb_eligible_pct": : 0.65 0.65,,
} }
@staticmethod @staticmethod
def def generate_executive_insights generate_executive_insights( (
df df: : pd pd. .DataFrame DataFrame,,
baseline_estimates baseline_estimates: : Dict Dict,,
selected_strategy selected_strategy: : StrategyResult StrategyResult,,
geo_code geo_code: : str str = = "FR" "FR",,
refresh_cycle refresh_cycle: : int int = = 4 4,,
) ) -
-> > FleetInsightsResult FleetInsightsResult: :
# Calculate summary from actual data # Calculate summary from actual data
fleet_size fleet_size = = len len( (df df) )
avg_age avg_age = = df df[ ["Age_Years" "Age_Years"] ]..mean mean( () )
devices_at_risk devices_at_risk = = ( (df df[ ["Age_Years" "Age_Years"] ] >= >= 4.0 4.0) )..sum sum( () )
# Generate insights # Generate insights
insights insights = = [ [] ]
# INSIGHT 1: Fleet age analysis # INSIGHT 1: Fleet age analysis
if if avg_age avg_age > > BENCHMARKS BENCHMARKS[ ["avg_fleet_age_years" "avg_fleet_age_years"] ] * * 1.1 1.1: :
hidden_cost hidden_cost = = devices_at_risk devices_at_risk * * BENCHMARKS BENCHMARKS[ ["productivity_cost_per_old_device_eur" "productivity_cost_per_old_device_eur"] ]
insights insights. .append append( (InsightWithProof InsightWithProof( (
title "Fleet Age Above Benchmark",,
title= ="Fleet Age Above Benchmark"
main_text main_text= =f" f"{ {devices_at_risk devices_at_risk} } high-risk devices creating hidden costs" high-risk devices creating hidden costs", ,
calculation calculation= =CalculationProof CalculationProof( (
formula formula= ="Hidden Cost = Devices at Risk × €450" "Hidden Cost = Devices at Risk × €450", ,
inputs inputs= ={ {"devices_at_risk" "devices_at_risk": : devices_at_risk devices_at_risk} }, ,
result result= =f"€ f"€{ {hidden_cost hidden_cost: :,.0f ,.0f} }/year" /year",,
source source= ="Gartner IT Productivity Study 2023" "Gartner IT Productivity Study 2023", ,
) ), ,
) )) )
# INSIGHT 2: Refurbishment opportunity (CORRECTED) # INSIGHT 2: Refurbishment opportunity (CORRECTED)
# Must use refresh_cycle and strategy refurb_rate, not fleet-wide eligibility
# Must use refresh_cycle and strategy refurb_rate, not fleet-wide eligibility
strategy_refurb_rate strategy_refurb_rate = = selected_strategy selected_strategy..calculation_details calculation_details. .get get( ("strategy" "strategy", , { {} }) ). .get get( ("refurb_rate" "refurb_rate", , 0.4 0.4) )
annual_replacements annual_replacements = = fleet_size fleet_size / / refresh_cycle refresh_cycle
refurb_devices_per_year refurb_devices_per_year = = annual_replacements annual_replacements * * strategy_refurb_rate strategy_refurb_rate
price_delta price_delta = = AVERAGES AVERAGES[ ["device_price_eur" "device_price_eur"] ] * * ( (1 1 -
- REFURB_CONFIG REFURB_CONFIG[ ["price_ratio" "price_ratio"] ]) )
potential_savings potential_savings = = refurb_devices_per_year refurb_devices_per_year * * price_delta price_delta
insights insights. .append append( (InsightWithProof InsightWithProof( (
title title= ="Refurbishment Opportunity" "Refurbishment Opportunity",,
main_text main_text= =f"100% of fleet qualifies for refurbished alternatives" f"100% of fleet qualifies for refurbished alternatives", ,
calculation calculation= =CalculationProof CalculationProof( (
formula formula= ="Savings = (Fleet ÷ Cycle) × Refurb Rate × Price Delta" "Savings = (Fleet ÷ Cycle) × Refurb Rate × Price Delta", ,
inputs inputs= ={ {
"fleet_size" "fleet_size": : fleet_size fleet_size,,
"refresh_cycle" "refresh_cycle": : f" f"{ {refresh_cycle refresh_cycle} } years" years", ,
"refurb_rate" "refurb_rate": : f" f"{ {strategy_refurb_rate strategy_refurb_rate* *100 100: :.0f .0f} }%" %", ,
"price_delta" "price_delta": : f"€ f"€{ {price_delta price_delta: :.0f .0f} }" "
,,
} }, ,
source result result= =f"€ f"€{ {potential_savings potential_savings: :,.0f ,.0f} }/year" /year",,
source= ="Back Market Business Pricing 2024" "Back Market Business Pricing 2024", ,
) ), ,
) )) )
return return FleetInsightsResult FleetInsightsResult( (
summary summary= ={ {
"fleet_size" "fleet_size": : fleet_size fleet_size,,
"avg_age" "avg_age": : avg_age avg_age,,
"devices_at_risk" "devices_at_risk": : devices_at_risk devices_at_risk,,
} }, ,
insights insights= =insights insights,,
confidence_before confidence_before= ="MEDIUM" "MEDIUM",,
confidence_after confidence_after= ="HIGH" "HIGH",,
) )
SimpleROICalculator
Purpose: Calculate return on investment (Screen 7)
python
@dataclass @dataclass
class class SimpleROI SimpleROI: :
return_multiple return_multiple: : float float annual_savings_eur annual_savings_eur: : float float
five_year_savings_eur five_year_savings_eur: : float float
transition_cost_eur transition_cost_eur: : float float
payback_months payback_months: : int int
headline headline: : str str
calculation calculation: : Dict Dict
# "For every €1, you get €X back" # "For every €1, you get €X back"
class class SimpleROICalculator SimpleROICalculator: :
"""Calculate ROI using ONLY real data."""
"""Calculate ROI using ONLY real data."""
@staticmethod @staticmethod
def def calculate calculate( (
fleet_size fleet_size: : int int, ,
refresh_cycle_years refresh_cycle_years: : int int,,
refurb_rate refurb_rate: : float float,,
current_refurb_rate current_refurb_rate: : float float = = 0.0 0.0,,
years years: : int int = = 5 5, ,
) ) -
-> > SimpleROI SimpleROI: :
# Get reference data
# Get reference data
avg_price_new avg_price_new = = AVERAGES AVERAGES[ ["device_price_eur" "device_price_eur"] ] # €1,150 # €1,150
price_ratio price_ratio = = REFURB_CONFIG REFURB_CONFIG[ ["price_ratio" "price_ratio"] ] # 0.59 # 0.59
avg_price_refurb avg_price_refurb = = avg_price_new avg_price_new * * price_ratio price_ratio # €679 # €679
savings_per_device savings_per_device = = avg_price_new avg_price_new -
- avg_price_refurb avg_price_refurb # €471 # €471
# Annual calculations # Annual calculations
annual_replacements annual_replacements = = fleet_size fleet_size / / refresh_cycle_years refresh_cycle_years
incremental_rate incremental_rate = = refurb_rate refurb_rate -
- current_refurb_rate current_refurb_rate
devices_switching devices_switching = = annual_replacements annual_replacements * * incremental_rate incremental_rate
# Savings # Savings
annual_savings annual_savings = = devices_switching devices_switching * * savings_per_device savings_per_device
five_year_savings five_year_savings = = annual_savings annual_savings * * years years
# Transition cost (real cost: disposal at €14/device)
# Transition cost (real cost: disposal at €14/device)
DISPOSAL_COST_WITH_DATA
transition_cost transition_cost = = devices_switching devices_switching * * DISPOSAL_COST_WITH_DATA
# Return multiple # Return multiple
if if transition_cost transition_cost > > 0 0: :
return_multiple return_multiple = = five_year_savings five_year_savings / / transition_cost transition_cost
else else: :
return_multiple return_multiple = = 0 0
# Payback # Payback
if if annual_savings annual_savings > > 0 0 and and transition_cost transition_cost > > 0 0: :
payback_months payback_months = = int int( (( (transition_cost transition_cost / / annual_savings annual_savings) ) * * 12 12) )
else else: :
payback_months payback_months = = 0 0
return return SimpleROI SimpleROI( (
return_multiple return_multiple= =round round( (return_multiple return_multiple,, 1 1) ),,
annual_savings_eur annual_savings_eur= =round round( (annual_savings annual_savings,, 0 0) ), ,
five_year_savings_eur five_year_savings_eur= =round round( (five_year_savings five_year_savings, , 0 0) ), ,
transition_cost_eur transition_cost_eur= =round round( (transition_cost transition_cost,, 0 0) ), ,
payback_months payback_months= =payback_months payback_months,,
headline headline= =f"For every €1 invested, you get € f"For every €1 invested, you get €{ {return_multiple return_multiple: :.0f .0f} } back over back over { {years years} } years" years", ,
calculation calculation= ={ {
"formula" "formula": : f"Return = (€ f"Return = (€{ {annual_savings annual_savings: :,.0f ,.0f} } × × { {years years} }) ÷ € ) ÷ €{ {transition_cost transition_cost: :,.0f ,.0f} }" "
, ,
"sources" "sources": : [ [
"Device prices: Gartner 2023" "Device prices: Gartner 2023",,
"Refurb ratio: Back Market 2024" "Refurb ratio: Back Market 2024",,
"Disposal cost: LVMH Partner Jan 2025" "Disposal cost: LVMH Partner Jan 2025", ,
] ], ,
} }, ,
) )
Example:
python
roi roi = = SimpleROICalculator SimpleROICalculator..calculate calculate( (
fleet_size fleet_size= =3000 3000, ,
refresh_cycle_years refresh_cycle_years= =5 5,,
refurb_rate refurb_rate= =0.40 0.40, ,
current_refurb_rate current_refurb_rate= =0.0 0.0,,
) )
# Results: # Results:
# annual_savings = 240 × €471 = €113,040 # annual_savings = 240 × €471 = €113,040
# transition_cost = 240 × €14 = €3,360 # transition_cost = 240 × €14 = €3,360
# five_year_savings = €113,040 × 5 = €565,200 # five_year_savings = €113,040 × 5 = €565,200
# return_multiple = €565,200 ÷ €3,360 = 168x # return_multiple = €565,200 ÷ €3,360 = 168x
# payback_months = (€3,360 ÷ €113,040) × 12 = 0.35 months # payback_months = (€3,360 ÷ €113,040) × 12 = 0.35 months
6. SCREEN-BY-SCREEN LOGIC
Screen 1: Calibration
Purpose: Collect user inputs
Inputs:
Fleet size (dropdown: Small/Medium/Large/Enterprise)
Refresh rate (slider: 3-6 years)
Current refurbished adoption (slider: 0-50%)
Geography (dropdown: FR/DE/GB/IT/US)
Target reduction (dropdown: -10% to -50%)
Outputs stored in session_state:
python
st st..session_state session_state. .calibration calibration = = { {
"fleet_size" "fleet_size": : 3000 3000, ,
"refresh_rate_years" "refresh_rate_years": : 5 5,,
"current_refurb_pct" "current_refurb_pct": : 0.0 0.0,,
"geography" "geography": : "FR" "FR",,
-20 20, ,
"target_pct" "target_pct": : -
} }
Screen 2: Cost of Inaction
Purpose: Show consequences of doing nothing
Calculations:
python
shock shock = = ShockCalculator ShockCalculator..calculate calculate( (
fleet_size fleet_size= =3000 3000, ,
avg_age avg_age= =3.5 3.5, ,
refresh_cycle refresh_cycle= =5 5, ,
target_pct target_pct= =-
-20 20, ,
geo_code geo_code= ="FR" "FR", ,
) )
# Outputs: # Outputs:
# shock.stranded_value_eur = €990,000 # shock.stranded_value_eur = €990,000
# shock.avoidable_co2_tonnes = 70 # shock.avoidable_co2_tonnes = 70
Display:
Big number: €990K (Stranded Value)
Big number: 70t (Avoidable CO₂)
Warning: "2026 WILL MISS" if target unreachable
Screen 3: What's Possible
Purpose: Compare current vs recommended
Calculations:
python
hope hope = = HopeCalculator HopeCalculator..calculate calculate( (
fleet_size fleet_size= =3000 3000, ,
refresh_cycle refresh_cycle= =5 5, ,
strategy_key strategy_key= ="refurb_40" "refurb_40",,
) )
# Outputs: # Outputs:
# hope.current_cost_eur = €690,000 # hope.current_cost_eur = €690,000
# hope.target_cost_eur = €577,000 # hope.target_cost_eur = €577,000
# hope.cost_savings_eur = €113,000 # hope.cost_savings_eur = €113,000
# hope.co2_reduction_pct = -32% # hope.co2_reduction_pct = -32%
Display:
Bar chart: Red (€690K) vs Green (€577K)
Delta: €113K savings
Metrics: -32% CO₂, 9 months to target
Screen 4: Strategy Selection
Purpose: Let user choose strategy
Calculations:
python
strategies strategies = = StrategySimulator StrategySimulator..compare_all_strategies compare_all_strategies( (
fleet_size fleet_size= =3000 3000, ,
current_refresh current_refresh= =5 5, ,
target_pct target_pct= =-
-20 20, ,
) )
# Returns list of StrategyResult objects # Returns list of StrategyResult objects
Display:
3 cards: Conservative (20%) / Balanced (40%) / Aggressive (60%)
Highlight recommended (40%)
Show savings, CO₂, timeline for each
Screen 5: Fleet Upload
Purpose: Refine with real data
When user uploads CSV:
python
df df = = pd pd. .read_csv read_csv( (uploaded_file uploaded_file) )
df_clean df_clean, , validation validation = = FleetInsightsGenerator FleetInsightsGenerator..validate_fleet_data validate_fleet_data( (df df) )
insights insights = = FleetInsightsGenerator FleetInsightsGenerator..generate_executive_insights generate_executive_insights( (
df df= =df_clean df_clean, ,
baseline_estimates baseline_estimates= =st st..session_state session_state..calibration calibration,,
selected_strategy selected_strategy= =st st..session_state session_state..selected_strategy selected_strategy, ,
) )
Display:
Validation report (rows processed, columns found)
Summary stats (fleet size, avg age, at-risk devices)
3 insight cards with calculation proofs
Confidence upgrade: MEDIUM → HIGH
Screen 6: Device Simulator
Purpose: Test individual device recommendations
Calculations:
python
recommendation recommendation = = RecommendationEngine RecommendationEngine..recommend_device recommend_device( (
device device= ="Laptop (Standard)" "Laptop (Standard)",,
persona persona= ="Admin Normal (HR/Finance)" "Admin Normal (HR/Finance)",,
country country= ="FR" "FR", ,
age_years age_years= =4.5 4.5, ,
objective objective= ="Balanced" "Balanced",,
criticality criticality= ="Medium" "Medium",,
) )
# Outputs: # Outputs:
# recommendation.recommendation = "REFURBISHED"
# recommendation.recommendation = "REFURBISHED"
# recommendation.rationale = "Balanced trade-off between TCO and CO₂"
# recommendation.rationale = "Balanced trade-off between TCO and CO₂"
# recommendation.tco_total_eur = €385/year # recommendation.tco_total_eur = €385/year
# recommendation.co2_total_kg = 95 kg/year # recommendation.co2_total_kg = 95 kg/year
Display:
Device selector
Recommendation badge (KEEP / NEW / REFURBISHED)
TCO breakdown
CO₂ breakdown
Screen 7: Executive Dashboard
Purpose: Final summary for leadership
Display:
3 KPIs: CAPEX Savings, CO₂ Reduction, Return Multiple
3 Strategy cards (Conservative/Recommended/Aggressive)
90-day action plan
Export buttons
7. CO₂ METHODOLOGY
Manufacturing vs Usage
TOTAL LIFETIME CO₂ = Manufacturing + UsageTOTAL LIFETIME CO₂ = Manufacturing + Usage
For a typical laptop (4-year life): For a typical laptop (4-year life):
┌─────────────────────────────────────────┐ ┌─────────────────────────────────────────┐
│ Manufacturing: 365 kg (80%) │
│ Manufacturing: 365 kg (80%) │
│ Usage: ~100 kg (20%) │
│ Usage: ~100 kg (20%) │
│ ───────────────────────── │
│ ───────────────────────── │
│ Total: ~465 kg │
│ Total: ~465 kg │
└─────────────────────────────────────────┘ └─────────────────────────────────────────┘
Why Manufacturing Dominates
Manufacturing includes:
Raw material extraction (rare earth metals, lithium, cobalt)
Component manufacturing (chips, screens, batteries)
Assembly and testing
Packaging and shipping
Usage depends on:
Grid carbon intensity (varies by country)
Device power consumption (~30W for laptop)
Hours of use per year (~1,600)
Example usage calculation:
python
power_kw power_kw = = 0.03 0.03 # 30W laptop # 30W laptop
hours_per_year hours_per_year = = 1600 1600
# kg CO₂ /kWh
grid_factor_france grid_factor_france = = 0.052 0.052 # kg CO₂ /kWh
annual_usage_co2 annual_usage_co2 = = power_kw power_kw * * hours_per_year hours_per_year * * grid_factor_france grid_factor_france
= = 0.03 0.03 × × 1600 1600 × × 0.052 0.052
= = 2.5 2.5 kg kg/ /year year
# Over 4 years: 10 kg (tiny compared to 365 kg manufacturing) # Over 4 years: 10 kg (tiny compared to 365 kg manufacturing)
Refurbished CO₂ Savings
python
new_manufacturing_co2 new_manufacturing_co2 = = 365 365 # kg # kg
refurb_processing_co2 refurb_processing_co2 = = 73 73 # kg (testing, cleaning, minor repairs) # kg (testing, cleaning, minor repairs)
savings_rate savings_rate = = ( (365 365 -
- 73 73) ) / / 365 365 = = 80 80% %
What's included in refurb processing (73 kg):
Inspection and testing
Data wiping
Cleaning and cosmetic refresh
Minor repairs (keyboard, battery)
Repackaging
Quality certification
8. STRATEGY SELECTION ALGORITHM
RiskBasedSelector
python
class class RiskBasedSelector RiskBasedSelector: :
"""Select strategies based on risk appetite.""" """Select strategies based on risk appetite."""
@staticmethod @staticmethod
def def pick_by_risk_appetite pick_by_risk_appetite( (
results results: : List List[ [StrategyResult StrategyResult] ],,
risk_appetite risk_appetite: : str str = = "balanced" "balanced"
) ) -
-> > RiskStrategySet RiskStrategySet: :
# Sort by refurb rate (proxy for risk)
# Sort by refurb rate (proxy for risk)
sorted_by_refurb sorted_by_refurb = = sorted sorted( (results results,, key key= =lambda lambda r r: : get_refurb_rate get_refurb_rate( (r r) )) )
# Pick 3 distinct strategies # Pick 3 distinct strategies
conservative conservative = = sorted_by_refurb sorted_by_refurb[ [0 0] ] # Lowest refurb rate # Lowest refurb rate
ambitious ambitious = = sorted_by_refurb sorted_by_refurb[ [-
-1 1] ] # Highest refurb rate # Highest refurb rate
balanced balanced = = sorted_by_refurb sorted_by_refurb[ [len len( (sorted_by_refurb sorted_by_refurb) )// //2 2] ] # Middle # Middle
# Recommended based on risk appetite # Recommended based on risk appetite
if if risk_appetite risk_appetite == == "conservative" "conservative": :
recommended recommended = = conservative conservative
elif elif risk_appetite risk_appetite == == "aggressive" "aggressive": :
recommended recommended = = ambitious ambitious
else else: :
recommended recommended = = balanced balanced
return return RiskStrategySet RiskStrategySet( (
conservative conservative= =conservative conservative,,
recommended recommended= =recommended recommended,,
ambitious ambitious= =ambitious ambitious,,
) )
Selection Criteria
Risk Appetite Refurb Rate Best For
Conservative 20-25% Pilot programs, risk-averse organizations
Balanced 40% Most organizations (default)
Aggressive 60%+ Sustainability leaders, mature IT orgs
9. FLEET ANALYSIS MODULE
DeviceCategoryExtractor
python
class class DeviceCategoryExtractor DeviceCategoryExtractor: :
"""Extract device categories from fleet data.""" """Extract device categories from fleet data."""
LAPTOP_PATTERNS = = [ [
LAPTOP_PATTERNS
"laptop" "laptop", , "macbook" "macbook",, "thinkpad" "thinkpad",, "latitude" "latitude",, "elitebook" "elitebook", ,
"xps" "xps", , "spectre" "spectre", , "zenbook" "zenbook",, "ideapad" "ideapad",, "yoga" "yoga", , "carbon" "carbon"
] ]
DESKTOP_PATTERNS = = [ [
DESKTOP_PATTERNS
"desktop" "desktop", , "imac" "imac",, "optiplex" "optiplex",, "elitedesk" "elitedesk",, "prodesk" "prodesk", ,
"thinkcentre" "thinkcentre", , "workstation" "workstation",, "mac mini" "mac mini",, "mac pro" "mac pro"
] ]
@staticmethod @staticmethod
def def categorize_device categorize_device( (device_name device_name: : str str) ) -
-> > str str: :
name_lower name_lower = = device_name device_name..lower lower( () )
LAPTOP_PATTERNS: :
for for pattern pattern in in LAPTOP_PATTERNS
if if pattern pattern in in name_lower name_lower: :
return return "Laptop" "Laptop"
DESKTOP_PATTERNS: :
for for pattern pattern in in DESKTOP_PATTERNS
if if pattern pattern in in name_lower name_lower: :
return return "Desktop" "Desktop"
return return "Other" "Other"
@staticmethod @staticmethod
def def extract_categories extract_categories( (df df: : pd pd..DataFrame DataFrame) ) -
-> > Dict Dict[ [str str, , CategoryInfo CategoryInfo] ]: :
categories categories = = { {} }
for for
_ _, , row row in in df df. .iterrows iterrows( () ): :
device device = = row row[ ["Device_Model" "Device_Model"] ]
category category = = categorize_device categorize_device( (device device) )
if if category category not not in in categories categories: :
categories categories[ [category category] ] = = CategoryInfo CategoryInfo( (name name= =category category, , count count= =0 0, , . .. .. .) )
categories categories[ [category category] ]..count count += += 1 1
# ... aggregate other metrics # ... aggregate other metrics
return return categories categories
10. ROI CALCULATION
What We Measure
Investment (Transition Cost):
Disposal/data wipe: €14/device (LVMH Partner)
Change management: Minimal (included in normal operations)
Returns (Savings):
Price delta per device: €471
Annual savings: Devices × €471
The Formula
python
return_multiple return_multiple = = ( (annual_savings × years annual_savings × years) ) / / transition_cost transition_cost
# Example with 3,000 devices, 40% refurb: # Example with 3,000 devices, 40% refurb:
# Devices switching: 600 × 40% = 240 # Devices switching: 600 × 40% = 240
# Annual savings: 240 × €471 = €113,040
# Annual savings: 240 × €471 = €113,040
# Transition cost: 240 × €14 = €3,360 # Transition cost: 240 × €14 = €3,360
# 5-year savings: €113,040 × 5 = €565,200 # 5-year savings: €113,040 × 5 = €565,200
# Return multiple: €565,200 / €3,360 = 168x # Return multiple: €565,200 / €3,360 = 168x
Why "Return Multiple" Not "ROI %"
Traditional ROI % would be misleading:
ROI % = (Gain - Cost) / Cost × 100 ROI % = (Gain - Cost) / Cost × 100
= (€565,200 - €3,360) / €3,360 × 100 = (€565,200 - €3,360) / €3,360 × 100
= 16,721% ← This looks fake!
= 16,721% ← This looks fake!
"Return Multiple" is clearer:
"For every €1 invested, you get €168 back over 5 years"
11. DATA SOURCES & CITATIONS
Pricing Data
Data Point Value Source Year
Average new laptop price €1,150 Gartner IT Asset Management Report 2023
Data Point Value Source Year
Refurbished price ratio 59% Back Market Business Pricing 2024
Disposal cost (with data wipe) €14 LVMH Refurbishment Partner Jan 2025
Environmental Data
Data Point Value Source Year
Laptop manufacturing CO₂ 365 kg Dell Circular Economy Report 2023
Refurbished CO₂ savings 80% GHG Protocol / Back Market LCA 2023
Grid carbon (France) 0.052 kg/kWh European Environment Agency 2023
Grid carbon (Germany) 0.385 kg/kWh European Environment Agency 2023
Productivity Data
Data Point Value Source Year
Productivity loss (device >4yr) 3-5% Gartner IT Productivity Study 2023
Estimated cost per device €450/year Calculated from salary data —
Quality Standards
Standard Description Source
Grade A+ Zero defects at 30cm, 52-point test Back Market Certification
Battery >85% capacity or replaced Industry standard
Data wipe DoD 5220.22-M standard Military specification
Warranty Next Business Day on-site Vendor SLA
12. COMMON ISSUES & FIXES
Issue: €5,658 vs €113,000
Cause: Fleet size changed from 3,000 (calibration) to 150 (demo upload)
Fix: Explain in speech:
"This €5,658 is based on our 150-device demo sample. On the 3,000-device fleet, it's €113,000. Same
formula, different scale."
Issue: Insight showing wrong savings number
Cause: Bug in FleetInsightsGenerator.
_generate
_
insights
with
_
_proofs()
The code was calculating:
python
# WRONG: # WRONG:
annual_replacements annual_replacements = = fleet_size fleet_size / / 4 4 # Hardcoded cycle! # Hardcoded cycle!
potential_savings potential_savings = = annual_replacements annual_replacements * * refurb_share refurb_share * * avg_price avg_price * * savings_rate savings_rate
Fix: Use correct parameters:
python
# CORRECT: # CORRECT:
annual_replacements annual_replacements = = fleet_size fleet_size / / refresh_cycle refresh_cycle # Use actual cycle # Use actual cycle
refurb_devices refurb_devices = = annual_replacements annual_replacements * * strategy_refurb_rate strategy_refurb_rate # Use strategy rate # Use strategy rate
potential_savings potential_savings = = refurb_devices refurb_devices * * price_delta price_delta # Use price delta # Use price delta
Issue: CO₂ calculations don't match
Check these values:
python
# Baseline (100% new): # Baseline (100% new):
baseline_co2 baseline_co2 = = annual_replacements × annual_replacements × 365 365 kg kg
# With refurbished:
# With refurbished:
new_co2 new_co2 = = annual_replacements × annual_replacements × ( (1 1 -
- refurb_rate refurb_rate) ) × × 365 365 kg kg
refurb_co2 refurb_co2 = = annual_replacements × refurb_rate × annual_replacements × refurb_rate × 73 73 kg kg
total_co2 total_co2 = = new_co2 new_co2 + + refurb_co2 refurb_co2
# Reduction: # Reduction:
reduction_pct reduction_pct = = ( (total_co2 total_co2 -
- baseline_co2 baseline_co2) ) / / baseline_co2 × baseline_co2 × 100 100
13. QUICK REFERENCE
The Master Formula
┌─────────────────────────────────────────────────────────────────────┐ ┌─────────────────────────────────────────────────────────────────────┐
│ │
│ │
│ ANNUAL SAVINGS = (Fleet ÷ Cycle) × Refurb Rate × €471 │
│ ANNUAL SAVINGS = (Fleet ÷ Cycle) × Refurb Rate × €471 │
│ │
│ │
│ CO₂ AVOIDED = (Fleet ÷ Cycle) × Refurb Rate × 292 kg │
│ CO₂ AVOIDED = (Fleet ÷ Cycle) × Refurb Rate × 292 kg │
│ │
│ │
└─────────────────────────────────────────────────────────────────────┘ └─────────────────────────────────────────────────────────────────────┘
Key Constants
PRICES: PRICES:
New laptop: €1,150 New laptop: €1,150
Refurb laptop: €679 (59% of new) Refurb laptop: €679 (59% of new)
Price delta: €471 Price delta: €471
CO₂:
CO₂:
New manufacturing: 365 kg New manufacturing: 365 kg
Refurb processing: 73 kg Refurb processing: 73 kg
Savings per unit: 292 kg (80%) Savings per unit: 292 kg (80%)
COSTS: COSTS:
Disposal: €14/device Disposal: €14/device
Strategy Summary
STRATEGY REFURB SAVINGS CO₂ RISK
STRATEGY REFURB SAVINGS CO₂ RISK
───────────────────────────────────────────────────────── ─────────────────────────────────────────────────────────
Lifecycle Ext. 0% €0 -0% None Lifecycle Ext. 0% €0 -0% None
Conservative 20% €57K -16% Low Conservative 20% €57K -16% Low
Balanced (REC) 40% €113K -32% Medium Balanced (REC) 40% €113K -32% Medium
Aggressive 60% €170K -48% Higher Aggressive 60% €170K -48% Higher
Verification Checklist
✅ Fleet size matches between screens
✅ Refresh cycle is consistent (4 or 5 years)
✅ Price delta = €1,150 - €679 = €471
✅ CO₂ savings rate = 80%
✅ Refurb rate matches selected strategy
Wiki prepared for Élysia — LVMH Green IT Project
Last updated: January 2025