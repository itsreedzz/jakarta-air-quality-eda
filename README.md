<div align="center">

# Jakarta Air Quality EDA (2010–2024)

**Exploratory Data Analysis of DKI Jakarta's daily Air Pollution Standard Index (ISPU) over 15 years — tracking pollutant dominance shifts and monitoring station hotspots.**

<p>
  <img src="https://img.shields.io/badge/Python-111111?style=for-the-badge&logo=python&logoColor=FF3B3B" alt="Python" />
  <img src="https://img.shields.io/badge/Pandas-111111?style=for-the-badge&logo=pandas&logoColor=FF3B3B" alt="Pandas" />
  <img src="https://img.shields.io/badge/Matplotlib-111111?style=for-the-badge&logo=plotly&logoColor=FF3B3B" alt="Matplotlib" />
  <img src="https://img.shields.io/badge/Jupyter-111111?style=for-the-badge&logo=jupyter&logoColor=FF3B3B" alt="Jupyter Notebook" />
</p>

[Overview](#-overview) · [Key Findings](#-key-findings) · [Project Structure](#-project-structure) · [Getting Started](#-getting-started) · [Methodology Notes](#-methodology-notes)

</div>

---

## Overview

This project cleans and analyzes **15 years of daily ISPU (*Indeks Standar Pencemar Udara*) data in DKI Jakarta (2010–2024)**. The analysis explores how Jakarta's dominant air pollutant changed after **PM₂.₅** began being measured routinely, and which monitoring stations most frequently recorded the city's highest daily pollution scores.

---

## Key Findings

### 1. Shift in Dominant Critical Pollutant (2010–2024)
- **Early Period (2010–2020 — O₃ & PM₁₀ Era):** Ground-level Ozone (O₃) dominated the vast majority of days as the critical pollutant (peaking around **90–91%** in 2018–2019), followed by **PM₁₀** (prominent in 2010 at **60%** and 2015 at **42%**).
- **Modern Period (2021–2024 — PM₂.₅ Era):** Once **PM₂.₅** measurements began being recorded routinely on **1 January 2021**, it immediately became Jakarta's primary pollution driver, accounting for **81–93%** of days each year.

![Dominant Pollutant per Year](visuals/04_polutan_dominan_per_tahun.png)

### 2. Worst Daily Monitoring Station by Period (2010–2024)
- **2010–2014:** More evenly distributed across stations, led by **DKI2 (Kelapa Gading)** at **29.2%**, **DKI4 (Lubang Buaya)** at **25.6%**, and **DKI5 (Kebon Jeruk)** at **20.3%**.
- **2015–2020:** **DKI1 (Bundaran HI)** (**31.8%**) and **DKI3 (Jagakarsa)** (**28.7%**) accounted for over half of the highest-ISPU days.
- **2021–2024 (PM₂.₅ Era):** **DKI4 (Lubang Buaya)** surged to dominate **58.7%** of all days as the station with the highest ISPU score, followed by **DKI1 (Bundaran HI)** (**13.0%**), **DKI2 (Kelapa Gading)** (**12.3%**), and **DKI3 (Jagakarsa)** (**12.1%**).

![Worst Station by Period](visuals/05_stasiun_terburuk_periode.png)

### 3. Annual Trend, Seasonality & Category Distribution
- **Annual ISPU Trend:** ![Annual ISPU Trend](visuals/01_tren_tahunan_ispu.png)
- **Monthly Seasonality:** ![Monthly Seasonality](visuals/02_pola_musiman_bulanan.png)
- **Category Distribution per Year:** ![Category Distribution per Year](visuals/03_distribusi_kategori_per_tahun.png)

---

## Project Structure

```text
jakarta-air-quality-eda/
├── data/
│   ├── raw/
│   │   └── ispu_dki_all.csv          # Original raw dataset (2010–2024)
│   └── cleaned/
│       └── ispu_dki_cleaned.csv      # Cleaned & processed dataset
├── notebooks/
│   └── 01_cleaning_eda.ipynb         # Data cleaning, EDA & visualization notebook
├── visuals/                          # Exported charts (5 figures)
├── .gitignore
├── requirements.txt
└── README.md