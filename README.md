
# Alcohol-Related A&E Attendance Analytics

## Introduction: Alcohol Poisoning and Its Public Health Implications

Alcohol poisoning is a potentially life-threatening condition caused by consuming excessive amounts of alcohol over a short period. It can impair vital functions such as breathing, heart rate and consciousness, and may require urgent medical intervention.

Beyond acute alcohol poisoning, harmful alcohol consumption is a significant public health concern. It is associated with injuries, accidents, violence, liver disease, cardiovascular conditions and other alcohol-related health complications. These consequences can place considerable pressure on emergency healthcare services and contribute to wider health and social inequalities.

Accident and Emergency (A&E) departments play an important role in responding to the immediate health consequences of harmful alcohol consumption. Understanding patterns in alcohol-related A&E attendance can help healthcare organisations identify periods of increased demand, consider service capacity and inform discussions about prevention and resource planning.

From a public health perspective, analysing attendance patterns can also help identify when healthcare services may experience greater pressure and where further investigation or targeted prevention initiatives may be beneficial.


## Project Overview

This project analyses alcohol-related Accident and Emergency (A&E) attendance patterns using Microsoft Excel.

The analysis explores variations in attendance across weekdays, months and selected dates to identify patterns that may have implications for emergency healthcare service demand.

Using Power Query, Power Pivot, DAX and Excel dashboard tools, I prepared and analysed the dataset and developed an interactive dashboard to communicate key findings.

The project aims to demonstrate how healthcare data can be transformed into meaningful insights to support evidence-informed service planning and resource allocation.

## Business Questions

1. Which days of the week record the highest average alcohol-related A&E attendance?
2. How does attendance vary across the months?
3. Which selected dates recorded the highest and lowest attendance?
4. How does average weekend attendance compare with weekday attendance?
5. How can these patterns inform service planning?


## Project Dashboard

![Alcohol-Related A&E Attendance Dashboard](dashboard/alcohol-attendance-dashboard.png)


## Tools and Techniques

- **Microsoft Excel:** Data analysis and dashboard development.
- **Power Query:** Data preparation, cleaning and validation.
- **Power Pivot:** Data modelling, relationships and DAX measures.
- **DAX:** Calculation of attendance metrics and comparative indicators.
- **Excel PivotTables and PivotCharts:** Interactive analysis and visualisation.
- **Excel slicers:** Interactive filtering of dashboard results.

## Analytical Approach

<img width="564" height="1976" alt="image" src="https://github.com/user-attachments/assets/8b73c605-657a-4015-a450-bf6242673984" />

The project followed an end-to-end analytical workflow:

1. Business understanding and definition of analytical questions.
2. Data understanding and exploration.
3. Data preparation and validation using Power Query.
4. Data modelling using Power Pivot.
5. Creation of relationships between fact and dimension tables.
6. Development of DAX measures.
7. Analysis of weekday, monthly and selected-date attendance patterns.
8. Dashboard development and presentation of findings.
9. Formulation of recommendations and documentation of limitations.

## Key Findings

- Sunday had the highest average weekday attendance at **388.10**.
- Saturday followed at **385.85**.
- Tuesday had the lowest average weekday attendance at **268.09**.
- Average weekend attendance was **38.67% higher** than average weekday attendance.
- October had the highest monthly average at **340.20**, while November had the lowest at **261.57**.
- Total attendance across the 11 selected dates was **3,629**.
- 7 July 2018 recorded the highest selected-date attendance at **711**.

## Business Recommendations

- Review weekend staffing and resource allocation in light of higher average attendance.
- Investigate monthly variations to understand potential operational and seasonal influences.
- Examine unusually high-attendance dates to identify possible service pressures.
- Monitor attendance alongside waiting times, workforce capacity and patient outcomes.


## Skills Demonstrated

**Data Preparation and Quality**
- Data cleaning and transformation using Power Query.
- Data type validation and data quality checks.
- Preparation of analysis-ready tables.

**Data Modelling and Analysis**
- Data modelling using Power Pivot.
- Fact and dimension table organisation.
- Relationships between analytical tables.
- DAX measures and aggregation calculations.
- Comparative analysis of weekday, weekend and monthly attendance.

**Data Visualisation and Reporting**
- Excel PivotTables and PivotCharts.
- Interactive dashboard development.
- KPI reporting and slicer-based filtering.
- Communication of findings and recommendations.

**Healthcare and Public Health Analytics**
- Interpretation of alcohol-related A&E attendance patterns.
- Understanding of emergency healthcare demand.
- Identification of potential service-planning implications.
- Consideration of data governance and analytical limitations.


## Business Value

The analysis demonstrates how routinely collected healthcare attendance data can be transformed into actionable information.

The dashboard provides a practical way to explore attendance patterns, identify periods of higher demand and support evidence-informed discussions about A&E service capacity and resource planning.


## Limitations and Governance

This is a descriptive analysis. It identifies attendance patterns but does not establish their causes.

The selected-date total represents only the 11 dates included in that analysis, not the entire reporting period. Further investigation using additional operational and clinical data would be needed to support wider conclusions.

## Repository Structure

```text
Alcohol-Related-AE-Attendance-Analytics/
│
├── data/
│   ├── README.md
│   └── Alcohol_Attendance_data.xlsx
│
├── dashboard/
│   ├── README.md
│   └── alcohol-attendance-dashboard.png
│
├── docs/
│   ├── analytical-methodology.md
│   └── findings-and-recommendations.md
│
├── Alcohol-Related-AE-Attendance-Analysis.xlsx
│
└── README.md
```

## Project Documentation

- [Analytical Methodology](docs/analytical-methodology.md)
- [Findings and Recommendations](docs/findings-and-recommendations.md)
- [Dataset](data/)
- [Dashboard Screenshot](dashboard/alcohol-attendance-dashboard.png)
- [Download Excel Workbook](Alcohol-Related-AE-Attendance-Analysis.xlsx)

## Stakeholders

The analysis is relevant to the following healthcare stakeholders:

- **A&E Service Managers:** To understand attendance patterns and support operational planning.
- **Emergency Department Clinical Leads:** To inform discussions about service pressures and patient care.
- **Hospital Operations Managers:** To support workforce and resource allocation decisions.
- **Public Health Teams:** To help identify attendance patterns that may inform alcohol-harm prevention and wider public health discussions.
- **Healthcare Commissioners and Service Planners:** To support evidence-informed service planning and review of local healthcare demand.

These are the intended users of the analysis; the project does not claim that these stakeholders were directly consulted.

## Data Governance

The analysis should be interpreted and shared in accordance with applicable  information governance principles and UK data protection requirements.

- Use data only for its intended analytical purpose.
- Maintain data accuracy, consistency and appropriate documentation.
- Avoid including patient-identifiable or confidential information in published project files.
- Ensure that findings are presented accurately, with limitations clearly stated.
- Do not use descriptive attendance patterns alone to make clinical decisions or draw causal conclusions.

The published project focuses on aggregated attendance information and analytical outputs.

## Conclusion

This project demonstrates an end-to-end healthcare data analytics workflow, from data preparation and modelling to exploratory analysis, interactive dashboard development and communication of findings.

By examining alcohol-related A&E attendance across weekdays, months and selected dates, the project identifies patterns that may help healthcare stakeholders understand variations in emergency service demand.

It also demonstrates the application of Microsoft Excel's analytical capabilities to transform healthcare data into meaningful information that can support evidence-informed operational planning and public health discussions.

The project highlights the importance of combining technical data skills, healthcare understanding and responsible interpretation when delivering value through healthcare analytics.

