# Satellite Trajectory Analysis

A Python-based interactive application for exploring satellite orbital parameters, visualising Keplerian orbits, and analysing satellite altitude using Two-Line Element (TLE) data.

## Features

- **Interactive Orbital Parameters:** Adjust six classical Keplerian orbital elements using GUI sliders:
  - Semi-major axis
  - Eccentricity
  - Inclination
  - Right Ascension of the Ascending Node (RAAN)
  - Argument of Periapsis
  - Mean Anomaly

- **3D Orbit Visualisation:** Generate and visualise a satellite's Keplerian trajectory using the selected orbital parameters.

- **Satellite Altitude Analysis:** Propagate satellite position using TLE data and the SGP4 model to calculate altitude over a 24-hour interval.

- **CSV Export:** Export the selected orbital parameters for further analysis.

## Technologies Used

- Python
- NumPy
- Matplotlib
- Tkinter and sv-ttk
- PyAstronomy
- SGP4

## Installation

Clone the repository:

```bash
git clone https://github.com/YOUR_USERNAME/Satellite-Trajectory-Analysis.git
cd Satellite-Trajectory-Analysis
```

Install dependencies:

```bash
pip install -r requirements.txt
```

## Running the Application

Open the Jupyter Notebook:

```bash
jupyter notebook Untitled.ipynb
```

Execute the notebook cells in sequence. The application opens an interactive desktop GUI.

**Note:** The application requires a local Python environment with Tkinter support. It is not intended to run in a browser-based notebook environment such as Google Colab.

## Project Scope

This project explores introductory applications of orbital mechanics through interactive orbital parameter selection, Keplerian orbit visualisation, and TLE-based satellite propagation. It was developed as an educational project while learning Python-based orbital analysis.

## Acknowledgements

The initial implementation was developed by following an online tutorial and its accompanying GitHub source. The project was subsequently organised and documented in this repository.

## References

- [Original tutorial and source repository](https://github.com/ANG13T/python-for-aerospace/tree/main)
- [PyAstronomy Documentation](https://pyastronomy.readthedocs.io/)
- [SGP4 Python Library](https://pypi.org/project/sgp4/)
- [Matplotlib Documentation](https://matplotlib.org/stable/)
