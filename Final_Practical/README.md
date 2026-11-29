# Weather Forecasting Using Markov Chain

## Overview
This project uses a simple Markov Chain model to predict weather probabilities (Sunny, Cloudy, and Rainy) based on transition probabilities.

## Objectives
- Verify the transition matrix.
- Predict weather probabilities for future days.
- Calculate the stationary distribution using two methods.
- Simulate 3650 days and compare observed frequencies.
- Visualize the convergence of Rainy weather probability.

## Technologies Used
- Python
- NumPy
- Matplotlib
- Jupyter Notebook

## Results
The weather probabilities converge to a stationary distribution:
- Sunny: 46.15%
- Cloudy: 30.77%
- Rainy: 23.08%

The simulation results approximately match the theoretical stationary distribution.

## Files
- `Final_Practical.ipynb` – Contains the code, outputs, visualizations, and interpretations for all five questions.

## Conclusion
The Markov Chain model demonstrates how weather probabilities evolve over time and converge towards a stable long-term distribution, regardless of the initial weather state.
