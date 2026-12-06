<div align="center">

# 🏏 IPL Data Analysis – Exploratory Data Analysis (EDA)

### Turning cricket deliveries into data-driven discoveries! 📊

**A Python-based exploration of IPL match records, team performance, player statistics, toss decisions and scoring trends.**

![Python](https://img.shields.io/badge/Python-3.x-blue?logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-Data_Analysis-150458?logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-Numerical_Computing-013243?logo=numpy&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-Visualization-11557c)
![Seaborn](https://img.shields.io/badge/Seaborn-Statistical_Charts-4c72b0)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?logo=jupyter&logoColor=white)
![Google Colab](https://img.shields.io/badge/Google_Colab-Ready-F9AB00?logo=googlecolab&logoColor=white)

*The players bring the action. The data brings the insights. And Pandas keeps score!* 🐼

</div>

---

## 📌 Table of Contents

- [Project Overview](#-project-overview)
- [Project Objectives](#-project-objectives)
- [Dataset Description](#-dataset-description)
- [Technologies and Libraries](#-technologies-and-libraries)
- [Data Cleaning and Preprocessing](#-data-cleaning-and-preprocessing)
- [Exploratory Data Analysis](#-exploratory-data-analysis-eda)
- [Key Questions and Analysis](#-key-questions-and-analysis-performed)
- [Important Insights and Findings](#-important-insights-and-findings)
- [Visualizations and Charts](#-visualizations-and-charts)
- [How to Run the Project](#-how-to-run-the-project)
- [Project Folder Structure](#-project-folder-structure)
- [Skills Learned](#-skills-learned)
- [Author](#-author)
- [Acknowledgement](#-acknowledgement)

---

## 📖 Project Overview

The **Indian Premier League (IPL)** is one of the most exciting T20 cricket leagues. Every match creates a huge amount of data — runs, wickets, boundaries, player performances, toss decisions and much more.

This project uses Python to explore IPL match data and ball-by-ball delivery data. The analysis focuses on understanding patterns across seasons, comparing team and player performances, studying toss outcomes, and examining scoring trends.

The notebook works with two datasets:

- **Matches dataset:** match-level details such as teams, venue, toss winner, match winner, umpires and Player of the Match.
- **Deliveries dataset:** ball-by-ball details such as batsman, bowler, runs, extras, wickets, innings and overs.

The analysis is implemented in a Jupyter Notebook and is compatible with Google Colab.

## 🎯 Project Objectives

- Explore and understand the IPL datasets.
- Analyse the number of matches and runs across seasons.
- Study toss decisions and their relationship with match results.
- Compare team participation, wins and winning percentages.
- Identify notable batting and bowling performances.
- Examine venues, boundaries and scoring patterns.
- Compare team scoring during the powerplay and final overs.
- Present data patterns through charts and visualizations.

## 📂 Dataset Description

The project uses the IPL datasets covering **2008–2020**, as indicated by the dataset filenames.

| Dataset | Description | Important columns |
|---|---|---|
| IPL Matches | One record per match, with match details and results. | `id`, `date`, `city`, `venue`, `team1`, `team2`, `toss_winner`, `toss_decision`, `winner`, `result`, `player_of_match`, `umpire1`, `umpire2` |
| IPL Ball-by-Ball | Delivery-level information for matches. | `id`, `inning`, `over`, `ball`, `batsman`, `bowler`, `batsman_runs`, `extra_runs`, `total_runs`, `is_wicket`, `batting_team`, `bowling_team` |

### Dataset download links

- [🏏 Download Deliveries Dataset](https://drive.google.com/file/d/1O6E5DBDSFYSK4D9kandO-ELgFV23GVyi/view?usp=sharing)
- [📋 Download Matches Dataset](https://drive.google.com/file/d/1tfdKTH39s8bhpRbY_Sz5FYO6IRPoFoeG/view?usp=sharing)

> **Note:** Download both CSV files before running the notebook. The notebook currently reads the files using the names `IPL Matches 2008-2020.csv` and `IPL Ball-by-Ball 2008-2020.csv`.

## 🛠️ Technologies and Libraries Used

| Technology / Library | Purpose |
|---|---|
| **Python** | Main programming language |
| **Pandas** | Loading, handling, grouping, merging and analysing tabular data |
| **NumPy** | Numerical computing library in the Python data-analysis toolkit |
| **Matplotlib** | Creating plots and charts |
| **Seaborn** | Statistical data visualization |
| **Jupyter Notebook** | Writing and executing analysis code |
| **Google Colab** | Running the notebook in the cloud |

**Notebook implementation note:** The uploaded notebook explicitly imports Pandas, Matplotlib and Seaborn. NumPy is included in the project technology list, but it is not explicitly imported in the notebook code inspected for this README.

## 🧹 Data Cleaning and Preprocessing

The notebook performs the following data preparation steps before and during the analysis:

1. **Importing libraries:** imports Pandas, Matplotlib and Seaborn, and suppresses warning messages.
2. **Loading datasets:** reads the matches and ball-by-ball CSV files into separate DataFrames.
3. **Date conversion:** converts the `date` column in the matches DataFrame to datetime format.
4. **Season extraction:** creates a `season` column using the year from the match date.
5. **Dataset merging:** joins delivery records with match-season information using the common `id` column.
6. **Filtering and grouping:** selects relevant records and groups data by season, team, player, venue, innings or over depending on the question.

> **Scope note:** The notebook does not show a separate, comprehensive missing-value or duplicate-removal workflow. This section describes the preprocessing steps visible in the submitted notebook rather than claiming additional cleaning operations.

## 🔍 Exploratory Data Analysis (EDA)

The notebook explores IPL data through five broad areas:

- **Season analysis:** match counts, total runs and average runs per match.
- **Toss and match outcomes:** toss winners, toss decisions and match results.
- **Team analysis:** participation, wins, winning percentage, venues and innings-wise scoring.
- **Player analysis:** batting, bowling, boundaries and Player of the Match awards.
- **Scoring analysis:** boundaries, powerplay runs and final-four-over scoring.

## 🏏 Key Questions and Analysis Performed

The notebook is organised around the following 35 assignment questions.

### 📅 1. Season-wise Analysis

1. How many matches were played in each season?
2. How many runs were scored in each season?
3. What were the average runs scored per match in different seasons?

### 🪙 2. Toss and Match Analysis

4. Who has umpired the most?
5. Which team has won the most tosses?
6. What does a team decide after winning the toss?
7. How does the toss decision vary across seasons?
8. Does winning the toss imply winning the game?
9. How many matches were won by the chasing team?

### 🏆 3. Team Performance Analysis

10. Which teams have won the tournament?
11. Which team has played the most matches?
12. Which team has won the most matches?
13. Which team has the highest winning percentage?
14. Is there a lucky venue for a particular team?
15. How do teams compare across innings?
16. Which team has scored the most 200+ totals?
17. Which team has conceded the most 200+ totals?
18. What was the highest team score in a single match?
19. Which was the biggest win in terms of run margin?

### 🧢 4. Player Performance Analysis

20. Which batsmen have faced the most balls?
21. Who are the leading run-scorers?
22. Who has hit the most fours?
23. Who has hit the most sixes?
24. Who has the highest strike rate?
25. Who is the leading wicket-taker?

### 🏟️ 5. Venue and Boundary Analysis

26. Which stadium has hosted the most matches?
27. Who has won the most Player of the Match awards?
28. What is the count of fours in each season?
29. What is the count of sixes in each season?
30. How many runs were scored from boundaries in each season?
31. What was the run contribution from boundaries in each season?

### 🚀 6. Powerplay and Death-over Analysis

32. Which team scored the most runs in the first six overs?
33. Which team scored the most runs in the last four overs?
34. Which team had the best scoring run rate in the first six overs?
35. Which team had the best scoring run rate in the last four overs?

## 💡 Important Insights and Findings

The notebook is designed to identify patterns such as:

- How match counts and scoring levels change across seasons.
- Whether teams tend to bat or field after winning the toss.
- How often the toss winner is also the match winner.
- Which teams and players lead selected performance categories.
- How scoring differs between innings and phases of an innings.
- How much scoring comes from fours and sixes.

**Results are intentionally not listed here.** The README is based on the notebook's analysis code, and no complete, verified set of result values was available to support specific records or numerical claims. Run the notebook to view its outputs and charts.

> **Analysis limitation to review:** Some notebook cells use overall team run totals for questions worded as counts of 200+ match scores, and the season-wise boundary-count cells use an aggregation that returns a maximum count rather than a full count for every season. These calculations should be checked before treating those particular outputs as final findings.

## 📊 Visualizations and Charts

The notebook uses Matplotlib and Seaborn to make the analysis easier to interpret.

| Visualization | Purpose |
|---|---|
| Bar charts | Compare matches and runs across seasons |
| Bar charts | Display top run-scorers and most-hosted venues |
| Pie charts | Show toss decisions and toss/match-winner comparison |
| Count plots | Compare toss decisions across seasons |
| Grouped bar chart | Compare team scores by innings |
| Boundary contribution chart | Display runs scored from fours and sixes by season |
| Run-rate chart | Compare scoring rates for the final overs |

The notebook includes chart titles, axis labels, legends where relevant, and rotated category labels to improve readability.

## ▶️ How to Run the Project

### Option 1: Run using Google Colab

1. Download or clone this repository.
2. Download both IPL CSV datasets from the links in the [Dataset Description](#-dataset-description) section.
3. Open [Google Colab](https://colab.research.google.com/).
4. Upload `ipl_assinment.ipynb` (or the notebook's actual repository filename) to Colab.
5. Upload both CSV files to the Colab session.
6. Check that the filenames match the paths used in the notebook:

   ```python
   matches_df = pd.read_csv("/content/IPL Matches 2008-2020.csv")
   balls_df = pd.read_csv("/content/IPL Ball-by-Ball 2008-2020.csv")
   ```

7. If your files are stored in Google Drive, mount Drive and update the paths as needed.
8. Run the notebook cells from top to bottom.
9. Review the DataFrame outputs and visualizations.

### Option 2: Run locally

**1. Clone the repository**

```bash
git clone https://github.com/your-username/your-repository-name.git
```

**2. Move into the project folder**

```bash
cd your-repository-name
```

**3. Install the libraries**

```bash
pip install pandas numpy matplotlib seaborn jupyter
```

**4. Start Jupyter Notebook**

```bash
jupyter notebook
```

**5. Open the notebook**

Open `ipl_assinment.ipynb`, update the CSV file paths to match your computer, and run all cells.

## 📁 Project Folder Structure

A suggested GitHub repository structure:

```text
IPL-Data-Analysis/
│
├── ipl_assinment.ipynb
├── README.md
│
└── dataset/
    ├── IPL Matches 2008-2020.csv
    └── IPL Ball-by-Ball 2008-2020.csv
```

*The notebook uploaded for review is named `Ipl_assinment.ipynb` (capital “I”). Keep the filename in your README and run instructions consistent with the actual filename in your GitHub repository.*

## 🎓 Skills Learned

Through this project, I practised:

- Python programming for data analysis
- Reading CSV files using Pandas
- Exploring DataFrames and understanding columns
- Converting date columns and extracting years
- Merging datasets using a common key
- Filtering, grouping, sorting and aggregating data
- Analysing team, player and match statistics
- Creating charts using Matplotlib and Seaborn
- Communicating data patterns through visualizations

## 👩‍💻 Author

**Kavita Jadhav**

📧 **Email:** [kavitagj2003@gamail.com](mailto:kavitagj2003@gamail.com)

*IPL Data Analysis – Exploratory Data Analysis (EDA)*

## 🙏 Acknowledgement

I would like to thank the instructors and learning resources that supported this project. I also acknowledge the providers of the IPL match and ball-by-ball datasets used for this educational analysis.

Thanks for visiting my project!

---

<div align="center">

**🏏 Analyse the game. Discover the patterns. Let the data speak! 📊**

⭐ If you find this project useful, consider giving the repository a star.

</div>
