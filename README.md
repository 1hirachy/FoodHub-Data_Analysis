# 🍔 FoodHub Data Analysis

## 📌 Project Overview

FoodHub is a food delivery platform that connects customers with restaurants through a mobile application. As competition in the food delivery industry grows, understanding customer behavior, restaurant performance, and operational efficiency becomes critical for business success.

This project analyzes FoodHub's order data to uncover customer ordering patterns, restaurant popularity, cuisine preferences, delivery performance, and revenue opportunities.

---

## 🎯 Business Objective

The FoodHub management team wants to answer the following questions:

* Which restaurants receive the highest number of orders?
* What cuisines are most popular among customers?
* How do ordering patterns differ between weekdays and weekends?
* How satisfied are customers based on ratings?
* Are delivery and preparation times impacting customer experience?
* What business opportunities can increase customer retention and revenue?

---

## 📊 Dataset Information

The dataset contains information related to customer orders placed through the FoodHub platform, including:

| Feature               | Description                      |
| --------------------- | -------------------------------- |
| Order ID              | Unique identifier for each order |
| Customer ID           | Unique customer identifier       |
| Restaurant Name       | Restaurant receiving the order   |
| Cuisine Type          | Type of cuisine ordered          |
| Cost of Order         | Total order amount               |
| Day of Week           | Weekday or Weekend               |
| Rating                | Customer satisfaction score      |
| Food Preparation Time | Time taken to prepare food       |
| Delivery Time         | Time taken to deliver the order  |

---

## 🛠️ Tools & Technologies

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Jupyter Notebook

---

## 🔍 Exploratory Data Analysis

The following analyses were performed:

### Data Quality Assessment

* Missing value analysis
* Duplicate record checks
* Data type validation

### Customer Behavior Analysis

* Order frequency distribution
* Spending patterns
* Customer ratings analysis

### Restaurant Performance Analysis

* Top-performing restaurants
* Order volume comparison
* Customer satisfaction trends

### Cuisine Analysis

* Most popular cuisines
* Revenue contribution by cuisine
* Customer preferences

### Operational Analysis

* Food preparation time distribution
* Delivery time analysis
* Service efficiency assessment

---

## 📈 Key Insights

### Customer Preferences

* American, Japanese, and Italian cuisines generated the highest order volumes.
* Customers showed strong preference for a limited set of restaurants.

### Ordering Trends

* Weekend order volume was significantly higher than weekday volume.
* Higher order activity suggests increased demand during leisure periods.

### Customer Satisfaction

* Most customers provided ratings between 4 and 5 stars.
* Overall customer sentiment toward the platform was positive.

### Operational Efficiency

* Food preparation and delivery times remained within acceptable ranges.
* Faster service generally correlated with higher customer ratings.

---

## 💡 Business Recommendations

### 1. Promote High-Performing Restaurants

Feature top restaurants more prominently within the application to maximize customer engagement and revenue.

### 2. Expand Popular Cuisine Options

Increase partnerships with restaurants offering high-demand cuisines such as American, Japanese, and Italian food.

### 3. Optimize Weekend Operations

Allocate additional delivery resources during weekends to manage increased demand effectively.

### 4. Customer Loyalty Programs

Introduce targeted promotions and loyalty rewards for repeat customers to improve retention.

### 5. Monitor Service Times

Continue tracking preparation and delivery performance to maintain high customer satisfaction levels.

---

## 📂 Repository Structure

```text
foodhub-data-analysis/
│
├── data/
│   └── foodhub_order.csv
│
├── notebooks/
│   └── FoodHub_Data_Analysis.ipynb
│
├── README.md
├── requirements.txt
└── .gitignore
```

---

## 🚀 How to Run the Project

### Clone Repository

```bash
git clone https://github.com/<your-github-username>/foodhub-data-analysis.git
cd foodhub-data-analysis
```

### Install Dependencies

```bash
pip install -r requirements.txt
```

### Launch Jupyter Notebook

```bash
jupyter notebook
```

Open the notebook and run all cells.

---

## 📷 Sample Visualizations

The project includes visualizations for:

* Cuisine popularity distribution
* Restaurant order rankings
* Customer rating analysis
* Delivery time distribution
* Revenue analysis

---

## 🎓 Skills Demonstrated

* Exploratory Data Analysis (EDA)
* Data Cleaning & Validation
* Statistical Analysis
* Business Insight Generation
* Data Visualization
* Storytelling with Data
* Python for Analytics

---

## ⭐ Project Outcome

This analysis provides actionable insights that can help FoodHub improve customer satisfaction, optimize operational efficiency, strengthen restaurant partnerships, and increase overall revenue growth.
