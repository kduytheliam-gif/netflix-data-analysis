# 🎬 Netflix Movies & TV Shows Data Analysis

## 📌 Project Overview
This project performs an **Exploratory Data Analysis (EDA)** on the Netflix Movies and TV Shows dataset to uncover content growth trends, duration distributions, and geographical content contributions across the platform.

---

## 🛠 Tech Stack
- **Language:** Python
- **Libraries:** Pandas, NumPy, Matplotlib, Seaborn
- **Environment:** Jupyter Notebook / VS Code

---

## 📂 Project Structure

```text
netflix-data-analysis/
│
├── data/
│   └── netflix_titles.csv       # Raw dataset
├── notebooks/
│   └── netflix_eda.ipynb        # Data cleaning, analysis & visualizations
├── .gitignore                   # Ignored files and directories
├── requirements.txt             # Project dependencies
└── README.md                    # Project documentation
```

## 🔍 Key Insights 

1.Content Distribution: Movies constitute the majority of the catalog (~70%) compared to TV Shows (~30%).

2.Growth Trajectory: The volume of content added to the platform experienced rapid exponential growth between 2018 and 2020.

3.Top Contributing Countries: The United States, India, and the United Kingdom are the leading content producers on Netflix.

4.Runtime Distribution: The duration for feature films typically concentrates in the 90–110 minute range.

## 🚀 How to Run Locally
1. Clone the repository:
git clone [https://github.com/](https://github.com/)kduytheliam-gif/netflix-data-analysis.git
cd netflix-data-analysis

2. Set up a virtual environment (optional but recommended):
python -m venv venv
# On Windows:
venv\Scripts\activate
# On macOS/Linux:
source venv/bin/activate

3. install independencies:
pip install -r requirements.txt

4.Launch the notebook:
jupyter notebook notebooks/netflix_eda.ipynb

## 📄 License
This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.
