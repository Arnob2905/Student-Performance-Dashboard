📘 README – Student Performance Dashboard

Project Title: Student Performance Dashboard – Academic & Behavioral Insights

🧾 Project Overview

This project focuses on building an interactive Power BI dashboard to analyze students’ academic performance, attendance, and behavior across different classes, subjects, and terms.
The dashboard helps institutions identify performance trends, attendance patterns, and behavioral issues to support better academic decisions.

🎯 Objective

Analyze student scores across subjects and terms

Track attendance percentage

Monitor behavioral incidents

Categorize students into performance levels (High / Medium / Low)

Provide interactive and drill-through analysis

📂 Dataset Used
File Name	Description
Students.csv	StudentID, Name, Gender, Class, Section
Scores.csv	StudentID, Subject, ExamType, Score, MaxScore, Term
Attendance.csv	StudentID, Date, Status (Present/Absent), Reason
Behavior.csv	StudentID, Date, BehaviorType, Notes
🔗 Data Modeling

Students table used as the dimension table

Relationships created using StudentID

One-to-many relationships between Students → Scores, Attendance, Behavior

Data cleaning performed:

Correct data types

Removed nulls where required

Standardized column names

📐 DAX Measures Created

% Score = Score / MaxScore

Average Score per Subject

Attendance %

Behavior Count per Type

Performance Category

High: ≥ 80%

Medium: 40% – 79%

Low: < 40%

📊 Visualizations

Bar Chart: Average Scores by Subject & Class

Line Chart: Performance Trend by Term

Donut Chart: Behavior Type Distribution

Table: Student-wise Scores with Conditional Formatting

Card KPIs:

Total Students

Average Attendance

Average Score

🧩 Interactivity Features

Slicers for:

Class

Section

Subject

Term

Drill-through page for individual student profile

Tooltips with mini insights

Bookmark navigation between Academic & Behavioral views

📱 Optional Feature

Mobile-optimized layout for Power BI mobile app

📦 Deliverables

.pbix Power BI file

Short documentation with insights
