# Control-and-Automation-of-Magnetron-Sputtering-System
# Magnetron Sputtering Control System

A Python simulation demonstrating control software for magnetron sputtering equipment.

## 📁 Files

- `magnetron_sputtering_control.ipynb` - Main Jupyter notebook with all code
- `README.md` - This file
- `requirements.txt` - Python dependencies

## 🚀 Quick Start

```bash
# Install dependencies
pip install -r requirements.txt

# Open Jupyter notebook
jupyter notebook magnetron_sputtering_control.ipynb

# Run all cells (Cell → Run All)
```

## 📊 What It Does

This notebook simulates a magnetron sputtering deposition process with:

- **Physics-based simulation** - Realistic voltage, current, pressure, and deposition rate dynamics
- **Hardware control interfaces** - PyVISA (power supplies) and Modbus (PLC) protocol implementation
- **Real-time data acquisition** - 5 Hz sampling with automated logging
- **Process visualization** - 6-parameter plots showing system behavior
- **Data analysis** - Statistics and deposition results calculation

## 🎯 Technical Highlights

**Simulation Physics:**
- Voltage/current relationships based on plasma resistance
- Pressure-dependent deposition rates  
- Substrate thermal dynamics

**Protocols Demonstrated:**
- PyVISA for instrument control (GPIB communication)
- Modbus for PLC motor control and sensors

**Data Processing:**
- Real-time data logging
- CSV export for external analysis
- Statistical calculations

## 📖 How to Use

1. **Run the notebook** - Execute all cells to see the full simulation
2. **Modify parameters** - Change voltage, pressure, or duration in the recipe
3. **Analyze results** - CSV data is exported for further analysis

##  Extending the Project

Ideas for enhancement:
- Add PID controller for pressure regulation
- Implement multiple material recipes
- Create interactive widgets for parameter control
- Add alarm system for out-of-range values

##  About

Created to demonstrate software development skills for scientific instrumentation, 
specifically for DESY's magnetron sputtering control software position.

The simulation uses realistic physics but is designed as a framework that can 
be adapted to real hardware by replacing mock classes with actual instrument 
drivers.

##  Requirements

- Python 3.7+
- NumPy
- Matplotlib
- Jupyter

##  License

MIT License - Free to use and modify
