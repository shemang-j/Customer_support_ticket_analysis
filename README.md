# 🎧 Customer Support Ticket Analysis

## 📌 Project Overview
This project analyzes customer support ticket data to uncover trends in ticket volume, resolution efficiency, customer satisfaction, and operational bottlenecks. The goal is to transform raw ticket data into actionable insights that can help improve customer experience and optimize support processes.

---

## 🎯 Objectives
- Analyze customer support ticket trends over time  
- Identify common issues and high-friction areas  
- Evaluate support performance using key metrics  
- Provide data-driven recommendations to improve support operations  

---

## 🗂️ Dataset Description
Each row in the dataset represents one customer support ticket (**ticket-level granularity**).

### Key fields include:
- **Ticket metadata:** ID, priority, status, channel  
- **Time-based fields:** first response time, time to resolution  
- **Customer feedback:** satisfaction rating  

---

## 🧹 Data Cleaning & Preparation
To ensure reliable analysis, the following cleaning steps were applied:

### 1. Date & Time Handling
- Converted `first_response_time` and `time_to_resolution` to proper datetime formats  
- Created derived metrics such as:  
  - **Time to Resolve After First Response (Hours)**  

### 2. Invalid Time Records
- Identified cases where `first_response_time > time_to_resolution`  
- Marked such records as invalid and excluded them from time-based analysis  

### 3. Missing Values
- Retained rows with missing resolution times for backlog and unresolved-ticket analysis  
- Used only **Closed** tickets for resolution-time and satisfaction analysis  

### 4. Categorical Standardization
- Standardized ticket **priority**, **status**, and **channel** values  
- Ensured consistent month ordering for time-series analysis  

---
## 📎 Project Files
- [📓 Notebook](Customer_support_ticket_analysis.ipynb)
- [📊 Slides](Customer_Support_Ticket_Analysis_Presentation.pptx)
- [📝 Report](Customer_Support_Ticket_Analysis_Report.docx)
