# AI-Based Semiconductor Device Characterization and Analysis

An independent computational physics project exploring semiconductor device modelling, electrical characterization, temperature-dependent behaviour, and machine learning-based anomaly detection.

**Focus areas:** Semiconductor Physics · Python · Computational Modelling · Data Analysis · Machine Learning

## Project Overview

This project investigates the electrical characteristics of semiconductor devices using Python-based mathematical models and computational analysis.

The initial development focuses on PN junction diodes and MOSFETs, with an emphasis on understanding device behaviour, generating synthetic datasets, visualizing electrical characteristics, and exploring AI-assisted anomaly detection.

The project is being developed incrementally, with separate versions to document its progress.

## Project Versions

| Version | Description |
|---|---|
| V1 | Initial semiconductor device modelling and AI-based analysis |
| V2 | Continued development and improvements to the characterization workflow |

### Version 1
[Open V1 Notebook](notebooks/v1/AI_Based_Semiconductor_Device_Characterization_and_Analysis.ipynb)

[View V1 Figures](figures/v1/)

[View V1 Report](reports/v1/Semiconductor_Device_Characterization_Report.pdf)

### Version 2
[Open V2 Notebook](notebooks/v2/Semiconductor_Device_Characterization_v2.ipynb)

## Research Modules

### 1. PN Junction Diode Characterization
- Current-voltage (I-V) characteristics.
- Semiconductor diode modelling using the Shockley equation.
- Electrical behaviour analysis.

### 2. MOSFET Characterization
- MOSFET output characteristics.
- Drain current analysis.
- Simplified square-law modelling.

### 3. Temperature-Dependent Analysis
- Investigation of temperature-related changes in device behaviour.
- Data visualization and comparative analysis.

### 4. Semiconductor Data Analysis
- Synthetic semiconductor dataset generation.
- Data processing and visualization.
- Exploration of electrical characteristics.

### 5. Machine Learning-Based Anomaly Detection
- Exploration of Isolation Forest.
- Identification of unusual patterns in synthetic device data.
- AI-assisted semiconductor data analysis.

## Technologies and Tools

- Python
- NumPy
- Pandas
- Matplotlib
- SciPy
- Scikit-learn
- Jupyter Notebook
- Google Colab
- Git and GitHub

## Repository Structure

```text
AI-Semiconductor-Device-Characterization/
│
├── notebooks/
│   ├── v1/
│   └── v2/
│
├── data/
│   ├── raw/
│   └── processed/
│
├── figures/
│   ├── v1/
│   └── v2/
│
├── reports/
│   ├── v1/
│   └── v2/
│
├── src/
├── docs/
│
├── requirements.txt
├── .gitignore
└── README.md
```

## Installation and Usage

Clone the repository:

```bash
git clone https://github.com/sanukadhm/AI-Semiconductor-Device-Characterization.git
cd AI-Semiconductor-Device-Characterization
```

Install the dependencies:

```bash
pip install -r requirements.txt
```

Launch Jupyter Notebook:

```bash
jupyter notebook
```

Alternatively, the notebooks can be opened and executed using Google Colab.

## Current Limitations

- The current work includes simplified mathematical device models.
- Synthetic data is used in the initial analysis.
- The simulations should not be interpreted as experimental measurements of commercial semiconductor devices.
- Further validation against experimental data is required.

## Future Development Roadmap

- Improve semiconductor device models.
- Incorporate real experimental datasets.
- Investigate semiconductor device parameter extraction.
- Evaluate machine learning models quantitatively.
- Explore semiconductor defect and anomaly classification.
- Investigate TCAD-based simulation workflows.
- Develop more advanced computational characterization methods.

## Academic Context

Independent educational and computational physics project developed alongside the International Physics Studies Program (IPSP) at Leipzig University.

## Author

**Sanuka B.D. Migelhewage**

GitHub: [@sanukadhm](https://github.com/sanukadhm)

LinkedIn: [Profile](https://www.linkedin.com/in/sanukabdmigelhewage/)

## Disclaimer

This is an independent educational project. It is not affiliated with, endorsed by, or developed in collaboration with Samsung Electronics or any other semiconductor manufacturer.
