# CartPole Dynamics Prediction System
## Machine Learning from Physics Simulation

---

## Overview

This project implements an end-to-end pipeline that leverages **physics-based simulation** to create synthetic training datasets for **machine learning predictive tasks**. The approach uses automated simulation execution to generate large volumes of labeled data, which are then employed to develop and benchmark multiple supervised regression algorithms.

## Core Objective

**Estimate the operational longevity of a CartPole system given its initial configuration.**

Key aspects:

- Utilize the **initial parameter values** of the CartPole system to forecast its balance persistence before destabilization occurs.
- Define operational longevity through the **accumulated reward metric**, representing the cumulative timesteps during which system stability is maintained.

---

## Simulation Framework

### Environment Platform
**OpenAI Gymnasium – CartPole-v1**

A classical control simulation environment that models a pole balanced on a moving cart.

---

## Input and Output Specification

### Predictor Variables
Initial system state parameters captured from the environment:
- Horizontal cart displacement
- Cart velocity magnitude
- Pole inclination angle
- Pole rotational speed

### Prediction Target
- Accumulated reward (numerical indicator of system stability duration)

### Training Data Volume
- 1000 complete simulation episodes

---

## Supervised Learning Framework

The dataset generated through simulation is utilized to develop and validate multiple **regression-based prediction models**.

### Algorithms Under Investigation
- Basic Linear Regression
- L2-Regularized Ridge Regression
- Instance-Based KNN Regression
- Hierarchical Decision Tree Regressor
- Ensemble Random Forest Method
- Gradient-Boosted Tree Ensemble

All approaches are evaluated using consistent data partitioning and assessment criteria.

---

## Model Assessment Criteria

Prediction performance is quantified through three complementary metrics:
- **MAE (Mean Absolute Error)** – Average magnitude of prediction deviations
- **RMSE (Root Mean Squared Error)** – Standard deviation-weighted error measurement
- **R² Coefficient of Determination** – Proportion of variance explained by predictions

---

## Experimental Findings

- Tree-based ensemble and distance-based methods (KNN and ensembles) demonstrate superior predictive capability compared to linear approaches.
- Linear Regression exhibits poor generalization due to the system's highly nonlinear dynamics and sensitivity to initial conditions.
- KNN emerged as the top-performing method, suggesting strong localized nonlinear patterns within the simulation-generated dataset.

These observations underscore the critical importance of **algorithm selection** when working with simulation-derived training data.

---
