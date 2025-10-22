# ## Personal Health & Fitness Analysis

-   **Live Dashboard:** [**Link to Your Tableau Public Dashboard Here**](https://your-tableau-public-link.com)
-   **Jupyter Notebook:** [**analysis.ipynb**](analysis.ipynb)

---

### ## Project Goal

The objective of this project was to analyze my personal health data over 30 days to track progress against a "bulking" goal (gaining ~2 kg). I used Python for data cleaning and analysis and Tableau to build a dashboard to visualize the key relationships between diet, training, and weight.

### ## Tools Used

-   **Data Collection:** Google Sheets / CSV
-   **Data Analysis:** Python (Pandas, Matplotlib, Seaborn)
-   **Data Visualization:** Tableau Public
-   **Code:** Jupyter Notebook

---

### ## The Analysis Process

1.  **Data Collection:** I logged my `Weight (kg)`, `Calorie_Intake`, `Protein_g`, and `Workout` type every day for 30 days.
2.  **Data Cleaning:** In Python, I loaded the `.csv` file, converted the `Date` column to datetime objects, and handled a typo in the date.
3.  **Feature Engineering:** I created a **7-day rolling average** for my weight to eliminate daily noise and find the true "signal" in the data. This was the most important step.
4.  **Data Visualization:** I used the clean `.csv` file to build an interactive, one-page dashboard in Tableau.

---

### ## Key Findings

1.  **The Trend is Clear:** My daily weight fluctuated, but the 7-day rolling average showed a clear and steady gain from 74.0 kg to 76.1 kg, successfully meeting the project goal.
2.  **Inconsistent Diet:** My calorie intake was inconsistent. I ate significantly fewer calories on "Rest" and "Cardio" days compared to "Weightlifting" days, which could slow future progress.



