**INTRODUCTION (RESEARCH OVERVIEW AND MOTIVATION)**

This project focuses on breast cancer in women and explores differences in its presentation and outcomes across countries with varying levels of healthcare resources.


I am particularly interested in the contrast between high-income countries and countries like Nigeria, where access to advanced diagnostic equipment, screening and specialised treatment can be limited. I want to investigate whether these differences are reflected in breast cancer trends and patient outcomes.

Using available datasets from different geographical settings, this project will examine breast cancer patterns over time, focusing on age distribution, tumour size and characteristics, year of diagnosis, cancer stage, diagnostic methods and mortality where data are available. Ultimately, I hope to better understand the disparities in breast cancer presentation and outcomes and the challenges faced by patients in resource-limited healthcare settings.

**DATASET DESCRIPTION**

Dataset 1: Breast Cancer Dataset – Ljubljana, Slovenia (URL: https://archive.ics.uci.edu/dataset/14/breast%2Bcancer)

Source:	University Medical Centre, Institute of Oncology,Ljubljana, Slovenia
Original contributors:	Matjaž Zwitter and Milan Soklič
Repository contributors: Ming Tan and Jeff Schlimmer
Repository:	UCI Machine Learning Repository
Date of upload: 11 July 1988

The dataset represents clinical breast cancer information whose original purpose was to support the study of patterns associated with breast cancer recurrence.

The variables recorded in the dataset are:

-age
-menopause
-tumor-size	
-inv-nodes
-node-caps	
-deg-malig	
-breast
-breast-quad
-irradiat


Dataset 2: Breast Cancer Prediction – University of Calabar Teaching Hospital, Nigeria (URL: https://www.kaggle.com/datasets/fatemehmehrparvar/breast-cancer-prediction)
Source: Kaggle
Kaggle publisher: Fatemeh Mehrparvar
Dataset name: Breast Cancer Prediction
Period of collection: January 2019 – August 2021
The variables recorded in the dataset from the hospital are:
- Age
- Tumour size
- Lymph node involvement
- Metastasis
- Menopausal status
- Personal history of cancer
- Family history of cancer

Dataset 3: Breast Cancer (URL: https://www.kaggle.com/datasets/reihanenamdari/breast-cancer)
Source: Kaggle
Kaggle publisher: Reihaneh Namdari
Dataset compiler: Jing Teng, who deposited the SEER Breast Cancer Data on IEEE DataPort in 2019
Original data source: United States National Cancer Institute – Surveillance, Epidemiology, and End Results (SEER) Programme
Population:	Female patients diagnosed with infiltrating ductal and lobular carcinoma
Period of collection: 2006–2010

The original SEER Programme was established to collect and maintain information on cancer incidence, patient demographics, tumour characteristics, treatment and survival in the United States.The purpose of the particular dataset was to provide clinical and demographic information about women diagnosed with breast cancer, allowing researchers to investigate tumour characteristics and patient prognosis.The dataset contains records for women diagnosed with infiltrating ductal and lobular carcinoma, identified using histology code 8522/3.

Each observation represents an individual female patient diagnosed with the specified breast cancer histology. The variables recorded in the dataset from the hospital are:

- Age (Patient's age at diagnosis)
- Race
- Marital status (at diagnosis)
- T stage (extent or size of the primary tumour)
- N stage (extent of regional lymph node involvement)
- 6th stage (breast cancer stage according to the sixth-edition staging system)
- Differentiation (degree of tumour differentiation)
- Grade (histological grade of the tumour)
- A stage (regional/distant disease extent classification in the dataset)
- Tumour size
- Estrogen status, ER (whether tumour cells express estrogen receptors)
- Progesterone status, PR (whether tumour cells express progesterone receptors)
- Regional nodes examined
- Regional nodes positive
- Survival months
- Status	(Patient's recorded vital status (Alive or Dead))

Dataset 4: Rotterdam Breast Cancer Dataset – Netherlands (URL: https://github.com/lightbluetitan/oncodatasets/blob/main/data/BRCA2BreastCancer_df.rda)

- Original source: Rotterdam Tumour Bank
- Repository:	R survival and AF packages
- Data period	1978–1993
- Research reference:	Royston and Altman (2013)


The dataset was used in research by Patrick Royston and Douglas Altman on the external validation of prognostic models. It contains clinical information from women who underwent breast cancer surgery and were subsequently followed for outcomes such as relapse, metastasis and death.

For this project, I chose rott2 (BRCA2) dataset that contains 18 variables and includes additional metastasis-related information.

The variables recorded in the rott2 dataset are:

- Survival months
- pid	Patient identification number
- year	Year of breast surgery
- Relapse-free interval, in months
- rfi	Relapse indicator
- m	Metastasis-free follow-up information
- mfi	Metastasis status
- os	Overall survival
- osi	Overall survival indicator
- age	Age at surgery
- meno	Menopausal status
- size	Tumour size
- grade	Tumour differentiation grade
- pr	Progesterone receptor level
- er	Oestrogen receptor level
- nodes	Number of positive lymph nodes
- hormon	Hormonal treatment
- chemo	Chemotherapy received	

**FILTERED VARIABLES USED IN CONDUCTING ANALYSIS**

Calabar:	Age, menopause, tumour size, involved nodes, metastasis, breast quadrant, diagnosis result, year
Rotterdam:	Age, menopause, tumour size, grade, lymph nodes, recurrence, metastasis and survival-related variables
Ljubljana:	Age group, menopause, tumour-size interval, involved nodes, malignancy grade, recurrence and irradiation
SEER:	Age, tumour size, race and cancer stage 

**DATA CLEANING AND PREPROCESSING**
- **Variable selection:** kept the relevant columns from the Ljubljana, Calabar and SEER datasets.
- **Missing values:** treated `?` (Ljubljana) and `#` (Calabar) as missing. Records missing a variable needed for an analysis were excluded from it.
- **Duplicates:** checked but retained, as matching values do not show that two records are the same patient.
- **Case selection:** Calabar was restricted to malignant cases (93 of 213).
- **Tumour size:** harmonised to Small (≤2 cm), Intermediate (>2–5 cm) and Large (>5 cm). Ljubljana intervals were classified by midpoint; SEER (mm) and Calabar (cm) units were converted.
- **Age:** grouped into 10-year bands.
- **Menopausal status:** recoded to premenopausal or postmenopausal.

**DATA ANALYSIS**
- Involved lymph nodes (Ljubljana, Calabar)
- Tumour size by age group and breast side (Ljubljana, Calabar)
- Age and tumour size distributions (Ljubljana, Calabar, SEER)
- Tumour size by menopausal status (Rotterdam, Calabar, Ljubljana)

**STATISTICAL METHODS**
- Descriptive analysis using frequencies, percentages and cross-tabulations.
- Percentages calculated within each dataset or subgroup.
- Visualised with bar charts, stacked bar charts and heatmaps.
- No inferential tests were performed, so differences are descriptive only.

**LIMITATIONS**
The dataset studied is limited to draw a more medical and scientifically established conclusion. The dataset from Nigeria is little compared to the ones from the other regions. This introduced a limited comparison in terms of data resources. Other factors that describe the tumour like the tumour stages, A stage, N stage, hormonal status were absent from three of the datasets used and were not incorporated int he study to draw a more acceptable conclusion on this cancer research.