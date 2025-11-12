# Greenhouse Production Optimization

Linear programming model to optimize berry fruit production in greenhouses, maximizing revenue while minimizing costs and environmental impact.

## Overview

This project uses PuLP to solve a production planning problem for raspberry and blackberry cultivation across multiple greenhouses with different scenarios and planting weeks.

## Features

- Multi-scenario production planning (18 scenarios)
- Greenhouse-specific constraints by sector
- Weekly production forecasting (52 weeks)
- Revenue and variable cost optimization
- Sector-level scenario assignment

## Technologies

- Python 3.x
- PuLP (linear programming)
- Pandas (data manipulation)
- NumPy (numerical computing)
- Matplotlib (visualization)

## File Structure

```
.
├── projet de l optimisation.ipynb   # Main optimization script
├── Charges_var.csv          # Variable costs per scenario
├── Prices.csv               # Weekly market prices (90 weeks)
├── Production.csv           # Production scenarios and yields
├── Simulation.csv           # Greenhouse characteristics
└── README.md
```

## Usage

```python
# Run the optimization
python optimization.py
```

The model will output:
- Optimal scenario assignment per greenhouse
- Planting week recommendations
- Maximum achievable revenue
- Production schedule visualization

## Constraints

- One scenario per greenhouse
- Scenarios 4-5: Sector 6 only
- Scenarios 12-14, 18: Sector 5 only, max 2.87 ha
- Same scenario across all greenhouses in a sector

## Results

Optimal solution value: **€9,577,487.50**

## Acknowledgments

Special thanks to Anasse ESSALIH for this project.

## License

MIT
