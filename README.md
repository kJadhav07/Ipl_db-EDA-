🏏 IPL Data Analysis – Exploratory Data Analysis (EDA)
Turning cricket deliveries into data-driven discoveries! 📊
A Python-based exploration of IPL match records, team performance, player statistics, toss decisions and scoring trends.

Python Pandas NumPy Matplotlib Seaborn Jupyter Google Colab

The players bring the action. The data brings the insights. And Pandas keeps score! 🐼

📌 Table of Contents
Project Overview
Project Objectives
Dataset Description
Technologies and Libraries
Data Cleaning and Preprocessing
Exploratory Data Analysis
Key Questions and Analysis
Important Insights and Findings
Visualizations and Charts
How to Run the Project
Project Folder Structure
Skills Learned
Author
Acknowledgement
📖 Project Overview
The Indian Premier League (IPL) is one of the most exciting T20 cricket leagues. Every match creates a huge amount of data — runs, wickets, boundaries, player performances, toss decisions and much more.

This project uses Python to explore IPL match data and ball-by-ball delivery data. The analysis focuses on understanding patterns across seasons, comparing team and player performances, studying toss outcomes, and examining scoring trends.

The notebook works with two datasets:

Matches dataset: match-level details such as teams, venue, toss winner, match winner, umpires and Player of the Match.
Deliveries dataset: ball-by-ball details such as batsman, bowler, runs, extras, wickets, innings and overs.
The analysis is implemented in a Jupyter Notebook and is compatible with Google Colab.

🎯 Project Objectives
Explore and understand the IPL datasets.
Analyse the number of matches and runs across seasons.
Study toss decisions and their relationship with match results.
Compare team participation, wins and winning percentages.
Identify notable batting and bowling performances.
Examine venues, boundaries and scoring patterns.
Compare team scoring during the powerplay and final overs.
Present data patterns through charts and visualizations.
📂 Dataset Description
The project uses the IPL datasets covering 2008–2020, as indicated by the dataset filenames.

Dataset	Description	Important columns
IPL Matches	One record per match, with match details and results.	id, date, city, venue, team1, team2, toss_winner, toss_decision, winner, result, player_of_match, umpire1, umpire2
IPL Ball-by-Ball	Delivery-level information for matches.	id, inning, over, ball, batsman, bowler, batsman_runs, extra_runs, total_runs, is_wicket, batting_team, bowling_team
Dataset download links
🏏 Download Deliveries Dataset
📋 Download Matches Dataset
Note: Download both CSV files before running the notebook. The notebook currently reads the files using the names IPL Matches 2008-2020.csv and IPL Ball-by-Ball 2008-2020.csv.

🛠️ Technologies and Libraries Used
Technology / Library	Purpose
Python	Main programming language
Pandas	Loading, handling, grouping, merging and analysing tabular data
NumPy	Numerical computing library in the Python data-analysis toolkit
Matplotlib	Creating plots and charts
Seaborn	Statistical data visualization
Jupyter Notebook	Writing and executing analysis code
Google Colab	Running the notebook in the cloud
Notebook implementation note: The uploaded notebook explicitly imports Pandas, Matplotlib and Seaborn. NumPy is included in the project technology list, but it is not explicitly imported in the notebook code inspected for this README.

🧹 Data Cleaning and Preprocessing
The notebook performs the following data preparation steps before and during the analysis:

Importing libraries: imports Pandas, Matplotlib and Seaborn, and suppresses warning messages.
Loading datasets: reads the matches and ball-by-ball CSV files into separate DataFrames.
Date conversion: converts the date column in the matches DataFrame to datetime format.
Season extraction: creates a season column using the year from the match date.
Dataset merging: joins delivery records with match-season information using the common id column.
Filtering and grouping: selects relevant records and groups data by season, team, player, venue, innings or over depending on the question.
Scope note: The notebook does not show a separate, comprehensive missing-value or duplicate-removal workflow. This section describes the preprocessing steps visible in the submitted notebook rather than claiming additional cleaning operations.

🔍 Exploratory Data Analysis (EDA)
The notebook explores IPL data through five broad areas:

Season analysis: match counts, total runs and average runs per match.
Toss and match outcomes: toss winners, toss decisions and match results.
Team analysis: participation, wins, winning percentage, venues and innings-wise scoring.
Player analysis: batting, bowling, boundaries and Player of the Match awards.
Scoring analysis: boundaries, powerplay runs and final-four-over scoring.
🏏 Key Questions and Analysis Performed
The notebook is organised around the following 35 assignment questions.

📅 1. Season-wise Analysis
How many matches were played in each season?
How many runs were scored in each season?
What were the average runs scored per match in different seasons?
🪙 2. Toss and Match Analysis
Who has umpired the most?
Which team has won the most tosses?
What does a team decide after winning the toss?
How does the toss decision vary across seasons?
Does winning the toss imply winning the game?
How many matches were won by the chasing team?
🏆 3. Team Performance Analysis
Which teams have won the tournament?
Which team has played the most matches?
Which team has won the most matches?
Which team has the highest winning percentage?
Is there a lucky venue for a particular team?
How do teams compare across innings?
Which team has scored the most 200+ totals?
Which team has conceded the most 200+ totals?
What was the highest team score in a single match?
Which was the biggest win in terms of run margin?
🧢 4. Player Performance Analysis
Which batsmen have faced the most balls?
Who are the leading run-scorers?
Who has hit the most fours?
Who has hit the most sixes?
Who has the highest strike rate?
Who is the leading wicket-taker?
🏟️ 5. Venue and Boundary Analysis
Which stadium has hosted the most matches?
Who has won the most Player of the Match awards?
What is the count of fours in each season?
What is the count of sixes in each season?
How many runs were scored from boundaries in each season?
What was the run contribution from boundaries in each season?
🚀 6. Powerplay and Death-over Analysis
Which team scored the most runs in the first six overs?
Which team scored the most runs in the last four overs?
Which team had the best scoring run rate in the first six overs?
Which team had the best scoring run rate in the last four overs?
💡 Important Insights and Findings
The notebook is designed to identify patterns such as:

How match counts and scoring levels change across seasons.
Whether teams tend to bat or field after winning the toss.
How often the toss winner is also the match winner.
Which teams and players lead selected performance categories.
How scoring differs between innings and phases of an innings.
How much scoring comes from fours and sixes.
Results are intentionally not listed here. The README is based on the notebook's analysis code, and no complete, verified set of result values was available to support specific records or numerical claims. Run the notebook to view its outputs and charts.

Analysis limitation to review: Some notebook cells use overall team run totals for questions worded as counts of 200+ match scores, and the season-wise boundary-count cells use an aggregation that returns a maximum count rather than a full count for every season. These calculations should be checked before treating those particular outputs as final findings.

📊 Visualizations and Charts
The notebook uses Matplotlib and Seaborn to make the analysis easier to interpret.

Visualization	Purpose
Bar charts	Compare matches and runs across seasons
Bar charts	Display top run-scorers and most-hosted venues
Pie charts	Show toss decisions and toss/match-winner comparison
Count plots	Compare toss decisions across seasons
Grouped bar chart	Compare team scores by innings
Boundary contribution chart	Display runs scored from fours and sixes by season
Run-rate chart	Compare scoring rates for the final overs
The notebook includes chart titles, axis labels, legends where relevant, and rotated category labels to improve readability.

▶️ How to Run the Project
Option 1: Run using Google Colab
Download or clone this repository.

Download both IPL CSV datasets from the links in the Dataset Description section.

Open Google Colab.

Upload ipl_assinment.ipynb (or the notebook's actual repository filename) to Colab.

Upload both CSV files to the Colab session.

Check that the filenames match the paths used in the notebook:

matches_df = pd.read_csv("/content/IPL Matches 2008-2020.csv")
balls_df = pd.read_csv("/content/IPL Ball-by-Ball 2008-2020.csv")
If your files are stored in Google Drive, mount Drive and update the paths as needed.

Run the notebook cells from top to bottom.

Review the DataFrame outputs and visualizations.

Option 2: Run locally
1. Clone the repository

git clone https://github.com/your-username/your-repository-name.git
2. Move into the project folder

cd your-repository-name
3. Install the libraries

pip install pandas numpy matplotlib seaborn jupyter
4. Start Jupyter Notebook

jupyter notebook
5. Open the notebook

Open ipl_assinment.ipynb, update the CSV file paths to match your computer, and run all cells.

📁 Project Folder Structure
A suggested GitHub repository structure:

IPL-Data-Analysis/
│
├── ipl_assinment.ipynb
├── README.md
│
└── dataset/
    ├── IPL Matches 2008-2020.csv
    └── IPL Ball-by-Ball 2008-2020.csv
The notebook uploaded for review is named Ipl_assinment.ipynb (capital “I”). Keep the filename in your README and run instructions consistent with the actual filename in your GitHub repository.

🎓 Skills Learned
Through this project, I practised:

Python programming for data analysis
Reading CSV files using Pandas
Exploring DataFrames and understanding columns
Converting date columns and extracting years
Merging datasets using a common key
Filtering, grouping, sorting and aggregating data
Analysing team, player and match statistics
Creating charts using Matplotlib and Seaborn
Communicating data patterns through visualizations
👩‍💻 Author
Kavita Jadhav

📧 Email: kavitagj2003@gamail.com

IPL Data Analysis – Exploratory Data Analysis (EDA)

🙏 Acknowledgement
I would like to thank the instructors and learning resources that supported this project. I also acknowledge the providers of the IPL match and ball-by-ball datasets used for this educational analysis.

Thanks for visiting my project!

🏏 Analyse the game. Discover the patterns. Let the data speak! 📊

⭐ If you find this project useful, consider giving the repository a star.
