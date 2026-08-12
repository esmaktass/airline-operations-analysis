# ✈️ Airline Operations Analysis

An exploratory and statistical analysis of U.S. flight operations, focused on identifying patterns associated with departure delays across airlines, airports, departure times, days of the week, and flight distances.

The project analyzes approximately **3 million flight records from 2019–2023** using Python, Pandas, statistical hypothesis testing, and business-focused data visualization.

---

## 🎯 Project Objectives

The analysis addresses five main questions:

1. Which airlines experience the highest departure delay rates?
2. Which major airports show the greatest operational delay problems?
3. How does scheduled departure time relate to delay risk?
4. Is there a meaningful difference between weekday and weekend flights?
5. Is flight distance associated with departure delays?

A flight is classified as **delayed when its departure delay is at least 15 minutes**.

---

## 📊 Dataset

The project uses flight records from the **Flight Delay and Cancellation Dataset (2019–2023)** available on Kaggle.

**Source:**  
https://www.kaggle.com/datasets/patrickzel/flight-delay-and-cancellation-dataset-2019-2023

The working dataset contains approximately:

- **3,000,000 flight records**
- **32 original variables**
- Flights between **January 2019 and August 2023**

The dataset itself is not included in this repository due to its size.

Cancelled flights were excluded from departure-delay performance calculations where a valid departure did not occur.

---

## 🛠️ Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- SciPy
- Statsmodels
- Jupyter Notebook

---

## 🔍 Analytical Approach

The project follows a structured analytics workflow:

### 1. Data Inspection & Cleaning
- Examined data types and missing values
- Converted flight dates into datetime format
- Investigated missing departure-delay values
- Distinguished cancelled flights from operated flights

### 2. Feature Engineering
Created analytical variables including:

- Scheduled departure hour
- Time-of-day category
- Day of week
- Weekend indicator
- Delay indicator (`DEP_DELAY >= 15`)
- Delay severity
- Flight distance groups

### 3. Exploratory Data Analysis
Analyzed delay performance across:

- Airlines
- Origin airports
- Scheduled departure hours
- Time-of-day periods
- Days of the week
- Weekday vs. weekend
- Flight-distance categories

### 4. Statistical Analysis
Applied:

- Pearson correlation
- Two-proportion z-test
- Chi-square tests of independence
- Cohen's h
- Cramér's V

Statistical significance was evaluated together with **effect size and practical significance**, rather than relying on p-values alone.

---

# 📌 Key Findings

## 1. Airline performance varies

**JetBlue Airways recorded the highest departure delay rate among the analyzed airlines at approximately 27%.**

However, the association between airline and departure-delay status was relatively modest:

- χ² = 32,732.37
- p < 0.001
- Cramér's V = **0.106**

This suggests that airline is associated with delay performance, but airline alone does not explain most delay outcomes.

![Airline Delay Rate](images/airline_delay_rate.png)

---

## 2. Delay rate and operational impact tell different stories

Among major airports with at least 10,000 operated flights:

- **Chicago Midway (MDW)** recorded the highest delay rate at approximately **27.37%**.
- **Denver (DEN)** generated the largest absolute number of delayed departures, at approximately **27,800 flights**.

This distinction demonstrates why both **delay rate and operational volume** should be considered when evaluating airport performance.

Airport traffic volume itself showed only a weak positive relationship with delay rate:

**r = 0.20**

Therefore, high traffic volume alone does not explain airport delay performance.

![Airport Delay Rate](images/airport_delay_rate.png)

---

## 3. Scheduled departure time shows the clearest actionable pattern

Departure-delay rates were lowest during the early morning and generally increased throughout the day.

Overall delay rates by time of day were:

| Time of Day | Delay Rate |
|---|---:|
| Night | 9.08% |
| Morning | 11.66% |
| Afternoon | 20.83% |
| Evening | 26.57% |

Time of day was significantly associated with departure-delay status:

- χ² = 72,233.73
- p < 0.001
- Cramér's V = **0.157**

For passengers seeking to reduce departure-delay risk, **early-morning departures — particularly around 05:00–08:00 — appear to be the most favorable option in this dataset**.

![Hourly Delay Rate](images/hourly_delay_rate.png)

---

## 4. Weekday vs. weekend differences are practically small

Weekend flights showed a slightly higher departure-delay rate:

- **Weekday:** 17.97%
- **Weekend:** 18.73%
- **Difference:** 0.76 percentage points

The difference was statistically significant:

**p < 0.001**

However:

**Cohen's h = 0.020**

indicates a negligible effect size.

Therefore, although the difference is statistically detectable due to the very large sample size, **weekday/weekend status has limited practical value for choosing a flight**.

At the individual day level, Friday recorded the highest delay rate while Tuesday recorded the lowest.

![Day of Week Delay Rate](images/day_of_week_delay_rate.png)

---

## 5. Longer flights do not consistently have higher departure-delay risk

Flight distance showed almost no linear correlation with departure-delay duration:

**r = 0.022**

Delay rates by distance category initially increased but declined again among longer flights.

Therefore, the analysis does not support a simple relationship in which:

> Longer flight → Higher departure-delay risk

Flight distance alone appears to have limited explanatory value for departure delays.

![Distance Delay Rate](images/distance_delay_rate.png)

---

# 💡 Business Insights

The analysis highlights several practical conclusions:

- **Scheduled departure time is more informative than a simple weekday/weekend distinction** when evaluating delay risk.
- Early-morning flights show substantially lower departure-delay rates than afternoon and evening flights.
- Airport performance should be evaluated using both **delay rates and absolute delayed-flight volume**.
- High airport traffic volume does not automatically imply poor delay performance.
- Statistically significant differences should not automatically be treated as operationally important.
- Airline and flight distance alone cannot explain the majority of observed departure-delay variation.

---

## ⚠️ Limitations

This analysis should be interpreted within several limitations:

- The dataset represents U.S. flight operations from 2019–2023 and may not fully represent every flight during the period.
- The analysis is observational and identifies **associations rather than causal relationships**.
- Airline and airport comparisons are not adjusted for differences in route networks, weather exposure, departure-time distributions, or other operational factors.
- Airport rankings were restricted to airports with at least **10,000 operated flights** to reduce instability caused by small sample sizes.
- Extreme delays were retained in the analytical dataset but excluded from selected visualizations where necessary for readability.
- The analysis focuses primarily on departure delays and should not be interpreted as a complete measure of airline service quality.

---

## 📁 Repository Structure

```text
airline-operations-analysis/
│
├── images/
│   ├── airline_delay_rate.png
│   ├── airport_delay_rate.png
│   ├── hourly_delay_rate.png
│   ├── day_of_week_delay_rate.png
│   └── distance_delay_rate.png
│
├── notebooks/
│   └── airline_operations_analysis.ipynb
│
├── .gitignore
├── README.md
└── requirements.txt
```

The raw dataset is excluded from version control because of its size.

---

## ▶️ How to Run

Clone the repository:

```bash
git clone https://github.com/esmaktass/airline-operations-analysis.git
cd airline-operations-analysis
```

Create a virtual environment:

```bash
python -m venv .venv
```

Activate the environment and install dependencies:

```bash
python -m pip install -r requirements.txt
```

Download the dataset from the Kaggle source listed above and place the required CSV file inside the local `data/` directory.

Then open:

```text
notebooks/airline_operations_analysis.ipynb
```

and run the notebook from top to bottom.

---

## 📈 Skills Demonstrated

This project demonstrates practical experience with:

`Python` · `Pandas` · `EDA` · `Data Cleaning` · `Feature Engineering` · `Statistical Testing` · `Effect Size Analysis` · `Data Visualization` · `Business Analytics` · `Analytical Communication`