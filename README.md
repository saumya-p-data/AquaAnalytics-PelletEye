# AquaAnalytics: PelletEye Prototype
### An Independent Precision Aquaculture Case Study

## 📌 Project Overview
I developed this research prototype to explore how data science and AI can mitigate feed waste in the aquaculture industry. By integrating environmental sensor telemetry with simulated computer vision outputs, I created a logic-driven system that identifies "Optimal Feeding Windows."

The goal of **PelletEye** is to bridge the gap between raw maritime data and actionable, natural language insights for site managers.

## 🛠️ Technical Stack
- **Languages:** Python (Pandas, Numpy, Matplotlib)
- **Database:** SQL (SQLite3)
- **Environment:** VS Code / Jupyter Notebooks
- **Core Concepts:** Multi-modal data joining, relational database architecture, and AI-agent simulation.

## 🧬 The Challenge: "The Drift Factor"
Feed accounts for a significant portion of operational costs in salmon farming. I focused on the "Drift Challenge": when currents are too high, pellets sink past the "active zone" faster than fish can consume them. This project simulates a solution that monitors these variables in real-time to maximize efficiency.

## 🚀 Key Achievements
- **Engineered a Relational Database:** I designed three distinct data silos (Telemetry, Feed Formulation, and Vision Logs) to simulate a high-frequency maritime data environment.
- **Multi-Modal Data Integration:** I wrote SQL queries to join physical pellet properties with biological hunger scores and environmental drift factors.
- **AI Decision Engine:** I implemented a "Digital Pilot"—a logic-based AI agent that translates raw numbers into natural language recommendations for immediate on-site decision support.

## 📊 Key Research Findings
From this prototype, I derived several actionable insights:
- **Identified a 'Drift Threshold':** My analysis identified 2.3 knots as a critical current speed where feed waste significantly increases in this simulation.
- **Optimal Feeding Window:** I mapped a "Goldilocks Zone" for feeding efficiency based on current velocity and fish activity levels.
- **Behavioral Correlation:** The model suggests that fish activity drops during high-current events, validating the potential need for autonomous feeding pauses.

![PelletEye Analysis Plot](pelleteye_analysis_plot.png)

## 📂 View the Analysis
You can view the full step-by-step SQL integration, data visualization, and AI logic in the primary notebook:
[Project Notebook: pelleteye.ipynb](./pelleteye.ipynb)

---
*Disclaimer: This is an independent case study created to apply my data science training to real-world aquaculture challenges. It represents my ongoing exploration of maritime telemetry and precision feeding logic using synthetic datasets.*
