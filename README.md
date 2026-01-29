# Spatiotemporal Analysis of Global Seismicity (1965–2016)

**Author**: Aman Singh ([GitHub](https://github.com/AmanSinghNp))

## 📌 Project Overview
This repository contains a comprehensive analysis of over 23,000 significant earthquakes ($M \ge 5.5$) occurring between 1965 and 2016. The project moves beyond basic exploratory data analysis to investigate the spatiotemporal evolution of seismic energy, aftershock decay patterns, and tectonic regime classification using machine learning.

The key objective is to visualize the "Ring of Fire" dynamics and quantify the statistical properties of global seismicity (Gutenberg-Richter law, Omori's law).

## 🚀 Key Insights
-   **Energy Distribution**: Seismic energy release follows a power-law distribution. The top 20 largest events release more energy than the other ~23,000 combined.
-   **Tectonic Regime Classification**: A Random Forest Classifier can distinguish between **Deep** (Subduction) and **Shallow** (Crustal) earthquakes with high accuracy using only geographic coordinates.
-   **Event Sequences**: Aftershocks following major events (e.g., Sumatra 2004) exhibit clear exponential decay in both time and space.

## 📂 Repository Structure
-   `Global_Seismic_Analysis.ipynb`: The primary analysis notebook.
-   `requirements.txt`: Python dependencies.
-   `database.csv`: (Not included, see Data Source)

## 🛠️ Usage

### Prerequisites
-   Python 3.8+
-   Jupyter Notebook or VS Code

### Installation
1.  Clone the repository:
    ```bash
    git clone https://github.com/AmanSinghNp/global-seismic-analysis.git
    cd global-seismic-analysis
    ```
2.  Install dependencies:
    ```bash
    pip install -r requirements.txt
    ```
3.  Download the data:
    -   Source: [USGS Significant Earthquakes (Kaggle)](https://www.kaggle.com/datasets/usgs/earthquake-database)
    -   Place `database.csv` in the root directory.

4.  Run the notebook:
    ```bash
    jupyter notebook Global_Seismic_Analysis.ipynb
    ```

## 📊 Visuals
The notebook includes:
-   **Hero Animation**: Time-lapse of global seismicity (1965-2016).
-   **Energy Curves**: Cumulative energy release plots annotated with historic megathrust events.
-   **Hotspot Maps**: Density estimations of the most active tectonic zones.

## 🤝 Contributing
Feel free to fork this project and submit pull requests. Suggestions for improving the ML classification of tectonic regimes are welcome.

## 📄 License
This project is open-source and available under the MIT License.
