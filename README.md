# ⚽ European Football Analysis

## 📌 Project Overview

This project analyzes European football data using **SQLite**, **Python**, and **Jupyter Notebook**.  
It includes data exploration, cleaning, SQL queries, and visualization with **Matplotlib**, **Plotly**, and **Dash**.  
The goal is to extract insights about goals, teams, players, and leagues across multiple seasons.

---

## 📊 Dataset Description

The dataset comes from the **European Soccer Database** (Kaggle).  
It contains match and player statistics across **11 European leagues** between **2008/2009 and 2015/2016** seasons.

- **Matches:** ~25,000 matches with goals, teams, and players.
- **Teams:** 300+ professional clubs across Europe.
- **Players:** 10,000+ players with FIFA attributes (overall rating, potential, passing, dribbling, etc.).
- **Countries & Leagues:** 11 countries including Spain (La Liga), England (Premier League), Italy (Serie A), Germany (Bundesliga), and France (Ligue 1).

This dataset allows analysis of **league performance**, **team consistency**, **player statistics**, and **overall football trends**.

---

## 📂 Project Structure

- `notebooks/` → Jupyter notebooks with SQL queries & analysis
- `app.py` → Dash interactive dashboard
- `requirements.txt` → Python libraries needed
- `assets/` → Images & wordcloud

---

## ⚙️ Tech Stack

- **Python** (pandas, numpy, matplotlib, plotly, dash, folium, squarify)
- **SQLite** for database
- **Jupyter Notebook** for data exploration
- **Dash + Plotly** for interactive dashboard

---

## 🔍 Key Insights

- ⚽ Average goals per league and per season
- 🏆 Top 10 teams by goals & wins
- 👕 Top players by appearances
- 🌍 Number of clubs per country
- 🏠 Home win percentage by league

---

## 📊 Sample Visualizations

### Average Goals per Season

![avg_goals](Visuals/Average_Goals_per_Season.png)

### Average Goals per Season by League

!![avg_goals_league](Visuals/Average_Goals_per_Season_by_League.png)

### Home Win Percentage by League

![home_win](Visuals/Home_Win_Percentage_by_League.png)

---
