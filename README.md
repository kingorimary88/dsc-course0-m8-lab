# Jet Airline Safety Analysis
By Mary King'ori ,Moringa School(Summative lab)
## 1. Project Overview
This project analyzes historical aviation accident data to investigate aircraft safety performance among professionally manufactured airplanes.

The analysis focuses on identifying aircraft manufacturers (Makes) and specific aircraft models that demonstrate relatively low rates of aircraft destruction and fatal or serious passenger injuries.

The findings are intended to support an airline or aircraft insurance company in identifying aircraft manufacturers and models with promising safety records.

## 2. Business Problem

An airline and aircraft insurance company wants to understand which aircraft manufacturers and models demonstrate better safety outcomes in the event of an accident.

The analysis seeks to answer the following questions:

- Which aircraft manufacturers have better safety records?
- Which specific aircraft models have lower passenger injury fractions?
- Do small or large aircraft demonstrate better safety outcomes?
- How does aircraft destruction vary across manufacturers and models?
- How do weather conditions and the number of engines relate to accident severity?

## 3. Dataset

The analysis uses aviation accident records covering the period 1948–2023.(`data/AviationData.csv`) [`Aviation_Accidents_Cleaning.ipynb`](Aviation_Accidents_Cleaning.ipynb):(88889rows, 31columns)

For this project, the data was filtered to include accidents from 1983 onwards, based on the client's assumption of a maximum aircraft lifetime of 40 years.

The analysis focuses on:
- Professionally manufactured airplanes.
- Accident records rather than incidents.
- Small and large aircraft, classified using a 20-occupant threshold.

### Key Variables

| Variable | Description |
|---|---|
| Make | Aircraft manufacturer |
| Model | Aircraft model |
| Event.Date | Date of accident |
| Aircraft.damage | Extent of aircraft damage |
| Total.Fatal.Injuries | Number of fatal injuries |
| Total.Serious.Injuries | Number of serious injuries |
| Total.Uninjured | Number of uninjured occupants |
| Weather.Condition | Weather during the accident |
| Number.of.Engines | Number of aircraft engines |

## 4. Tools and Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook

## 5. Data Cleaning and Preparation
Notebook:  [`Aviation_Accidents_Cleaning.ipynb`](Aviation_Accidents_Cleaning.ipynb)
The following data preparation activities were performed:

- Converted accident dates into datetime format.
- Filtered accident records from 1983 onwards.
- Removed amateur-built aircraft.
- Retained airplane categories.
- Standardized aircraft manufacturer and model names.
- Cleaned aircraft damage categories.
- Handled missing injury information.
- Constructed passenger injury and aircraft destruction metrics.
- Classified aircraft into small and large categories.

## 6. Feature Engineering

Two main safety metrics were constructed.

### Fatal/Serious Injury Fraction

Calculated as:

Fatal/Serious Injury Fraction = (Fatal Injuries + Serious Injuries) / Total Occupants

This measures the proportion of occupants who sustained fatal or serious injuries during an accident.

### Aircraft Destruction Fraction

Calculated as the proportion of recorded aircraft accidents in which the aircraft was destroyed.

These metrics were used to compare aircraft manufacturers and models.

## 7. Exploratory Data Analysis

The analysis includes:
## Exploratory Data Analysis

### 1. Aircraft Manufacturer Comparison

This visualization compares the mean fatal/serious injury fractions
for small and large aircraft manufacturers.

![Manufacturer Comparison](images/manufacturer_comparison.png)

### 2. Injury Distribution

The following violinplot illustrates the distribution of
fatal/serious injury fractions among small aircraft manufacturers.

![Injury Distribution](images/injury_distribution.png)

### 3. Aircraft Destruction Rates

![Aircraft Destruction](images/aircraft_destruction.png)

### 4. Weather Conditions

![Weather Analysis](images/weather_analysis.png)

### 5. Number of Engines

![Engine Analysis](images/engine_analysis.png)

Their relationships with passenger injuries and aircraft destruction were explored using summary statistics and visualizations.

## 9. Recommendations
Small aircraft: The client should prioritise manufacturers appearing among the 10 small-aircraft makes with the lowest mean fatal/serious injury fractions.

Large aircraft: The client should consider manufacturers among the 15 large-aircraft makes with the lowest mean fatal/serious injury fractions. Manufacturers with both low injury and destruction fractions should receive greater consideration.

The client should prioritise models with relatively low fatal/serious injury fractions and low destruction fractions.

Models with consistently favourable results and sufficient accident observations should be considered more reliable candidates than models with very small samples.

The client should avoid selecting aircraft models based on injury fractions alone. Destruction fractions should also inform the final decision.
- Weather conditions: The client should strengthen weather assessment, instrument-flight training and operational safety procedures.
- Number of engines: The client should use your comparison of engine numbers to identify differences in accident outcomes and investigate possible safety implications.
- Maintenance and training: Regular aircraft inspections, pilot training and proper pre-flight assessments should be encouraged to reduce accident consequences.


## 10. Project Structure
dsc-course0-m8-lab/
│
├── .gitignore
├── README.md
│
├── Aviation_Accidents_Cleaning.ipynb
├── Aviation_Accidents_Data_Analysis.ipynb
│
├── data/
│   └── Aviation_Cleaned.csv
│
└── images/
    ├── aircraft_comparison.png
    ├── injury_fraction.png
    └── destruction_fraction.png

## 12. Limitations

- The analysis is based on recorded aviation accidents rather than total flight hours or departures.
- The maximum observed occupant count is used as an approximation of aircraft seating capacity.
- Missing injury information may affect calculated injury fractions.
- Accident sample sizes differ across aircraft manufacturers and models.
- Observed relationships do not establish causation.

## 13. Conclusion

This project uses exploratory data analysis and statistical summaries to investigate aircraft accident outcomes, passenger injury severity and aircraft destruction.

The findings provide insights into differences between aircraft manufacturers, models and operating conditions. They can help identify promising candidates for further aircraft safety and insurance risk assessment.


