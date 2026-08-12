# SEIRS Epidemiological Model & Neural Network Peak Prediction

Stochastic epidemiological simulation using Markov processes and machine learning to predict outbreak peaks and time interventions effectively.

## 📌 Overview
This project models disease transmission using a stochastic **SEIRS** (Susceptible-Exposed-Infected-Recovered-Susceptible) model based on Markov chains. To assist public health decision-making, a deep neural network was trained on simulation data to accurately predict:
1. The **magnitude** (peak proportion) of the next infection wave.
2. The **exact timeframe** (number of days) until the next peak occurs.

## 🛠️ Tools & Technologies
- **Programming Language:** Julia
- **Machine Learning Framework:** Flux.jl
- **Mathematical Modeling:** Markov Processes (Stochastic SEIRS ODEs), Neural Networks (Dense RELU Architecture)

## 📊 Key Findings
- Stochastic modeling captures recurring wave behaviors and endemic equilibrium states.
- The Flux.jl neural network effectively predicts future outbreak peaks using only the infection history of the preceding 40 days.
- Demonstrates that preventative control measures are most effective when applied immediately before and during peak infections rather than prematurely.

## 📄 Documentation
The complete research paper and mathematical formulation can be reviewed in [`Reporte_Final.pdf`](./Reporte_Final.pdf).

## 👥 Authors
- Mauricio Delgado Unger
- Alejandro Ayala Núñez de Arce
- Iván Alexis Chávez Ramírez
- Alfonso Castro Camino
