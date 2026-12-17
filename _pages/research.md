---
layout: page
title: Research
permalink: /projects/
description: Our research in spatio-temporal machine learning, environmental prediction, and natural hazard risk analysis.
nav: true
nav_order: 2
---

Where will a wildfire spread next? How far in advance can we predict that a river will rise above flood stage? Can a forecasting model trained on historical observations remain reliable under increasingly unfamiliar environmental conditions?

These questions share a fundamental scientific challenge. Environmental systems evolve across space and time through complex interactions among physical processes, local conditions, and external influences. Understanding these interactions is essential for developing reliable predictive models.

At **TerraLens**, we develop machine learning methods to understand, model, and predict environmental systems. Our research combines spatio-temporal data mining, scientific knowledge, information theory, and deep learning to investigate what makes environmental systems predictable, how far ahead we can forecast, and how we can evaluate the reliability of those forecasts.

## Research Directions

### Spatio-Temporal Modeling

**How do relationships across space and time shape environmental processes?**

Environmental observations are rarely independent. Rainfall in one region may influence river discharge hundreds of kilometers downstream, while wind and terrain can determine how a wildfire spreads across neighboring areas.

We develop machine learning methods to identify and model spatial and temporal dependencies, including long-range interactions, delayed effects, and relationships across multiple spatial and temporal scales.

### Physics-Guided Machine Learning

**How can scientific knowledge improve data-driven predictions?**

Machine learning models can discover complex patterns in historical observations. However, some of these patterns may be specific to the training data and may fail when environmental conditions change.

We investigate how physical principles, domain knowledge, and scientific models can guide machine learning toward predictions that are more reliable, scientifically consistent, and interpretable.

### Predictability and Long-Term Forecasting

**How far into the future can we reliably predict?**

Small uncertainties in initial conditions can grow over time, making long-term forecasting particularly challenging in complex and chaotic systems. Different environmental processes may also have different limits of predictability.

We study the relationship between system dynamics, forecasting horizons, and prediction errors. Our goal is to understand the limits of predictability and develop learning strategies that improve long-term forecasting.

### Information-Theoretic Evaluation

**What makes a spatio-temporal prediction problem difficult?**

Two forecasting models may achieve similar prediction errors while relying on very different spatial and temporal relationships. Conventional evaluation metrics alone may provide limited insight into why a model performs well on one dataset but poorly on another.

We investigate how information theory can help quantify spatial and temporal predictability, characterize the structure of environmental datasets, and explain differences in model performance.

### Generalization Under Changing Conditions

**Can a model make reliable predictions in environments it has never encountered before?**

Environmental conditions change across geographical regions, seasons, and years. Extreme events may also occur under conditions that are poorly represented in historical observations.

We investigate how machine learning models generalize across locations, time periods, and environmental conditions. We are particularly interested in whether models learn meaningful relationships that remain useful when the underlying data distribution changes.

## Current Projects

### PyroLens: AI-Based Analysis of Wildfire Risk Patterns

Once a wildfire starts, which areas are most likely to burn next?

**PyroLens** investigates how deep learning models can predict the spread of a wildfire from its ignition point over time. Our goal is to help fire management teams identify areas at risk as a fire develops.

One challenge is deciding how to measure forecast quality. A model might predict the total area burned accurately while placing the fire on the wrong side of a ridge. We are interested in how well a forecast captures both **where** the fire spreads and **when** it reaches each area.

Our research explores spatial and temporal dependencies in wildfire progression, the influence of environmental conditions, and the reliability of predictions across different wildfire events.

## Research Foundations

TerraLens builds on our previous research in spatio-temporal prediction, environmental modeling, nonlinear dynamical systems, and machine learning evaluation.

Our earlier work has investigated extreme precipitation prediction (**Galaxy**), physics-guided long-lead streamflow forecasting (**CASTLE**), the predictability of chaotic systems (**Lyapunov Horizon** and **Horizon Forcing**), and information-theoretic evaluation of spatio-temporal prediction (**InfoST**).

These studies provide the methodological foundation for our ongoing research in environmental AI and natural hazard prediction.

[Explore our publications]({{ '/publications/' | relative_url }}).

## Work With Us

We welcome undergraduate and graduate students interested in machine learning, environmental data science, and scientific computing.

We also welcome interdisciplinary collaboration with researchers and practitioners in wildfire science, hydrology, climate science, and environmental management.

[Meet the TerraLens research team]({{ '/people/' | relative_url }}).
