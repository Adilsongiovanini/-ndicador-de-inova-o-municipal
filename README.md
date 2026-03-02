# Municipal Digital Innovation Index – Brazil (MUNIC 2024)

This repository contains the data and methodological description used to construct municipal digital innovation indicators for Brazilian municipalities based on data from the **Pesquisa de Informações Básicas Municipais (MUNIC/IBGE, 2024)**.

The project builds synthetic indices to measure different dimensions of municipal digital innovation and evaluates their structural coordination using the **Coupling Coordination Degree (CCD)** framework.

---

## Overview

The study analyzes the heterogeneity of digital innovation across Brazilian municipalities, distinguishing between:

- **Scalable digital innovations**  
  Innovations whose replication to additional users does not require proportional expansion of physical inputs or infrastructure investments.

- **Physical-digital innovations**  
  Technologies dependent on physical infrastructure, territorial installation, and continuous maintenance, which limits scalability.

The goal is to evaluate:

1. The level of digital innovation adoption.
2. Structural asymmetries between scalable and physical-digital innovation.
3. The coordination degree between both dimensions.

---

## 📊 Data source

- **Dataset:** Pesquisa de Informações Básicas Municipais (MUNIC)  
- **Institution:** IBGE  
- **Year:** 2024  

---

## Innovation classification

### Scalable digital innovation

Examples include:

- Digital ombudsman systems
- Online document downloads
- Online process consultation
- Digital certificates
- Online permits
- Electronic invoices
- Municipal applications
- Integration with gov.br platform

These services are information-based and characterized by near-zero marginal diffusion cost.

---

### Physical-digital innovation

Examples include:

- Electronic ticketing
- GPS in buses
- Operational control centers
- Smart lighting
- Smart traffic signals
- Environmental sensors

These innovations require physical infrastructure and maintenance.

---

## 📐 Index construction

### 1. Scalable Digital Innovation Index

\[
I_{B,i} = \frac{1}{n_B} \sum_{j=1}^{n_B} x_{ij}
\]

where:

- \(x_{ij}\) = presence of digital service *j* in municipality *i*
- \(n_B\) = total number of scalable innovations

Values range from 0 to 1.

---

### 2. Physical-Digital Innovation Index

\[
I_{E,i} = \frac{1}{n_E} \sum_{k=1}^{n_E} z_{ik}
\]

where:

- \(z_{ik}\) = adoption of physical-digital innovation *k*

---

### 3. Technological Gap

\[
Gap_i = I_{B,i} - I_{E,i}
\]

Interpretation:

- Positive → scalable innovation leads
- Near zero → balanced trajectory
- Negative → physical infrastructure-led innovation

---

## Entropy Weight Method (EWM)

To test the robustness of simple averages, the Entropy Weight Method (EWM) is applied.

### Steps

1. Relative participation:

\[
p_{ij} = \frac{x_{ij}}{\sum_{i=1}^{n} x_{ij}}
\]

2. Entropy:

\[
e_j = -k \sum_{i=1}^{n} p_{ij} \ln(p_{ij}), \quad k = 1/\ln(n)
\]

3. Divergence coefficient:

\[
g_j = 1 - e_j
\]

4. Weights:

\[
w_j = \frac{g_j}{\sum_{j=1}^{m} g_j}
\]

5. Synthetic weighted index:

\[
I_i = \sum_{j=1}^{m} w_j x_{ij}
\]

Indicators with greater dispersion receive higher weights.

---

## Coupling Coordination Degree (CCD)

The CCD model measures structural coordination between scalable and physical-digital innovation systems.

### Coupling degree

\[
C_i = 2 \times \sqrt{\frac{I_{B,i} \cdot I_{E,i}}{(I_{B,i}+I_{E,i})^2}}
\]

### Integrated development index

\[
T_i = \alpha I_{B,i} + \beta I_{E,i}, \quad \alpha = \beta = 0.5
\]

### Coupling coordination degree

\[
D_i = \sqrt{C_i \cdot T_i}
\]

Interpretation:

- High \(D_i\) → high development and structural balance
- Low \(D_i\) → asymmetry or uncoordinated development

---
## 📚 References
- Li et al. (2012). Coupling coordination degree models.
- Jiang et al. (2017). Complex systems and regional development.  
- Zhu et al. (2019). Entropy Weight Method applications.
- IBGE (2024). Pesquisa de Informações Básicas Municipais (MUNIC).
