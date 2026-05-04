# R for Practical Data Analysis Tutorial — ReadMe

## Table of Contents
- [Overview](#overview)
- [About the Data](#about-the-data)
- [Prerequisites](#prerequisites)
- [Required Libraries](#required-libraries)
- [Project Structure](#project-structure)
- [Running this Notebook](#running-this-notebook)

## Overview

This project provides a rough tutorial for performing data analysis in `R`. The provided notebook `r-tutorial.ipynb` follows the process of loading, cleaning, and analyzing one day's worth of calls for service (CFS) data for the City of New Orleans. There is a brief introduction to the syntax and grammar of `R`, followed by various data cleaning steps, and finishing with a rudimentary exploratory analysis of the cleaned dataset.  

The `R` notebook uses `IRkernel`, and primarily uses `dplyr` and other `tidyverse` libraries for cleaning and analysis, including some functionality from the `acutis` package.


## About the Data

The CFS demo dataset included in the `data` folder in the project directory is a truncated version of the 2025 CFS dataset made publicly available at `data.nola.gov`. Specifically, it consists of the `857` unique calls for service incidents occuring on January 1, 2025. There are twenty-one columns in the original dataset, as follows:
 - NOPD_Item — The unique item number (eg, A0001925) assigned by NOPD for the incident
 - Type — The CAD code (eg 94, 62A) assigned to the incident
 - TypeText — A description (eg, BURGLARY, DEATH) of the CAD code assigned to the incident
 - Priority — The priority level assigned to the incident (eg, 1A, 2J)
 - InitialType  — The initial CAD code associated with the incident
 - InitialTypeText — A description of the initial CAD code associated with the incident
 - InitialPriority — The initial priority level associated with the incident
 - MapX — An obscured state plane x-value for the incident
 - MapY — An obscured state plane y-value for the incident
 - TimeCreate — The time the incident was initiated in the NOPD's CAD system
 - TimeDispatch — The time an officer was dispatched to respond to the incident
 - TimeArrive — The time an officer is reported to have arrived at the incident
 - TimeClosed — The time an officer marked the incident as closed (resolved) 
 - Disposition — The status of the incident at the time of incident closure (eg, REPORT TO FOLLOW, GONE ON ARRIVAL)
 - SelfInitiated — Whether an officer initiated the incident themselves as a response to something in the field (Y), or whether a 911 call initiated the incident (N)
 - Beat — The beat (eg, 5A04) where the call occured; the first number is the NOPD District, the letter is the zone, and the numbers are the subzone
 - BLOCK_ADDRESS — The semi-obscured block address (eg, 020XX Tupelo St) where the incident originated from
 - Zip — The zip code where the incident originated from 
 - PoliceDistrict — The police district where the incident originated from
 - Location — Point data, eg POINT (-90.123456, 30.123456), indicating longitude and latitude where the incident originated from

## Prerequisites

### 1. R 

This project runs on `R` `4.4.3`, but I'm not aware of any version incompatibilities. Download can be found [here](https://cran.r-project.org/bin/windows/base/old/4.4.3/).

And ensure `R` is added to your `PATH` — this requires administrative privileges, but can be done following this [guide](https://www.hanss.info/sebastian/post/rtools-path/).

### 2. R Kernel for Jupyter — IRkernel

This analysis uses IRkernel, which is an `R` kernel for Jupyter. Install is handled in the `install_dependencies.R`, but the user must ensure that their IDE can detect the kernel. 

In an R session (for example, in RStudio), run the following code:

```R
# Install IRkernel for use in a jupyter notebooke
if (!require(IRkernel)) install.packages("IRkernel")

IRkernel::installspec()
```
### 3. A Jupyter-compatible IDE

Options include:
 - VS Code / Positron (my recommendation)  
     - VS Code will require the `Jupyter`, `Python` and `R` extensions from the marketplace
 - JupyterLab  
 - Jupyter Notebook  

## Required Libraries

1. `tidyverse` — for tidy data manipulation and visualization
2. `acutis` — for extended tidy data handling
3. `glue` — for handy string interpolation
4. `tidygeocoder` — for geocoding missing location data
5. `sf` — for handling spatial feature (sf) objects


## Project Structure

### 0. Environment Setup
1. Loading a library — loads in the appropriate libraries and specific functions into the namespace

### 1. Simple Data — This provides some of the most rudimentary basics of each language

### 2. Working with Dataframes — This section creates a sample dataframe and demonstrates simple data manipulation 

### 3. More Advanced Manipulation — This portion completes the following steps in the data preparation process
1. Reading in data — Reads in the calls for service demonstration set 
2. Cleaning column names — Standardizes and manually renames various column names, like changing `TypeText` to `type_text`
3. Converting character fields to sentence case — Converts fields like `REPORT TO FOLLOW` to `Report to follow`
4. Re-casting data types — Ensures columns exhibit the most appropriate data type, such as re-casting date fields as actual dates
5. Replacing missing values — Identifies placeholders for missing values (like `0`, or `None`) and assigns them the appropriate `NA` value
6. Using `regex` to update a column — Updates the beat column to fix broken values with string extraction, like altering `1.00e+03` to display `1e03`
7. Creating booleans — Transforms the self-initiated column from Y/N to a boolean (True/False)
8. Extracting coordinate info — Utilizes string extraction to parse longitude and latitude information from the location column
9. Geocoding missing location data — Geocodes addresses which lack valid location data, providing estimated point location data via `ArcGIS`
10. Calculating response time — Creates a column for tracking the time between call initiation and officer arrival for each incident
11. Collapsing call priorities — Assigns a description for each incident's call priority (eg, `0` is recoded as "Non-police")
12. Classifying call types — Classifies calls as violent, theft, traffic, or other 

### 4. Exploratory Data Analysis — Lastly, this section answers some questions that might come up when analyzing this sort of data
1. Summary statistics
2. What are the most commonly occuring call type categories?
3. When do most calls take place?
4. What are the most common call dispositions?
5. Which police districts receive the most calls?
6. What proportion of calls are self-initiated?
7. Where do most calls originate from?
8. What is the best predictor of response time?

## Running this Notebook

0. **Install prerequisites**
   - R
   - IRkernel
   - A Jupyter-friendly IDE

1. **Clone this repository**
   ```bash
   git clone https://github.com/CBurruss/r-tutorial.git
   cd r-tutorial
   ```

2. **Open the notebook files in your IDE**
   - Select appropriate kernel for each notebook
   - Run each cell in order (`▷ Run All`)