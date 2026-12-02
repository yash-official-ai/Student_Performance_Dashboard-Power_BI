# 🎓 Student Performance & Behavioral Analytics

Bridging Academic Outcomes with Student Conduct Through Interactive BI

An end-to-end executive Power BI solution designed to track 1,000+ students across subjects, terms, attendance benchmarks, and behavioral patterns—empowering educators to spot at-risk students in seconds.

# 🎯 Key Insights at a Glance

# 📌 Core Metric

# 📊 Live Value

# 💡 Analytical Takeaway

Total Enrolled Cohort

1,000

Multi-class (1–12) & multi-section student coverage

Overall Attendance Rate

90.05%

Tracked dynamically against a 90.00% Target Gauge

Cohort Average Score

49.87%

Segmented into High, Medium, and Low risk tiers

Behavioral Incidents Logged

7,000+

Categorized across Participative, Helpful, Late, Disruptive & Absent

# ✨ Interactive Features & UX Architecture

## 🎛️ Dynamic Slicer Sidebar: Instant cross-filtering by Class, Section, Subject, and Term inside a warm sand-toned control panel.

## 🔄 One-Click View Switching (Bookmark Navigator): Seamlessly toggle between Academic View and Behavioral View without leaving the main canvas.

## 🔍 Student-Level Drillthrough (Student Profile): Right-click any student in the Performance & Risk Summary table to launch an individualized diagnostic page with subject-wise scores and behavioral notes.

## 💬 Custom Hover Tooltips (Report Page Tooltip): Hovering over subject bars reveals live Attendance % and Behavior Count popups on the fly.

📱 Responsive Mobile View: Dedicated mobile-optimized layout for on-the-go leadership reviews.

# 🏗️ Data Model & DAX Engineering

Built on a clean 1-to-Many Star Schema for zero-ambiguity filtering and fast query performance:

                  ┌─────────────────┐
                  │    Students     │  (Dimension: StudentID, Name, Class, Section, Gender)
                  └────────┬────────┘
                           │ 1
           ┌───────────────┼───────────────┐
           ▼ *             ▼ *             ▼ *
   ┌───────────────┐ ┌───────────────┐ ┌───────────────┐
   │    Scores     │ │  Attendance   │ │   Behavior    │
   └───────────────┘ └───────────────┘ └───────────────┘


# ⚙️ Custom DAX Measures

% Score — Normalized percentage calculation across varying exam maximums.

Attendance % — Ratio of Present days to total recorded attendance logs.

Performance Category — Dynamic conditional tiering (High ≥ 75%, Medium 45%–74%, Low < 45%).

Behavior Count — Distinct incident tracking across behavioral classifications.

# 🚀 How to Run Locally

Clone this repository or download Student Performance Dashboard.pbix.

Open the file in Microsoft Power BI Desktop.

Use the left sidebar slicers to filter cohorts, or Right-Click → Drillthrough → Student Profile on any student row.
