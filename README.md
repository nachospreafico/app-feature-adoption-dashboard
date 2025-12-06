# 📊 Product Engagement Intelligence Dashboard

### Active users, feature adoption, sessions, and usage trends.

## 📝 Overview

This project presents a **one-page Power BI dashboard** designed to analyze **user engagement** and **feature adoption** within a digital product.  
It uses a synthetic dataset of **12,000 users** and **~90,000 events**, simulating realistic app behavior such as feature views, feature usage, app sessions, and user segmentation.

The dashboard follows modern **product analytics principles** used by companies like **Revolut**, **N26**, and **Monzo**, emphasizing clarity, actionable insights, and clean design.

## 🎯 Objectives

- Track **Daily Active Users (DAU)** and **Monthly Active Users (MAU)**
- Measure **feature adoption and engagement depth**
- Analyze **usage and session trends** over time
- Support segmentation by **plan**, **device**, and **country**
- Surface **high-level insights** in a concise, executive-friendly format

## 📁 Project Structure

```
app-feature-engagement-dashboard/
│
├── data/
├── pbix/
└── assets/
```

## 📊 Key Metrics

### User Activity

- **DAU – Daily Active Users**
- **MAU – Monthly Active Users (Last 30 Days)**
- **Stickiness (DAU / MAU)**
- **Total Users**

### Feature Engagement

- **Feature Active Users (Last 30 Days)**
- **Feature Adoption (%)**
- **Feature Usage Events**
- **Engagement Depth (Users vs Events)**

### Usage Trends

- **Daily Feature Usage**
- **7-Day Rolling Average**
- **Daily Sessions**
- **Prior-Month Session Comparison**

## 🧪 Dataset

A synthetic dataset was generated to simulate realistic usage behavior. It includes:

- **users.csv** – demographics, signup date, device, plan
- **features.csv** – product feature definitions
- **events.csv** – ~90k rows of user interaction logs

## 🧠 Insights (Sample)

- Instant Transfers shows the strongest adoption and engagement.
- Budget Planner & Savings Vaults demonstrate solid secondary usage.
- Crypto Wallet & Card Controls have lower adoption.
- Usage and sessions are trending upward.
- Stickiness remains low (~11%).

## 🛠 Tools Used

- **Power BI Desktop**
- **DAX** for custom measures
- **Python (Pandas, NumPy)** for synthetic data generation
- **GitHub** for project hosting

## 📬 Contact

**Ignacio Spreafico**  
Data & Business Analyst | Driving Decisions with Python, SQL & Power BI | Statistics & Machine Learning

📧 Email: **nachospreafico06@gmail.com**  
🔗 LinkedIn: **https://www.linkedin.com/in/ignacio-spreafico**  
🐙 GitHub: **https://github.com/nachospreafico**
