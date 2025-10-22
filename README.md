# ## Personal Health & Fitness Analysis

-   **Project Code:** [**analysis.ipynb**](analysis.ipynb)
-   **Data Source:** [**my_fitness_data.csv**](my_fitness_data.csv)

---

### ## Project Goal

The objective of this project was to analyze my personal health data over 30 days to track progress against a "bulking" goal (gaining ~2 kg). I used Python for data cleaning, analysis, and visualization.

### ## Tools Used

-   **Data Collection:** CSV
-   **Data Analysis & Visualization:** Python (Pandas, Matplotlib, Seaborn)
-   **Code:** Jupyter Notebook

---

### ## The Analysis Process

1.  **Data Collection:** Loaded a 30-day CSV log of my `Weight (kg)`, `Calorie_Intake`, `Protein_g`, and `Workout` type.
2.  **Data Cleaning:** Converted the `Date` column to datetime objects and corrected a typo in the dataset.
3.  **Feature Engineering:** Created a **7-day rolling average** for my weight. This was the most critical step to eliminate daily noise and find the true "signal" in the data.
4.  **Data Visualization:** Used Matplotlib and Seaborn to create charts answering the key project questions.

---

### ## Key Findings & Visualizations

#### 1. The Weight Trend: Signal vs. Noise

My daily weight fluctuated a lot. By creating a 7-day rolling average, I could clearly see the real underlying trend, which confirmed a steady gain from 74.0 kg to 76.1 kg over the 30-day period.

![Weight Trend Chart](1_weight_trend.png)

#### 2. Calorie Intake Consistency

My calorie intake was consistently around my 3,000 kcal goal, but this chart shows the days I fell short.

![Calorie Consistency Chart](2_calorie_consistency.png)

#### 3. Diet vs. Workout Type

This chart reveals my diet was inconsistent. I ate significantly fewer calories on "Rest" and "Cardio" days compared to "Weightlifting" days, which likely slowed my progress.

![Calories by Activity Chart](3_calories_by_activity.png)

#### 4. Protein Intake Distribution

My protein intake was very consistent, almost always landing right around my 160g goal.

![Protein Distribution Chart](4_protein_distribution.png)
