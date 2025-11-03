## Assessing the Impact of Urban Air Pollution on Brain and Lung Tumour Incidence Across Major UK Cities(Ongoing project)
### Abstract
In this project, I will analyse air pollution and weather data across major UK cities to identify correlations with health outcomes, including cardiovascular diseases and the incidence of lung and brain cancers. The study applies machine learning and data science methods to extract insights from large-scale environmental and electronic health record (EHR) datasets, supporting research and public health planning. Urban air pollution remains one of the most pressing environmental health challenges, with numerous studies linking chronic exposure to airborne pollutants to respiratory and neurological diseases. This research investigates the relationship between air quality levels and disease incidence across major UK cities. Real-time and historical air pollution data retrieved from the OpenWeather API are integrated with epidemiological datasets on cancer and cardiovascular disease incidence to explore potential correlations between pollutant concentrations such as PM2.5, NO₂, and O₃ and health outcomes.

An interactive API-based tool is developed to visualise and compare air quality indicators across cities. The findings from this project aim to inform public health strategies and support evidence-based policy interventions to reduce the burden of air pollution–related diseases in the UK.

### Introduction
Air pollution is a complex and multifactorial issue that affects millions of people worldwide. In urban environments, pollutant concentrations particularly fine particulate matter (PM2.5) and nitrogen dioxide (NO₂) often exceed the recommended thresholds established by the World Health Organization (WHO). Long-term exposure to these pollutants has been strongly associated with respiratory diseases, cardiovascular disorders, and, more recently, neurological conditions including brain cancer.

The United Kingdom’s major cities such as London, Glasgow, Birmingham, and Manchester are characterised by dense traffic, industrial activity, and high population density, making them important sites for assessing the health impacts of air quality. This project leverages modern data science and machine learning techniques to integrate air quality monitoring data with epidemiological datasets, enabling analysis of trends and the identification of potential relationships between environmental exposure and the incidence of cardiovascular, lung, and brain cancers.

  ![Image](https://github.com/user-attachments/assets/e9362fbb-10b4-4ca2-a1ca-bcc869f4cbd2)  
  #### Brain and Lung Cancer MRI Image

### Problem Statement
Despite increasing awareness of the health risks associated with poor air quality, the direct relationship between specific air pollutants and the incidence of cardiovascular, lung, and brain cancers remains underexplored within the UK context. Although datasets on air pollution and health outcomes are available independently, there is a lack of integrated analytical frameworks that allow dynamic and comparative assessments across multiple urban areas.

#### This project seeks to address this gap by developing a data-driven framework that:
Collects and analyses real-time and historical air pollution data via APIs (e.g., OpenWeather).
Integrates environmental data with public health and epidemiological records.
Applies statistical and machine learning models to investigate potential correlations between pollutant exposure and disease incidence.


### Importance of the Project
Understanding how air pollution affects the risk of serious diseases such as lung and brain cancers and cardiovascular conditions is crucial for research, policy-making, and public health planning. This project contributes to:

Public Health Research: Identifying environmental risk factors linked to cancer and cardiovascular diseases.
Urban Planning and Policy: Providing evidence to support air quality interventions in major cities.
Technological Innovation: Demonstrating how machine learning and API-based data integration can advance environmental health research.
Awareness and Education: Enabling citizens and policymakers to visualise real-time pollution data meaningfully and take informed action.

### Project Objectives
Data Collection: Gather real-time and historical air pollution data for major UK cities via OpenWeather and other APIs.
Data Integration: Combine environmental data with public health datasets, including cancer incidence rates.
Exploratory Analysis: Identify temporal and spatial trends in air quality metrics.
Machine Learning Modelling: Develop predictive and correlational models linking pollutant exposure to disease incidence.
Visualisation & Reporting: Create interactive dashboards and visual outputs to effectively communicate findings.

### Project Plan / Methodology
#### Phase 1 – Data Acquisition:
Collect air quality data (PM2.5, PM10, NO₂, O₃, CO) via OpenWeather API for selected UK cities.
Obtain disease incidence data from NHS or other UK public health datasets.

![Image](https://github.com/user-attachments/assets/3853be26-8101-4b44-9da0-8951b836e598)
![Image](https://github.com/user-attachments/assets/673686c8-9cc8-4f2a-8fd3-26ba7cdc2d10)

#### Phase 2 – Data Cleaning & Preprocessing:
Handle missing values, align temporal granularity, and normalise units.
Merge environmental and health datasets for comprehensive analysis.

#### Phase 3 – Analysis & Modelling:
Conduct exploratory data analysis (EDA) using Python (Pandas, Matplotlib, Seaborn).
Apply machine learning and regression models (e.g., Prophet for forecasting, correlation analysis, linear regression).

![Image](https://github.com/user-attachments/assets/aabf87fe-d2de-44af-a50a-ffbfc2e3ab6c)
![Image](https://github.com/user-attachments/assets/0c1a5a15-6bf8-4848-9b9a-76739b1ae387)

#### Phase 4 – Visualisation & Evaluation:
Develop interactive dashboards with Plotly, Dash, or Streamlit.
Interpret model results, highlight limitations, and account for potential confounders.

#### Phase 5 – Reporting:
Document findings, discuss public health implications, and propose recommendations for policy or further research.

### Expected Outcomes
An interactive tool to monitor and compare air pollution levels across UK cities.
Analytical insights into correlations between air quality indicators and disease incidence.
A reproducible data science pipeline to support ongoing public health research and policy-making.
