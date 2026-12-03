# 🐍 Programming in Python for Business (MIS 301)

> Group coursework for **MIS 301: Programming in Python for Business** at Becamex Business School, Eastern International University (EIU), Quarter 1, 2025/2026.
> Lecturers: Ms. Bui Nguyen Minh Ngoc & Mr. Nguyen Tien Phat · **Group 1**

This repository contains two projects:

<table>
  <tr>
    <th>#</th><th>Project</th><th>Type</th><th>Main skills</th>
  </tr>
  <tr>
    <td align="center">1</td>
    <td><b>Shopping Smart</b></td>
    <td>Answering given questions with Python</td>
    <td>Pandas, functions, if/elif/else, loops</td>
  </tr>
  <tr>
    <td align="center">2</td>
    <td><b>Global AI Job Market Salary Analysis</b></td>
    <td>Self directed analysis (own questions and insights)</td>
    <td>Data cleaning, merging, EDA, Matplotlib, Seaborn</td>
  </tr>
</table>

<br>

## Project 1: Shopping Smart

<a href="https://colab.research.google.com/github/thanquengoc/Programming_in_Python_for_Business/blob/main/MIS301_Project1_Group1.ipynb"><img src="https://img.shields.io/static/v1?label=Open%20in&message=Colab&color=F9AB00&logo=googlecolab&logoColor=white" alt="Open in Colab"/></a>

### 🎯 Objective
Use Python to answer **15 given questions** about the prices of **500 grocery items** at **3 supermarkets** (A, B and C), to find out where shoppers can buy smart.

📁 Dataset: [`01_Shopping_Smart_Dataset.csv`](01_Shopping_Smart_Dataset.csv) (500 rows × 4 columns: item, supermarket_A, supermarket_B, supermarket_C)

### 🧩 Questions covered
<table>
  <tr><th>Part</th><th>Questions</th><th>Python used</th></tr>
  <tr>
    <td><b>Basic Exploration</b></td>
    <td>Number of items, column types and missing values, average price per supermarket, average price per item, min / max / range per item</td>
    <td><code>len()</code>, <code>.info()</code>, <code>.mean()</code>, <code>.min()</code>, <code>.max()</code></td>
  </tr>
  <tr>
    <td><b>Comparison & Logic</b></td>
    <td>Cheapest supermarket overall, cheapest store per item, how often each store is cheapest, item with the largest price gap, items with a gap above 10,000 VND</td>
    <td><code>.idxmin()</code>, <code>.idxmax()</code>, <code>.value_counts()</code>, <code>.loc[]</code>, filtering</td>
  </tr>
  <tr>
    <td><b>Control Flows & Functions</b></td>
    <td>Tag items as "Expensive" (average above 80,000 VND), find the value store with if/elif/else, print price differences with a custom function and a loop</td>
    <td><code>def</code>, <code>if/elif/else</code>, <code>.apply()</code>, <code>for</code> loop, <code>.iterrows()</code></td>
  </tr>
</table>

### 📌 Key answers
<table>
  <tr><th>Question</th><th>Answer</th></tr>
  <tr><td>Items in the dataset</td><td><b>500</b> items, no missing values</td></tr>
  <tr><td>Average price per supermarket</td><td>A: 55,825 VND · B: 55,812 VND · C: 55,898 VND</td></tr>
  <tr><td>Lowest average price</td><td><b>Supermarket B</b></td></tr>
  <tr><td>Times each store is the cheapest</td><td>C: <b>198</b> · B: 174 · A: 128</td></tr>
  <tr><td>Largest price gap</td><td><b>Soft Drink</b>: 11,444 VND (16,872 at B vs 5,428 at C)</td></tr>
  <tr><td>Items with a gap above 10,000 VND</td><td><b>13</b> items</td></tr>
  <tr><td>Items tagged "Expensive"</td><td><b>113</b> items</td></tr>
</table>

💡 **Takeaway:** the three supermarkets have almost the same average price, but prices of the same item can differ a lot. **Supermarket C** is the cheapest store for the most items, so comparing item by item saves more money than picking one store.

<br>

## Project 2: Global AI Job Market Salary Analysis

<a href="https://colab.research.google.com/github/thanquengoc/Programming_in_Python_for_Business/blob/main/MIS301_Project2_Group_1.ipynb"><img src="https://img.shields.io/static/v1?label=Open%20in&message=Colab&color=F9AB00&logo=googlecolab&logoColor=white" alt="Open in Colab"/></a>
📄 [Presentation slides](MIS301_Project2_Group%201.pdf)

### 🎯 Business problem
As an employer hiring international candidates, we need to offer a fair and competitive salary.
**Main question:** *What factors might affect global AI job salaries?*

In this project, our group framed the problem, chose our own questions and drew our own insights.

### 📁 Data
<table>
  <tr><th>File</th><th>Size</th><th>Content</th></tr>
  <tr><td><code>ai_job_dataset.csv</code></td><td>15,000 rows × 19 columns</td><td>AI job postings: title, salary, experience, location, skills, remote ratio, posting date…</td></tr>
  <tr><td><code>ai_education_salary.csv</code></td><td>298 rows × 3 columns</td><td>Average salary and experience by education level</td></tr>
</table>

### 🧹 Data preparation
1. **Data types:** converted <code>posting_date</code> and <code>application_deadline</code> to datetime.
2. **Missing values:** removed rows with missing values, since the dataset stays large enough and filling values could add bias.
3. **Duplicates:** none found.
4. **Outliers:** very high salaries were **kept**, because they reflect real senior and specialist roles.
5. **Merging:** a direct merge exploded the data to **728,386 rows**, because each education level had many rows. We fixed it by averaging salary and experience per education level first (1 level = 1 row), then merging again.

✅ Result: **14,777** clean job profiles ready for analysis.

<p align="center"><img src="images/outliers_jobs_boxplot.png" width="550" alt="Outlier check"/></p>

### 📊 Insights

**Insight 1: What are the 5 most popular skills?**
<p align="center"><img src="images/insight1_top5_skills.png" width="650" alt="Top 5 skills"/></p>

**Python, SQL, Kubernetes, TensorFlow and Scala** are the most requested skills. They work as a minimum requirement to filter candidates, not as a reason to pay more.

**Insight 2: What factors most strongly influence salary?**
<p align="center">
  <img src="images/insight2_correlation_heatmap.png" width="420" alt="Correlation heatmap"/>
  <img src="images/insight2_salary_by_experience.png" width="420" alt="Salary by experience"/>
</p>

**Years of experience** is the strongest factor (correlation **0.74**). Remote ratio, job description length and benefits score have almost no effect. Salary rises in clear steps by level, from about $63K with no experience to about $190K after 10 years. Companies should build a salary framework based on experience levels.

**Insight 3: Job posting salaries vs general education data**
<p align="center"><img src="images/insight3_salary_comparison_by_education.png" width="700" alt="Salary comparison by education"/></p>

Real AI job postings pay more than the general education salary data at every education level. Companies should offer a slightly higher salary than general market data suggests.

**Insight 4: What are the 10 highest paying countries for AI jobs?**
<p align="center"><img src="images/insight4_top10_countries.png" width="700" alt="Top 10 countries"/></p>

**Switzerland, Denmark and Norway** pay the most, showing that salary depends a lot on where the job and the candidate are.

**Insight 5: Which skills come with the highest average salary?**
<p align="center"><img src="images/insight5_top10_skills_by_salary.png" width="750" alt="Top 10 skills by salary"/></p>

**Scala, Deep Learning, Git and Docker** are linked to the highest average salaries, so employers can use these skills to adjust the offer after the interview.

### ✅ Conclusion
AI salaries are mainly shaped by **years of experience**, **the candidate's country** and **the skills they show**. Common skills set the minimum bar, while advanced skills and experience push the salary up.

<br>

## 🛠️ Tools
<img src="https://img.shields.io/static/v1?label=&message=Python&color=3776AB&logo=python&logoColor=white" alt="Python"/>
<img src="https://img.shields.io/static/v1?label=&message=Pandas&color=150458&logo=pandas&logoColor=white" alt="Pandas"/>
<img src="https://img.shields.io/static/v1?label=&message=Matplotlib&color=11557C" alt="Matplotlib"/>
<img src="https://img.shields.io/static/v1?label=&message=Seaborn&color=4C72B0" alt="Seaborn"/>
<img src="https://img.shields.io/static/v1?label=&message=Google%20Colab&color=F9AB00&logo=googlecolab&logoColor=white" alt="Google Colab"/>
