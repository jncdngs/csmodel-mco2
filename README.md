# To What Extent Do Socioeconomic Background, Academic Stress, and Social Media Consumption Interactively Predict the Prevalence and Severity of Anxiety and Depression Among Adolescents?

## Dataset Instructions

1. Download the 2024 SAS Topical Data file from the [National Survey of Children's Health (NSCH) Datasets](https://www2.census.gov/programs-surveys/nsch/datasets/2024/nsch_2024_topical_SAS.zip).

2. Extract the file and move the dataset (`nsch_2024e_topical.sas7bdat`) to the same root directory as the notebook (`[GROUP_9]_CSMODEL_MCO2.ipynb`).

3. Ensure the dataset has the filename `nsch_2024e_topical.sas7bdat` for the notebook to run correctly.

## Notebook Word Counter Usage

To count the words in the notebook's markdown cells, run the included script in your terminal:

### Basic usage

```bash
python count_notebook_words.py [GROUP_9]_CSMODEL_MCO2.ipynb
```

### View a detailed per-cell breakdown

```bash
python count_notebook_words.py [GROUP_9]_CSMODEL_MCO2.ipynb --verbose
```

### Count multiple notebooks at once

```bash
python count_notebook_words.py notebook1.ipynb notebook2.ipynb
```
