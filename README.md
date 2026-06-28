# 📊 SQL Data Analyst Job Market Analysis

## 📌 Project Overview

As I started learning Data Analytics, I wanted to understand which skills companies actually look for when hiring Data Analysts. Instead of relying on assumptions, I analyzed a real-world dataset of Data Analyst job postings using SQL.

In this project, I used PostgreSQL to answer business questions related to salaries, required skills, and market demand. The goal was to identify which skills offer the best career opportunities for aspiring Data Analysts.

---

# 🎯 Business Problem

Many beginners are unsure which technical skills they should focus on to become a Data Analyst.

To answer this, I analyzed job posting data and compared the demand for different skills with their average salaries. This helped identify the most valuable skills to learn based on real hiring trends.

---

# 📂 Dataset

The dataset contains information about Data Analyst job postings from different companies.

It consists of four related tables:

| Table | Description |
|--------|-------------|
| job_postings_fact | Contains job title, salary, location, company ID and posting details |
| company_dim | Contains company information |
| skills_dim | Contains skill names (SQL, Python, Excel, etc.) |
| skills_job_dim | Connects job postings with required skills |

---

# 🛠 Tools Used

- PostgreSQL
- SQL
- VS Code
- Git
- GitHub

---

# 📖 Project Workflow

1. Imported CSV files into PostgreSQL.
2. Created tables and established relationships.
3. Explored the dataset.
4. Wrote SQL queries to answer business questions.
5. Analyzed the results.
6. Documented key insights.

---

# ❓ Business Questions

## 1. What are the highest-paying Data Analyst jobs?

This query identifies the highest-paying Data Analyst positions by filtering jobs with available salary information and sorting them in descending order.

---

## 2. What skills are required for the highest-paying jobs?

This analysis identifies which technical skills companies expect from candidates applying for the highest-paying Data Analyst roles.

---

## 3. What are the most in-demand skills?

This query counts how frequently each skill appears in job postings to determine the skills most requested by employers.

---

## 4. Which skills have the highest average salary?

This analysis calculates the average salary associated with each skill to identify the highest-paying technical skills.

---

## 5. What are the most valuable skills to learn?

Finally, I combined salary information with market demand to determine which skills provide the best balance between high demand and high salary.

---

# 💡 SQL Concepts Used

- SELECT
- WHERE
- ORDER BY
- LIMIT
- INNER JOIN
- GROUP BY
- COUNT()
- AVG()
- ROUND()
- Common Table Expressions (CTEs)
- HAVING
- Aggregate Functions

---

# 📈 Key Insights

- SQL is one of the most requested skills for Data Analyst roles.
- Python frequently appears in high-paying job postings.
- Excel remains an essential business skill.
- Tableau and Power BI are commonly required for reporting and data visualization.
- SQL and Python provide the best combination of high demand and strong salary potential.

---

# 🎓 What I Learned

Through this project, I improved my understanding of:

- Writing SQL queries on real-world datasets
- Working with multiple related tables
- Using JOINs to combine data
- Performing data aggregation
- Using CTEs to simplify complex queries
- Converting raw data into meaningful business insights

This project also helped me understand how SQL is used in real business scenarios rather than just writing queries for practice.

---

# 🚀 Future Improvements

In the future, I plan to:

- Build an interactive Power BI dashboard using this dataset.
- Perform additional analysis using Python and Pandas.
- Analyze hiring trends across different countries.
- Compare remote and on-site Data Analyst jobs.
- Add more business questions and visualizations.

---

# 📷 Project Screenshots

## Database Schema

<img width="1920" height="1080" alt="Screenshot 2026-06-28 114643" src="https://github.com/user-attachments/assets/dee0fb7e-eb72-48c7-a8cf-e3d2b9fa0b96" />


---

## Query Results

<img width="1920" height="1080" alt="Screenshot 2026-06-28 114902" src="https://github.com/user-attachments/assets/2e08ca1e-0eff-4ee6-9b98-7d550c36c52a" />


---

# 👨‍💻 About Me

Hi, I'm **Mahesh Pulmamidi**.

I'm an aspiring **Data Analyst** transitioning from a Salesforce/CRM background. I'm currently building my skills in SQL, Excel, Python, PostgreSQL, and Power BI through hands-on projects and continuous learning.

I'm actively looking for opportunities where I can apply my analytical skills and continue growing in the field of Data Analytics.

---

## 📬 Connect With Me

**LinkedIn**

https://www.linkedin.com/in/mahesh-pulmamidi-06891a225/

**GitHub**

https://github.com/maheshpulmamidi03-byte
