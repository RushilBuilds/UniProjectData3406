# Assignment 2

## Driving Problem
**Question:** Do they show variation in activity levels depending on their sleep/wake times or late-night activity?  
**Importance:** Understanding variations in activity helps relate daily behavior to sleep patterns and overall health insights.

---

## Team Members, Roles, and Wiki Pages

| Name | Role | Personal Wiki Page |
|------|------|------------------|
| Tanvi Bangar | Manager,  Notetaker| [Link](https://github.sydney.edu.au/rpet2272/2025-DATA3406-CC04-Group02/wiki/Tanvi-Bangar-%E2%80%90-Personal-Planning-and-Progress) |
| Niharika Chomal | README Coordinator,  Requirements checker| [Link](https://github.sydney.edu.au/rpet2272/2025-DATA3406-CC04-Group02/wiki/Niharika-Chomal%E2%80%90-Personal-Planning-and-Progress-Page) |
| Aadhya Gulati | Ethics Analyst, Doom sayer | [Link](https://github.sydney.edu.au/rpet2272/2025-DATA3406-CC04-Group02/wiki/Aadhya-Gulati-%E2%80%90-Personal-Planning-and-Progress) |
| Sterling Kwan | Code Reviewer, Product notebook co-ordinator | [Link](https://github.sydney.edu.au/rpet2272/2025-DATA3406-CC04-Group02/wiki/Sterling-Kwan-%E2%80%90-Personal-Planning-and-Progress) |
| Aishwarya Manivannan | Tracker, Ed tracker | [Link](https://github.sydney.edu.au/rpet2272/2025-DATA3406-CC04-Group02/wiki/Aishwarya-Manivannan-%E2%80%90-Personal-Planning-and-Progress) |
| Rushil Petrus | GitHub Expert,  Aesthetics analyst| [Link](https://github.sydney.edu.au/rpet2272/2025-DATA3406-CC04-Group02/wiki/Rushil-Petrus-%E2%80%93-Personal-Planning-and-Progress-Page) |

---

## Overview and Motivation
Personal informatics uses individual data from wearable devices (smartwatch, Fitbit, smartphone) to gain insights into physical activity and inactivity.  
These insights are valuable for **long-term health and wellness** and can also reveal **patterns across a group of people**.  
Our group analyses such data through **notebooks and visualizations** to answer the driving problem.

---

## Dataset
**Source:** Fitbit Fitness Tracker Data (Kaggle, CC0: Public Domain)  

**Files used:**  
- `dailySteps_merged.csv` – Daily step counts  
- `hourlySteps_merged.csv` – Hourly step counts  
- `minuteStepsWide_merged.csv` – Minute-level step counts  

**Dataset Description:**  
Collected via Amazon Mechanical Turk survey (March–May 2016), with 30 Fitbit users submitting minute-level data. Variation exists due to device types and individual tracking habits.

---

## Specification / Checklist
**Main components for this assignment:**  
1. **README page** – Introduction, team roles, links to individual wiki pages, brief descriptions of notebooks and code.  
2. **Ethical Analysis** – Stakeholder analysis, data characterisation, privacy considerations, problem relevance.  
3. **Use of Issues & Wiki** – Document group processes, meeting minutes, links to issues and commits.  
4. **Group Reflection** – Evaluate team performance, closed-loop communication, adaptations, critique of product notebook.  
5. **Product Notebook Code** – Full analysis pipeline, literate programming, authorship statements.  
6. **Results & Answering Driving Question** – Data cleaning, descriptive analytics, visualizations, interpretations.

---

## Ethical Analysis
**Placeholder:** Link to wiki page for ethical analysis, stakeholder considerations, and data characterisation.

---

## Use of Issues and Wiki for Group Processes
**Placeholder:** Link to wiki pages documenting:  
- Work completed by each team member  
- Meeting minutes with dates, attendees, and Scrum-style updates  
- Links to associated GitHub Issues  

---

## Group Reflection
**Placeholder:** Link to wiki page summarizing reflections on group performance:  
- Planning effectiveness  
- Adaptation and backup behaviour  
- Mutual performance monitoring  
- Closed-loop communications
- Critique of product notebook (literate programming, results quality, presentation)

---

## Product Notebook Code
**Link to Product Notebook(s):** [Insert URL to specific commit]  

**Description:**  
Notebook performs all steps from data cleaning, exploration, analysis, and visualization to answering the driving question.  
Includes literate programming, clear headings, reusable functions, and documented assumptions.

**Goals:**
The goal of the product notebook is to deliver a clean, well-documented analysis pipeline—from raw FitBit data through cleaning, transformation, and feature engineering to final results and visualisation.

The driving probolem will be tackled by using descriptive statistics, comparative analyses, and graphical summaries.
This will include literate programming practices—using headings, concise markdown explanation blocks, and modular code so others can read and reproduce findings efficiently. Ensuring all figures and tables have clear labels, legends, and brief explanations directing attention to relevant findings. Summarised final results with direct commentary relating outcomes to the driving problem, supported by quantitative and visual evidence. Maintain ethical standards and data privacy in handling participant data by deidentifying and explicitly state data limitations, accuracy, and uncertainties arising during analysis.

**Data Description:**
The raw dataset originates from 3 csv files provided (dailysteps_merged.csv, hourlysteps_Merged.csv and minutesteps_merged.csv). Each representing different time durations for the participants step data.

dailysteps_merged.csv: Each row in the file represents a single day of activity for one individual, and contains three columns; Id for the participant identifier, ActivityDay for the specific calendar date in YYYY-MM-DD format, and StepTotal which records the total number of steps taken by that participant on the given day. This structure supports a straightforward analysis of overall daily activity patterns and enables comparison of step counts across different days and individuals.

hourlysteps_merged.csv: Each row consists of the participant Id , an ActivityHour column marking the start time of the hour (formatted as YYYY-MM-DD HH:MM:SS AM/PM ), and a  StepTotal column that accumulates the number of steps taken during that specific hour. This granularity is particularly useful for uncovering trends in intraday activity such as periods of heightened or reduced movement or for mapping step counts to potential sleep/wake or late-night hours.

minutesteps_merged.csv: Each row includes the participant Id and the date for the record, followed by 60 columns—one for each minute of a 24-hour period—where each column contains the step count recorded at that precise minute. This exceptionally detailed dataset supports fine-grained behavioural analysis and allows for the detection of subtle variations in activity, such as those that might be linked to specific sleep or wake intervals, or late-night movements.

---

## Product Notebook Results
**Pipeline:** Raw data → Cleaned data → Descriptive analytics → Visualizations → Driving question analysis  

**Observations & Visualizations:**  
- Figures with clear axes, legends, and annotations  
- Tables summarizing daily and minute-level step counts  
- Patterns of activity variation linked to sleep/wake cycles  

**Conclusion:**  
[Placeholder for final answer to the driving problem]

---
