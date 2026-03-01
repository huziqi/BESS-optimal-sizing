# Battery Energy Storage System Capacity Optimization Software

## Project Introduction

**PV-Battery Optimizer** is a capacity decision-making tool for battery energy storage systems (BESS) based on the Gurobi optimizer. The software calculates the optimal BESS capacity configuration based on building net load profiles, battery parameters, economic indicators and time-of-use (ToU) electricity prices to minimize the total system cost.

The software supports two modes of operation:
- **Script Mode**: For batch optimization and customized analysis via Python scripts.
- **Web App Mode**: For interactive optimization and visualization through a browser interface.

## Key Features

- ✅ Optimal capacity decision-making for BESS.
- ✅ Operational strategy optimization considering ToU electricity prices.
- ✅ Support for seasonal electricity pricing and demand charge calculations.
- ✅ Multi-plot joint optimization (Multi-Plot Optimization).
- ✅ Economic indicator calculation (Payback Period, NPV, IRR).
- ✅ Visual results display (Load profiles, battery state of charge, etc.).
- ✅ Interactive Web interface.

## System Requirements

### Core Dependencies
- Python >= 3.8
- pandas >= 1.0.0
- numpy >= 1.18.0
- matplotlib >= 3.0.0
- gurobipy >= 9.0.0 (Valid Gurobi license required)

### Web App Additional Dependencies
- Flask >= 2.0.0
- flask-cors >= 3.0.0

## Installation

### 1. Clone the Repository
```bash
git clone https://github.com/huziqi/BESS-optimal-sizing.git
cd pvbat-optimizer
```

### 2. Install Dependencies
```bash
# Install core dependencies
pip install -e .

# Install additional dependencies for the Web App
pip install flask flask-cors
```

### 3. Configure Gurobi License
This software uses Gurobi as the optimization solver and requires a valid license. Please visit the [Gurobi Official Website](https://www.gurobi.com/) to obtain an academic or commercial license.

## Usage

### Option 1: Run via Script

#### 1. Basic Single-Plot Optimization Example

```python
from pvbat_optimizer import PVBatOptimizer_linearProg, OptimizerConfig, OptimizerUtils

# Load net load data (Building Load - PV Generation)
net_load = OptimizerUtils.net_profiles("examples/data/net_load_data1.csv", None)

# Configure optimization parameters
config = OptimizerConfig(
    battery_cost_per_kwh=1000,              # Battery unit cost (CNY/kWh)
    electricity_sell_price_ratio=0.6,       # Sell-back price ratio
    battery_charge_efficiency=0.913,        # Charging efficiency
    battery_discharge_efficiency=0.913,     # Discharging efficiency
    charge_power_capacity=0.45,             # Charge power-to-capacity ratio
    discharge_power_capacity=0.45,          # Discharge power-to-capacity ratio
    use_seasonal_prices=True,               # Use seasonal electricity prices
    years=15,                               # Project lifespan (years)
    discount_rate=0.13,                     # Discount rate
    decision_step=0.25,                     # Decision step (kWh)
    demand_charge_rate=33.8,                # Demand charge rate (CNY/kW)
    max_battery_capacity=2743               # Maximum battery capacity (kWh)
)

# Create optimizer and run
optimizer = PVBatOptimizer_linearProg(config)
result = optimizer.optimize(net_load)

# Output results
print(f"Optimal Battery Capacity: {result['battery_capacity']:.2f} kWh")
print(f"Total Cost: {result['total_cost']:.2f} CNY")
print(f"Annual Savings: {result['annual_savings']:.2f} CNY")
```

#### 2. Multi-Plot Joint Optimization Example

```python
from pvbat_optimizer import MultiPlotOptimizer, OptimizerConfig, OptimizerUtils

# Load net load data for multiple plots
net_loads = {
    "E13": OptimizerUtils.net_profiles("examples/data/net_load_data1.csv", None),
    "E25": OptimizerUtils.net_profiles("examples/data/net_load_data2.csv", None)
}

# Configure parameters
config = OptimizerConfig(
    battery_cost_per_kwh=1000,
    electricity_sell_price_ratio=0.0,
    use_seasonal_prices=True,
    years=15,
    discount_rate=0.13,
    demand_charge_rate=33.8
)

# Set total battery capacity constraint (e.g., 10MW = 10000kWh)
total_battery_capacity = 10000

# Create multi-plot optimizer
multi_optimizer = MultiPlotOptimizer(config, total_battery_capacity)

# Run optimization
multi_result = multi_optimizer.optimize_multi_plots(net_loads)

# Check capacity allocation for each plot
for plot_name, capacity in multi_result["capacity_allocation"].items():
    print(f"Plot {plot_name}: {capacity:.2f} kWh")
```

#### 3. Run Example Scripts

```bash
# Run single-plot optimization demo
python examples/demo.py

# Run multi-plot optimization demo
python examples/demo.py multi
```

### Option 2: Run via Web App

#### 1. Start the Web App

```bash
# Option 1: Using the startup script (Recommended)
python run_web_app.py

# Option 2: Run the Flask app directly
python app.py
```

Once started, access the interface in your browser at: `http://localhost:5000`

#### 2. Using the Web Interface

**Step 1: Upload Data File**
- Click "Select File" to upload load data in CSV format.
- CSV requirements:
  - First column: Time index (datetime format).
  - Other columns: Load data (kW).

Example CSV format:
```csv
datetime,net_load
2022-01-01 00:00:00,1000.5
2022-01-01 01:00:00,1050.2
2022-01-01 02:00:00,980.7
```

**Step 2: Configure Parameters**
- Select the data column to optimize.
- Set battery parameters (cost, efficiency, power ratio, etc.).
- Set electricity prices (Peak, High, Flat, Valley).
- Set project parameters (Lifespan, discount rate, etc.).

**Step 3: Run Optimization**
- Click "Start Optimization."
- Wait for completion (usually seconds to minutes).

**Step 4: View Results**
- Summary (Optimal capacity, total cost, annual savings, etc.).
- Economic indicators (Payback period, NPV, IRR).
- Visual Charts: Daily load analysis, grid import power, battery SOC, and charge/discharge curves.
- Supports detailed monthly analysis.

## Data Format Description

### Input Data Format

All input data should be in CSV format containing the following:

1.  **Datetime Index Column** (Required)
    - Name: `datetime` or set as the index.
    - Format: `YYYY-MM-DD HH:MM:SS`.
    - Resolution: 1 hour.
2.  **Load Data Column**
    - Name: Custom (e.g., `building_load`, `net_load`).
    - Unit: kW.
    - Type: Float.

Refer to the `examples/data/` directory for sample files.

### Output Result Format

Optimization results are returned as a dictionary:

```python
{
    'battery_capacity': float,              # Optimal capacity (kWh)
    'total_cost': float,                    # Total cost (CNY)
    'battery_construction_cost': float,     # CAPEX (CNY)
    'annual_savings': float,                # Annual savings (CNY)
    'operational_cost_saving_ratio': float, # Cost saving ratio
    'battery_energy': pd.Series,            # Battery energy time series (SOC)
    'battery_charge': pd.Series,            # Charge power series
    'battery_discharge': pd.Series,         # Discharge power series
    'grid_import': pd.Series,               # Grid import power series
    'demand_charges': dict,                 # Demand charge details
    'new_energy_cost_without_demand_charge': float  # Energy cost (excluding demand)
}
```

## Configuration Parameters

### Required Parameters

| Parameter | Type | Description |
| :--- | :--- | :--- |
| `battery_cost_per_kwh` | float | Battery unit cost (CNY/kWh) |
| `peak_price` | float | Peak hour electricity price (CNY/kWh) |
| `high_price` | float | High hour electricity price (CNY/kWh) |
| `flat_price` | float | Flat hour electricity price (CNY/kWh) |
| `valley_price` | float | Valley hour electricity price (CNY/kWh) |

### Optional Parameters

| Parameter | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `years` | int | 25 | Project lifespan |
| `discount_rate` | float | 0.07 | Discount rate |
| `electricity_sell_price_ratio` | float | 0.7 | Sell-back price ratio |
| `soc_max` | float | 0.8 | Max State of Charge |
| `soc_min` | float | 0.2 | Min State of Charge |
| `charge_power_capacity` | float | 0.25 | Charge power-to-capacity ratio |
| `discharge_power_capacity` | float | 0.25 | Discharge power-to-capacity ratio |
| `battery_charge_efficiency` | float | 0.9 | Charging efficiency |
| `battery_discharge_efficiency` | float | 0.9 | Discharging efficiency |
| `demand_charge_rate` | float | 0.0 | Demand charge rate (CNY/kW) |
| `decision_step` | float | 0.25 | Capacity decision step (kWh) |
| `max_battery_capacity` | float | 100000 | Max allowed battery capacity (kWh) |
| `use_seasonal_prices` | bool | False | Whether to use seasonal pricing |

## Project Structure

```text
pvbat-optimizer/
├── pvbat_optimizer/               # Core optimization module
│   ├── __init__.py
│   ├── PVBatOptimizer.py         # Base optimizer class
│   ├── PVBatOptimizer_linearProg.py  # LP optimizer implementation
│   ├── MultiPlotOptimizer.py     # Multi-plot optimizer
│   ├── config.py                 # Configuration class
│   └── utils.py                  # Utility functions
├── examples/                      # Example scripts and data
│   ├── data/                     # Sample data files
│   ├── demo.py                   # Basic demo
│   └── pv_sensitivity.py         # Sensitivity analysis demo
├── tests/                         # Unit tests
│   ├── __init__.py
│   └── test_optimizer.py
├── static/                        # Web App static assets
│   ├── css/
│   └── js/
├── templates/                     # Web App templates
│   └── index.html
├── utils/                         # Helper scripts
├── app.py                         # Flask Web App
├── run_web_app.py                # Web App startup script
├── setup.py                       # Setup/Installation config
├── requirements.txt               # Dependency list
└── README.md                      # This document
```

## Scalability

The software uses object-oriented design, allowing for easy expansion of optimization algorithms. While the current implementation uses Gurobi, it can be adapted to other solvers.

### Implementing a Custom Optimizer

The base class `PVBatOptimizer` is abstract. Users can implement the `optimize` method:

```python
from pvbat_optimizer import PVBatOptimizer
import pandas as pd
from typing import Dict

class MyCustomOptimizer(PVBatOptimizer):
    def optimize(self, net_load: pd.Series) -> Dict:
        """
        Implement custom optimization logic
        
        Parameters
        ----------
        net_load : pd.Series
            Net load time series (Load - PV)
            
        Returns
        -------
        results : Dict
            Result dictionary containing:
            - battery_capacity: Optimal capacity (kWh)
            - operation_strategy: Battery operational strategy series
        """
        # Implement your algorithm here
        pass
```

## Development & Testing

### Run Unit Tests
```bash
python -m unittest tests/test_optimizer.py
```

### Run Examples
```bash
# Single-plot optimization
python examples/demo.py

# Multi-plot optimization
python examples/demo.py multi

# PV capacity sensitivity analysis
python examples/pv_sensitivity.py
```

## License

This project is licensed under the GPLv3 License. See the [LICENSE](LICENSE) file for details.

## Contact

- Author: huziqi
- Email: zhubg@connect.ust.hk