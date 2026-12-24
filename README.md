# ICE Arrest and Detention Analysis — Los Angeles (2022–2026)

**UCLA DGT HUM 101 | NSDC Open Project, Group C4 | Fall 2026**  
**Hyeonjae Park — Data Specialist & Data Visualization Specialist**

A collaborative research project examining ICE arrest and detention records in the Los Angeles Area of Responsibility (AOR) from October 2022 to August 2026. This portfolio documents my Python data preparation, data quality checks, and Tableau visualizations comparing citizenship groups.

[Data cleaning notebook](ICE_data.ipynb) · [Tableau workbook](tableau/ICE_Detention_Analysis.twbx) · [Methodology](reports/03_Methodology.pdf) · [Full findings](reports/06_Findings.pdf)

## Project at a Glance

| Metric | Result |
|---|---:|
| Original arrest records | 886,369 |
| Original variables | 96 |
| Los Angeles arrest records | 37,811 |
| Final variables | 97 |
| Missing detention lengths | 12,082 (31.95%) |
| Exact duplicate rows in final dataset | 0 |
| Negative detention lengths | 0 |

## My Contributions

- Used Python and Pandas to inspect, filter, clean, and validate the dataset.
- Extracted Los Angeles AOR records from the original nationwide dataset.
- Created a citizenship-group variable using a project-specific list of 25 Latin American and Caribbean countries.
- Assessed missing values, duplicate records, and invalid detention lengths before exporting the analysis-ready dataset.
- Created Tableau histograms comparing detention lengths and geographic maps of initial detention locations by citizenship group.
- Contributed to the project's data and methodology documentation.

## Research Questions

- How do recorded detention lengths differ between Latin American and non-Latin American nationals?
- How do ICE arrest classifications differ between the two citizenship groups?
- What differences are visible in the geographic distribution of initial detention locations?

## Dataset and Methodology

**Source:** [Deportation Data Project — Arrests Joined with Detention Stays](https://app.deportationdata.org/?agency=ice&dataset=joined-arrests-detention-stays&tab=explore)

Each row represents an arrest episode, not necessarily a unique individual. The Los Angeles AOR covers a broader area than the city of Los Angeles.

**Tools:** Python, Pandas, Jupyter Notebook, Tableau

### Data Cleaning Workflow

1. Loaded the original CSV and inspected its dimensions, data types, and missing values.
2. Filtered records using `apprehension_aor == "Los Angeles Area of Responsibility"`.
3. Used `citizenship_country` to construct the `latin_american` variable.
4. Assigned missing citizenship values and records labeled UNKNOWN or STATELESS to the Unknown group.
5. Validated the processed dataset for missing detention lengths, exact duplicates, and negative values.
6. Exported the cleaned data as a UTF-8 CSV for Tableau.

Missing detention lengths were retained rather than replaced with zeros, because an unrecorded duration does not indicate a zero-day detention.

### Citizenship Classification

| Group | Records | Share of Los Angeles records |
|---|---:|---:|
| Latin American | 33,334 | 88.16% |
| Non-Latin American | 4,421 | 11.69% |
| Unknown | 56 | 0.15% |
| **Total** | **37,811** | **100.00%** |

The Latin American group includes 25 Latin American and Caribbean countries represented in the dataset. This is an operational definition for the project, not a universal geographic or cultural classification. The exact list appears in the [notebook](ICE_data.ipynb).

## Data Visualizations and Findings

### 1. Arrest Classification by Citizenship Group

![Grouped bar chart of ICE arrest classifications by citizenship group](visualizations/Arrest%20Classification.png)

Within each citizenship group, the chart compares the proportion of records in each ICE arrest classification. The share classified as Convicted was higher among Latin American records (44.61% versus 36.39%), while the share classified as Pending Charges was lower (9.80% versus 16.17%). These are administrative labels in the dataset, not independent determinations of criminal history.

### 2. Distribution of Detention Length

![Histograms comparing recorded detention lengths by citizenship group](visualizations/Detention%20Length.png)

The displayed detention length distribution is more concentrated in the first 20-day interval for Latin American records. Non-Latin American records have a more dispersed distribution across the displayed intervals. Equal-width 20-day bins and a shared percentage scale support comparison between groups.

### 3. Initial Detention Locations

![Side-by-side maps of initial detention facility states](visualizations/Initial%20Detention%20Locations.png)

California accounts for the largest displayed share of initial detention records in both groups (94.919% for Latin American and 98.635% for non-Latin American records). The Latin American group also appears across a wider range of displayed states.

The map shows the state of the initial recorded detention facility, not a transfer route. Displayed state percentages do not sum to 100%; records with missing or unmapped locations are not represented on the map.

## Limitations

- This is descriptive, observational analysis. Differences between groups do not establish causality or discriminatory intent.
- Approximately 32% of Los Angeles arrest records lack a recorded detention length, including records without a linked detention stay.
- The detention histogram displays intervals from 0 to under 220 days; its percentages should be interpreted using the worksheet's filter and denominator, rather than generalized to all arrest records.
- Citizenship grouping combines heterogeneous countries, and ICE administrative classifications may not fully capture individual circumstances.
- Arrest episodes should not be interpreted as counts of unique individuals.

## Reproducing the Data Cleaning

1. Obtain the matching historical version of the dataset from the Deportation Data Project.
2. Place `joined-arrests-detention-stays-latest.csv` alongside `ICE_data.ipynb`.
3. Install Pandas in your Python/Jupyter environment:

   ```bash
   pip install pandas notebook
   ```

4. Open [ICE_data.ipynb](ICE_data.ipynb) and run all cells from top to bottom. The notebook uses the CSV encoding of the project copy (`cp1252`); adjust it if your source uses a different encoding.
5. The notebook exports `ice_detention_cleaned.csv` for downstream analysis.

The standalone raw and cleaned CSV files are not included in this repository. The Tableau workbook may require reconnecting to its original data source. PNG exports are included for viewing without Tableau.

## Project Reports

The original collaborative website is archived as PDF reports so the research can be reviewed even if the course website becomes unavailable.

| Report | Contents |
|---|---|
| [Home](reports/01_Home.pdf) | Project overview |
| [Data Critique](reports/02_Data_Critique.pdf) | Dataset context and limitations |
| [Methodology](reports/03_Methodology.pdf) | Sources, Python processing, and Tableau workflow |
| [Sources](reports/04_Sources.pdf) | Bibliography and references |
| [Timeline](reports/05_Timeline.pdf) | Historical and policy context |
| [Findings](reports/06_Findings.pdf) | Collaborative research and interpretations |
| [About Us](reports/07_About_Us.pdf) | Team and individual roles |

## Acknowledgments

Completed as a collaborative UCLA Digital Humanities 101 project (NSDC Open Project, Group C4). This repository highlights Hyeonjae Park's individual data preparation and visualization contributions while crediting the original team project and the Deportation Data Project as the data provider.
