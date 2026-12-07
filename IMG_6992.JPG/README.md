Freshman | Bioscience Student | Python Beginner
Hello! I am Eason.  I am interested in basketball, sports statistics, and learning how Python can help us understand NBA data.
---
 My First Python Data Story
Do NBA Players Who Score More Points Play for Teams with Higher Win Rates?
1. My Question
I wanted to know whether NBA players who score more points per game tend to play for teams with higher win rates.
2. My Dataset
I used NBA player statistics and team standings from the 2024–25 NBA regular season
The dataset contains:
Player name
Team name
Points per game
Games played
Team wins
Team losses
Team win percentage
Average lifespan
📁 Dataset: `data/nba_player_stats.csv`
📁 Team standings: `data/nba_team_standings.csv`
3. Python Tools I Used
I completed the analysis in Google Colab.
Python packages:
`pandas`
`matplotlib`
Example code:
```python
import pandas as pd
import matplotlib.pyplot as plt

# Read the datasets
players = pd.read_csv("nba_player_stats.csv")
teams = pd.read_csv("nba_team_standings.csv")

# Merge player statistics with team standings
df = pd.merge(
    players,
    teams,
    on="Team",
    how="inner"
)

# Calculate team win percentage
df["WinRate"] = (
    df["Wins"] / (df["Wins"] + df["Losses"])
)

# Show the first five rows
print(df.head())

# Calculate correlation
correlation = df["PointsPerGame"].corr(
    df["WinRate"]
)

print("Correlation:", correlation)

# Create a scatter plot
plt.scatter(
    df["PointsPerGame"],
    df["WinRate"]
)

plt.xlabel("Points Per Game")
plt.ylabel("Team Win Rate")
plt.title("NBA Points and Team Win Rate")

plt.show()
```
4. My Results
The scatter plot compares NBA players' points per game with their teams' win rates.

In this study, I expected that players with higher scoring averages might be associated with teams that win more games.
However, individual scoring is not the only factor in basketball success. Team defense, assists, rebounds, teamwork, and the performance of other players can also affect the final result.
After running the Python code, I recorded the correlation coefficient and used the scatter plot to describe the relationship.
My conclusion is based on the actual data rather than assuming that high-scoring players always belong to winning teams.
A. Reading the dataset
```python
df = pd.read_csv("nba_player_stats.csv")
```
This command reads the CSV file and stores the table in a pandas DataFrame called `player`.
B. Calculating the win percentage
```python
df["WinRate"] = (
    df["Wins"] / (df["Wins"] + df["Losses"])
)
```
This calculates the team's win percentage by dividing the number of wins by the total number of games.
C. Making a scatter plot
```python
plt.scatter(
    df["PointsPerGame"],
    df["WinRate"]
)
```
This places points per game on the x-axis and team win rate on the y-axis. Each point represents one player.
6. How I Used Generative AI
I used generative AI as a learning assistant.
I asked AI to help me understand how to combine player statistics with team standings and how to interpret a correlation coefficient.
I checked the suggested code and modified it to fit my dataset.
Example prompt:
> How can I use pandas to merge NBA player statistics with team standings and calculate the relationship between points per game and team win percentage?
What I learned:
I learned that `plt.merge()` can combine two datasets using a shared column, such as a team name. I also learned that correlation can describe a relationship between two variables, but it does not prove that one variable causes the other.
7. What I Learned
Store and read data with Python
Use a pandas DataFrame
Merge two datasets
Calculate a team's win percentage
Calculate a correlation coefficient
Create a scatter plot
Explain my own Python code
Use real-world sports data for research
Upload my project to GitHub
Write a project page using Markdown
---
📓 My Colab Notebook
The submitted notebook is available here:
notebook/nba_data_story.ipynb
Students may also add a public Open in Colab link here after uploading their notebook to GitHub.
---
🙋 About Me
I am a first-year bioscience student. This is my first Python data-analysis project.
Although my major is bioscience, I am also interested in sports and data analysis. Through this project, I learned that Python can be used not only to analyze biological data but also to explore questions about basketball.
My next goal is to learn how Python can be used to analyze biological data such as DNA sequences, protein sequences, and scientific experiments.
---
Introduction to Python - Final Project - 2026
