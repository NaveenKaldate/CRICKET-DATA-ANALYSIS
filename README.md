# CRICKET-DATA-ANALYSIS
Cricket Performance Analysis using NumPy to analyze player scores, calculate statistics, identify milestones, and evaluate overall batting performance.
# 🏏 Cricket Performance Analysis using NumPy

A beginner-friendly Python project that analyzes a cricket player's performance using **NumPy**. The project performs statistical analysis on a player's scores over multiple matches and generates useful insights about their batting performance.

---

## 📖 Project Overview

This project demonstrates how **NumPy** can be used for efficient numerical computations and sports data analysis.

Using a sample dataset representing a player's scores across 14 IPL matches, the program calculates important batting statistics such as total runs, average score, highest score, number of fifties, centuries, ducks, and overall performance.

---

## 🎯 Objectives

- Analyze a player's batting performance.
- Learn NumPy array operations.
- Perform statistical calculations.
- Filter data using NumPy conditions.
- Evaluate player consistency.

---

## 🛠️ Technologies Used

- Python
- NumPy

---

## 📂 Dataset

The dataset consists of a player's scores in 14 IPL matches.

```python
scores = [45, 56, 67, 23, 89, 100, 23, 46, 89, 111, 56, 0, 12, 67]
```

---

## 📊 Analysis Performed

The project calculates:

- ✅ Total Runs
- ✅ Total Matches Played
- ✅ Highest Score
- ✅ Lowest Score
- ✅ Average Score
- ✅ Number of Half Centuries (50–99)
- ✅ Number of Centuries (100+)
- ✅ Number of Ducks (0)
- ✅ Consistent Scores (Above Average)
- ✅ Best Match Index
- ✅ Worst Match Index
- ✅ Overall Performance Rating

---

## 🧮 NumPy Functions Used

- `np.array()`
- `np.sum()`
- `np.max()`
- `np.min()`
- `np.average()`
- `np.mean()`
- `np.argmax()`
- `np.argmin()`

---

## 📈 Performance Evaluation

Based on the player's average score:

| Average Score | Performance |
|--------------|-------------|
| > 80 | Excellent |
| 50 – 80 | Good |
| 30 – 49 | Average |
| < 30 | Poor |

---

## 📁 Project Structure

```
Cricket-Performance-Analysis/
│
├── cricket_analysis.py
├── README.md
└── requirements.txt
```

---

## ▶️ How to Run

Clone the repository

```bash
git clone https://github.com/your-username/Cricket-Performance-Analysis.git
```

Install NumPy

```bash
pip install numpy
```

Run the project

```bash
python cricket_analysis.py
```

---

## 📋 Sample Output

The program displays:

- Total Runs
- Highest Score
- Lowest Score
- Average Score
- Number of 50s
- Number of Centuries
- Number of Ducks
- Above Average Scores
- Best Match
- Worst Match
- Overall Performance

---

## 🎓 Learning Outcomes

This project helped me understand:

- NumPy Arrays
- Statistical Analysis
- Array Filtering
- Conditional Selection
- Aggregation Functions
- Index-Based Operations
- Basic Sports Data Analysis

It also demonstrates how NumPy can be used for analyzing numerical datasets efficiently in domains such as sports analytics, finance, business intelligence, and data science.

---

## 🚀 Future Improvements

- Analyze multiple players
- Compare player performances
- Read scores from CSV/Excel files
- Visualize performance using Matplotlib
- Build an interactive dashboard
- Calculate Strike Rate and Batting Average
- Add season-wise performance analysis

---

## 👨‍💻 Author

**Naveen Kaldate**

If you found this project helpful, don't forget to ⭐ the repository!

Happy Coding! 🚀
