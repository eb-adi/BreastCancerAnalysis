**A COMPARATIVE BREAST CANCER STUDY THREE REGIONS (AFRICA, EORPE AND THE UNITED STATES)**

This project focuses on breast cancer in women and explores differences in its presentation and outcomes across countries with varying levels of healthcare resources.


I am particularly interested in the contrast between high-income countries and countries like Nigeria, where access to advanced diagnostic equipment, screening and specialised treatment can be limited. I want to investigate whether these differences are reflected in breast cancer trends and patient outcomes.

Using available datasets from different geographical settings, this project will examine breast cancer patterns over time, focusing on age distribution, tumour size and characteristics, year of diagnosis, cancer stage, diagnostic methods and mortality where data are available. Ultimately, I hope to better understand the disparities in breast cancer presentation and outcomes and the challenges faced by patients in resource-limited healthcare settings.


**GIT URL**: https://github.com/eb-adi/BreastCancerAnalysis

**INSTALLATION AND SETUP**

This project uses [uv](https://docs.astral.sh/uv/) for Python environment and dependency management.

Prerequisites

- Python 3.15 or later
- [uv](https://docs.astral.sh/uv/getting-started/installation/) package manager
- Git

1. Clone the repository

```bash
git clone https://github.com/eb-adi/BreastCancerAnalysis.git
cd BreastCancerAnalysis
```

2. Install dependencies

If uv is not already installed, follow the [official uv installation instructions](https://docs.astral.sh/uv/getting-started/installation/).

Install the project dependencies, including the development dependencies required for Jupyter:

```bash
uv sync --all-groups
```

This command creates a virtual environment and installs the dependencies specified in `pyproject.toml`, using `uv.lock` to maintain consistent package versions.

### 3. Run the notebooks

Launch Jupyter Notebook interface:

```bash
uv run jupyter notebook
```

Open the relevant notebooks in the `notebooks/` directory and execute the cells to reproduce the analysis.

**DATA ACQUISITION AND PREPARATION**

The project uses breast cancer datasets from Nigeria, Slovenia, the Netherlands and the United States.

**DATA ACQUISITION**

The original datasets were obtained from the following sources:

- **Slovenia (Ljubljana):** [UCI Machine Learning Repository](https://archive.ics.uci.edu/dataset/14/breast+cancer)
- **Nigeria (Calabar):** [Kaggle – Breast Cancer Prediction](https://www.kaggle.com/datasets/fatemehmehrparvar/breast-cancer-prediction)
- **United States (SEER):** [Kaggle – Breast Cancer Dataset](https://www.kaggle.com/datasets/reihanenamdari/breast-cancer)
- **Netherlands (Rotterdam):** Rotterdam breast cancer cohort, obtained through the R `AF` package.

**DATA PREPARATION**
The datasets were cleaned and prepared before analysis. The main preparation steps included:

- Selecting relevant clinical and demographic variables from each dataset.
- Handling missing values and inconsistent entries.
- Restricting the Calabar dataset to malignant breast cancer cases for the comparative cancer analysis.
- Standardising age groups and menopausal status where applicable.
- Converting tumour size measurements to a common unit where necessary and harmonising them into three categories:
  - Small (≤2 cm)
  - Intermediate (>2–5 cm)
  - Large (>5 cm)
- Retaining only the variables required for each specific analysis.

The filtered datasets used in the analysis are stored in the `Dataset/` directory. If these files are available in the cloned repository, no additional data download is required to run the analyses using those prepared datasets.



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

Dataset 4: Rotterdam Breast Cancer Dataset – Netherlands 
- Original source: Rotterdam Tumour Bank
- Repository:	R survival and AF packages
- Data period	1978–1993
- Research reference:	Royston and Altman (2013)

**Accessing the Rotterdam Breast Cancer Dataset Using R**

The Rotterdam breast cancer dataset (`rott2`) was obtained from the `AF` R package. The dataset was downloaded directly from the package's GitHub repository link above and exported as a CSV file for use in the Python analysis.

**1. Download the dataset**

```r
download.file(
  "https://raw.githubusercontent.com/cran/AF/master/data/rott2.rda",
  destfile = "rott2.rda",
  mode = "wb"
)
```

**2. Load the dataset into R**

```r
load("rott2.rda")
```

**3. Export the dataset to CSV**

```r
write.csv(
  rott2,
  "Rotterdam_Breast_Cancer.csv",
  row.names = FALSE
)
```

The resulting `Rotterdam_Breast_Cancer.csv` file can then be imported into Python using pandas:

```python
import pandas as pd

fds4 = pd.read_csv("Rotterdam_Breast_Cancer.csv")
```

**Source:** [AF R package – Rotterdam dataset](https://github.com/cran/AF)

The dataset was used in research by Patrick Royston and Douglas Altman on the external validation of prognostic models. It contains clinical information from women who underwent breast cancer surgery and were subsequently followed for outcomes such as relapse, metastasis and death.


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
- Calabar was restricted to malignant cases (93 records).
- Tumour sizes were harmonised into three categories.
- Ljubljana tumour-size intervals were classified using their midpoints.
- Menopause categories were standardised across the three datasets where available.
- Missing observations were excluded only from analyses requiring the affected variables.
  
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
