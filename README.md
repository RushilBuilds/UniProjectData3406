# **ASSIGNMENT 2**

## [ 1 ] ❖ **Driving Problem**

> **Research Question:**  
Do individuals show variation in their activity levels depending on their sleep/wake times or late-night activity?

> **Why This Matters:**  
Understanding variations in daily activity in relation to sleep patterns can provide insights into overall health, behavioural routines, and potential lifestyle improvements.

---

## **Our Team, Roles, and Personal Progress Pages**

| **Team Member** | **Roles** | **Personal Progress Page** |
|---|---|---|
| **Aadhya Gulati** | • Ethics Analyst  <br> • Doom Sayer | [Wiki Link](https://github.sydney.edu.au/rpet2272/2025-DATA3406-CC04-Group02/wiki/●--Aadhya-Gulati-%E2%80%90-Personal-Planning-and-Progress) |
| **Aishwarya Manivannan** | • Manager  <br> • Ed Tracker | [Wiki Link](https://github.sydney.edu.au/rpet2272/2025-DATA3406-CC04-Group02/wiki/●--Aishwarya-Manivannan-%E2%80%90-Personal-Planning-and-Progress) |
| **Niharika Chomal** | • README Coordinator  <br> • Requirements Checker | [Wiki Link](https://github.sydney.edu.au/rpet2272/2025-DATA3406-CC04-Group02/wiki/●--Niharika-Chomal%E2%80%90-Personal-Planning-and-Progress-Page) |
| **Rushil Petrus** | • GitHub Expert  <br> • Aesthetics Analyst | [Wiki Link](https://github.sydney.edu.au/rpet2272/2025-DATA3406-CC04-Group02/wiki/●--Rushil-Petrus-–-Personal-Planning-and-Progress-Page) |
| **Sterling Kwan** | • Code Reviewer  <br> • Product Notebook Coordinator | [Wiki Link](https://github.sydney.edu.au/rpet2272/2025-DATA3406-CC04-Group02/wiki/●--Sterling-Kwan-%E2%80%90-Personal-Planning-and-Progress) |
| **Tanvi Bangar** | • Tracker  <br> • Notetaker | [Wiki Link](https://github.sydney.edu.au/rpet2272/2025-DATA3406-CC04-Group02/wiki/●--Tanvi-Bangar-%E2%80%90-Personal-Planning-and-Progress) |

---
 
## [ 2 ] ❖ **Ethical Analysis**

> This section is documented in detail in the wiki, including stakeholders, data characteristics, and ethical considerations.

**Link:** [Ethical Analysis wiki](https://github.sydney.edu.au/rpet2272/2025-DATA3406-CC04-Group02/wiki/%5B-4-%5D-Ethical-Analysis)

**This page includes:**

**1. Stakeholder Analysis**  
- Identification of three key stakeholders.  
- For each stakeholder: description, relevance, benefits, and risks.

**2. Data Characterisation**  
- High-level dataset description with an example and justification.  
- Number of individuals and extent of data available per individual.  
- Resolution, accuracy, uncertainty, and completeness.

**3. Data Ownership, Access, and Privacy**  
- Summary of data access and storage responsibilities.  
- Ethical implications for use.

**4. Suitability of Data for the Driving Question**  
- Discussion of how well the dataset can answer the research question.  
- Impact of conclusions on stakeholder groups.
  
---

## [ 3 ] ❖ **Use of Issues and Wiki for Group Processes**

> Documentation of contributions, workflow decisions, and progress monitoring is maintained in the wiki and GitHub Issues.

**Link:** [Member Work Summary wiki](https://github.sydney.edu.au/rpet2272/2025-DATA3406-CC04-Group02/wiki/%5B-6-%5D-Member-Work-Summary) 

**This page includes:**

- A summary of each team member’s contributions.
- Links to relevant GitHub Issues, code commits, and wiki pages.


**Link:** [Meeting Minutes wiki](https://github.sydney.edu.au/rpet2272/2025-DATA3406-CC04-Group02/wiki/%5B-5-%5D-Meeting-Minutes)

**It shows:**

- Weekly meeting documentation including:
  - Attendance
  - Scrum reports (work done, planned, challenges)
  - Discussion points and decisions
  - Agreement sign-off by all members
- Systematic use of GitHub Issues to:
  - Allocate and track tasks
  - Log progress and task completion with evidence
  
---

## [ 4 ] ❖ **Group Reflection on Group Processes and Product Notebook**

> The group reflection report addresses how the group functioned and evaluates the final product notebook.

**Link:** [Group Reflection Report wiki](https://github.sydney.edu.au/rpet2272/2025-DATA3406-CC04-Group02/wiki/%5B-7-%5D-Group-Reflection-On-Group-Processes-and-Product-Notebook)

**This reflection includes:**

- Planning effectiveness
- Back-up behaviour
- Adaptation to feedback and changing circumstances
- Mutual performance monitoring
- Closed-loop communication supported by minutes and Issues
- Individual team reflections

It also critiques the Product Notebook in terms of:

- Literate programming clarity
- Quality and validity of results
- Understandability, supported by think-aloud observations

---

## [ 5 ] ❖ **Product Notebook Code**

> The Product Notebook contains the final, polished analysis and results.

**Link:** [Product Notebook Commit](https://github.sydney.edu.au/rpet2272/2025-DATA3406-CC04-Group02/blob/afc0a1e6ed8d75e5e3e8d26d0500913d97caf9bc/A2.ipynb)

---

## [ 6 ] ❖ **Product Notebook Results and Answering the Driving Question**

**This section summarises:**

- Data cleaning and adherence filtering procedures.
- Descriptive and comparative analysis methods used.
- Interpretation of findings through tables, figures, and commentary.
- Final conclusion addressing the driving question.

The full reasoning and final answer are presented in the Product Notebook.

### Data pipeline

![Flowchart](https://github.sydney.edu.au/rpet2272/2025-DATA3406-CC04-Group02/blob/main/Supporting-files/Data-pipeline.png)

**Raw data to clean data**

The pipeline begins with ingestion of raw wearable fitness tracker data from three sources; daily, hourly, and minute-level step count files. Data cleaning is performed to standardise date and time formats across files and check for missing or inconsistent values and participant IDs. Aggregation and reconciliation processes ensure that step counts summarized at each time level match across files. After assessment, only the hourly dataset is retained for further analysis due to better consistency, granularity, and ability to capture relationships between sleep-wake patterns and activity.

**Descriptive analytics and final presentations**

The hourly data is then used to perform aggregate calculations based on our driving problem of sleep/wake patterns affecting step count. Sleep patterns are defined prior to analysis and  4 key sleep related factors are notably analysed. Visualisations using accessible colour friendly palettes with labelled axes and legends are then plotted for audience and stakeholder understanding. This was further analysed in congregation with the aggregate summaries and a conclusion based on the statistical approach and presented with findings.

### Analysis 

**Adherence**

Valid days are defined as having 24 hourly records, with participants having fewer than 21 days of valid data excluded to balance data completeness against sample size. Days not meeting validity are grouped for visualisation as follows:
- Incomplete: days with less than 24 hourly records, indicating the fitbit tracker did not capture the entire day worth of data.
- Non-wear: days with 24 hourly records but 0 steps, showing that the tracker was active but no step count was recorded, possibly due to device non-use.
- Drop-outs: tracker is not active and did not feedback any steps even 0.

A bar chart summarizes the distribution of valid, incomplete, non-wear, and drop-out days, highlighting adherence patterns and data gaps.

An initial analysis found that although step counts match between minutes and hours files, there are notable mismatches (average difference 111 steps, standard deviation 880, and maximum 12,015) when comparing hours to daily totals, suggesting measurement or aggregation error. This finding justifies basing all subsequent analyses solely on the hourly dataset to maximize reliability and reproducibility.


**Approach**

Descriptive statistics, correlations, and regression analyses were utilised to examine the effect of four key sleep-related factors on daily activity levels:
- Sleep duration
- Sleep and wake time
- Consistency of sleep-wake schedule
- Late-night activity

Sleep periods are operationally defined as ≥ 4 consecutive hours between 10 pm and 10 am with ≤ 50 steps per hour, following device limitations highlighted in prior work. This was to also ensure only sleep that was conducted during the night was captured as opposed to daytime naps. 


**Use of algebra, tables and graphics with appropriate significant figures**

Algebraic summaries (mean, SD, correlation coefficients) and graphical outputs with labelled axes/legends are combined to elucidate patterns of the 4 above mentioned factors.
- Scatter plots with regression lines (Sleep duration, Sleep and wake time)
- Bar charts with error bar (Consistency of sleep-wake schedule)
- Combined bar chart with linked linear graph (Late night activity)

Significant figures were generally kept to integers as there are no half steps and sleep/wake hours are defined by the starting 24 hour period.

Overall, defining sleep periods kept graphing and algebraic summaries produced in accordance to common understanding of sleep schedule and to find correlation with other factors.

**All figures**

The below bar chart is part of the EDA demonstrating total number of days of data per participant and then segregating based on our definitions of valid vs invalid data. According to this we complete our final data cleaning.

![Cleaning](https://github.sydney.edu.au/rpet2272/2025-DATA3406-CC04-Group02/blob/main/Supporting-files/EDA-viz.png)
<br>

Figure 2 is a regression showing a slight downward trend between the average sleep duration and the average daily steps. 

![Sleep-duration](https://github.sydney.edu.au/rpet2272/2025-DATA3406-CC04-Group02/blob/main/Supporting-files/Duration.png)
<br>

Figure 3a and 3b both demonstrate regression plots for wake and sleep times respectively vs the average daily steps taken by all participants. Neither show strong correlations.

![Sleep/wake times](https://github.sydney.edu.au/rpet2272/2025-DATA3406-CC04-Group02/blob/main/Supporting-files/Sleep%3Awake.png)
<br>

Figure 4 shows a bar chart with each bar having participants categorised in 3 types of daily sleep consistencies vs the average daily steps to analyse the relationship between the two. While there is a relationship with higher sleep consistency showing higher activity levels, the variability between the averages also seems to be high.

![Sleep consistency](https://github.sydney.edu.au/rpet2272/2025-DATA3406-CC04-Group02/blob/main/Supporting-files/Sleep-consistency.png)
<br>

Figure 5 shows a 2 sided plot with a linked bar chart and line graph, comparing average late night activity with average daily steps per participant. There is no clear correlation between the two.

![Late night activity](https://github.sydney.edu.au/rpet2272/2025-DATA3406-CC04-Group02/blob/main/Supporting-files/Late-night.png)

**Results Explanation & Commentary**

The analysis found only weak and variable associations between sleep duration, sleep-wake times, and daily step counts. Longer sleep was linked to slightly lower activity, but not enough to imply causation. Earlier and more consistent sleep-wake schedules showed minor trends toward higher step counts but were confounded by individual variability and sample limitations. Critically, late-night activity did not meaningfully predict next-day steps.

**Final Statement on the Driving Question**

Variation in sleep timing alone does not strongly predict daily activity levels. Maintaining a regular and consistent sleep routine appears more supportive of sustained movement, offering a partial answer to the question. These findings suggest guidance on lifestyle adjustments should focus more on consistency rather than specific sleep-wake times or restricting late-night activity.

---
