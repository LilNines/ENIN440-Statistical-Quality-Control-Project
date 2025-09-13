# ENIN 440: Statistical Quality Control Project
## 📌 Project Overview
This project focuses on improving the silver powder production process used in conductive paste manufacturing. The quality of the silver powder is evaluated based on two key characteristics:

- **Density** (g/cm³) – must be less than 14 g/cm³

- **Surface Area** (cm²/g) – must be between 0.3 and 0.6 cm²/g

A full factorial design of experiments (DOE) was conducted to analyze the effects of three process factors:

- **Ammonium Concentration** (2% and 30%)

- **Stir Rate** (100 RPM and 150 RPM)

- **Temperature** (8°C and 40°C)

The goal was to identify optimal process settings that meet the quality specifications for both responses.

## 📊 Data
The dataset consists of 16 experimental runs (8 treatments × 2 replicates). Each run includes values for:

- **Ammonium** (%)

- **Stir Rate** (RPM)

- **Temperature** (°C)

- **Density** (g/cm³)

- **Surface Area** (cm²/g)

See the full dataset in the project report.

## 🔍 Analysis Methods
The following statistical methods were used:

- **Factorial Regression**

- **Analysis of Variance (ANOVA)**

- **Main Effects and Interaction Plots**

- **Residual Analysis**

- **Overlaid Contour Plots**

- **Response Optimization**

All analyses were performed using **Minitab**.

## 📈 Key Findings
### Significant Factors:
- **Ammonium** and **Stir Rate** significantly affect both density and surface area.

- The interaction **Ammonium*Stir Rate** is also significant for both responses.

- **Temperature** was not found to be statistically significant.

### Regression Equations (Coded Units):
**Density:**

            Density = 12.86 + 1.67A − 2.10B + 1.33AB

**Surface Area:**

            Surface Area = 0.5169 − 0.0619A + 0.0444B − 0.0744AB

Where:

- A: Ammonium

- B: Stir Rate

- AB: Interaction term

**Model Fit:**
- R² (Density): 83.01%

- R² (Surface Area): 88.42%

## ✅ Optimal Process Settings
Using response optimization, the following settings were identified to meet both quality targets:

| Factor       | Value        |
|--------------|--------------|
| Ammonium     | ~27.66%      |
| Stir Rate    | ~138.85 RPM  |
| Temperature  | 8°C          |

**Predicted Responses:**

- **Surface Area**: 0.45 cm²/g

- **Density**: 13.00 g/cm³

**Composite Desirability:** 1.000 (perfect fit)
