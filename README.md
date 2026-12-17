# UFO Sightings

This is the video for our presentation:
{{< video https://youtu.be/ZCX0VhpBjQ0 >}}

*Group 5: UFO Sightings in the United States: Exploring Geographic and Temporal Patterns*
Khue Le and Tala Khodre

**About This Project**

This repository contains our final group project for Introduction to Data Science (DS112) at Macalester College.

Our project explores patterns in reported Unidentified Flying Object (UFO) sightings across the United States. We are interested in understanding how sightings vary across geographic locations, time periods, and reported UFO characteristics.

Using R and Quarto, we analyze UFO sighting records and create visualizations to explore possible patterns and relationships. Our goal is not to determine whether UFOs represent extraterrestrial activity, but to investigate what self-reported sighting data can tell us about reporting trends. Our data comes from the National UFO Reporting Center, along with R Datasets for 2010 political Affiliation by county and military bases. 

**Research Questions**
Our analysis focuses on the following questions:
- How are reported UFO sightings distributed across U.S. states?
- How have UFO reporting patterns changed over time?
- Which UFO shapes are most frequently reported?
- How do reported encounter durations vary across UFO shapes?
- What additional geographic or demographic factors might help explain differences in UFO reporting patterns?

***Software Requirements***
The project is written primarily in R and uses Quarto to generate the final HTML report.

To reproduce the project, install:


R 4.5.1 (version recorded in renv.lock)
RStudio: A version compatible with R 4.5.1
Quarto: An installation compatible with the project's Quarto book configuration
Git
Required to clone and manage the repository
R packages
Managed using renv.lock

The main R packages used in our analyses include readr, dplyr, and ggplot2. Other analyses may require additional packages.

***How to Run the Project***

Step 1: Download the Repository
Open the repository:
https://github.com/mac-ds112-f26/ds112-project-group-5
Click Code and copy the HTTPS repository URL.
You can then clone it using Git:
git clone https://github.com/mac-ds112-f26/ds112-project-group-5.git
Alternatively, in RStudio select:
File → New Project → Version Control → Git
Paste the repository URL and choose a location on your computer.

Step 2: Open the RStudio Project
Open the downloaded folder and double-click:
project.Rproj
This opens the project in RStudio with the correct working directory.

Step 3: Restore the R Package Environment
The repository contains an renv.lock file that records the project's package dependencies.
In the RStudio Console, run:
install.packages("renv")
renv::restore()

This installs the package versions recorded in the lockfile.

An internet connection is required to download packages and retrieve the remotely hosted UFO sightings dataset.

Step 4: Review the Project Files
The project is organized into the following folders and files:
ds112-project-group-5

├── appx/             # Project proposal and appendices

├── assets/           # Website assets

├── data/             # Local data files, if included

├── eda/              # Individual exploratory analyses

├── figures/          # Figures and visualizations

├── results/          # Analysis results

├── style/            # Website styling

├── wa/               # Written assignments

├── index.qmd         # Main data story report

├── _quarto.yml       # Quarto website configuration

├── README.md         # Project documentation

├── renv.lock         # R package environment

└── project.Rproj     # RStudio project file

Step 5: Run the Analysis

Open index.qmd in RStudio to view the main data story report.

The individual exploratory analyses are located in the eda/ folder.

To run the code, use the green Run button associated with an R code chunk.

The analysis loads the dataset, processes the relevant variables, calculates summary statistics, and generates visualizations using R.

Step 6: Render the Final Report

To render the main report, open index.qmd and click Render in RStudio.

Alternatively, run this command in the Terminal:

quarto render index.qmd --to html

To render the entire Quarto book:

quarto render
The Quarto configuration specifies docs/ as the output directory.

Open the generated HTML website in a web browser to view the final report.

Expected Output
After successfully running the project, users should be able to view an HTML data story report containing visualizations and written interpretations of UFO reporting patterns.

The intended output includes:

Geographic distribution: Bar charts comparing the numbers of reported UFO sightings across U.S. states.

Temporal patterns: Visualizations showing how reports vary across years or months.

UFO shape frequencies: Charts displaying the most commonly reported UFO shapes.

Encounter durations: Comparisons of typical reported encounter durations across UFO shapes.

Interpretation and conclusions: Explanations of the observed patterns, potential limitations, and questions for future research.

The report is intended to be accessible to readers without prior programming experience. Code and unnecessary technical messages should be hidden in the final public-facing version.

Screenshots of representative outputs can also be added to the figures/ folder to demonstrate the results.

***Limitations***
Several limitations should be considered when interpreting our results.
First, the UFO sightings dataset is based on self-reported observations, meaning that its records may contain inaccurate or incomplete information.
Second, geographic differences in reported sightings may be influenced by population size, reporting behavior, and observation conditions.
Third, missing values and unusually long reported encounter durations may affect summary statistics.
Fourth, the limited time period as it does not include the last decade (2015-2025) which obviously affects our temporal understanding. 
Finally, patterns in this dataset do not establish causal relationships or confirm the existence of extraterrestrial activity.
Project Deliverables
Our final project consists of:
The main data story report in index.qmd
Individual exploratory data analyses in the eda/ folder
R code and supporting project files
Data visualizations and statistical summaries
A group presentation and accompanying slides
The rendered Quarto website
