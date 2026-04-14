# Algerian Forest Fire Prediction (Machine Learning Project)

The **Algerian Forest Fire Prediction** is a comprehensive machine learning project written in **Python using Jupyter Notebook**.  
It provides a complete data analysis and predictive modeling pipeline where users can **analyze, preprocess, visualize, and predict forest fire occurrences** based on weather and environmental data.  
The project is designed to demonstrate the use of **data preprocessing, exploratory data analysis (EDA), machine learning algorithms, and data visualization** while showing how a real-world problem like forest fire prediction can be solved using core data science concepts.

---

## Project Overview

Forest fires are a major environmental concern in Algeria, causing significant damage to ecosystems and communities. Handling fire prediction manually or reactively can be ineffective and costly. This project is a **data-driven solution** to predict and understand forest fire occurrences efficiently.

The program analyzes details such as:
- Weather conditions (Temperature, Humidity, Wind Speed, Rainfall)
- Fire Weather Index (FWI) components (FFMC, DMC, DC, ISI, BUI, FWI)
- Temporal information (Day, Month, Year)
- Fire occurrence status (Fire / Not Fire)

Data is loaded from CSV files, processed and cleaned, then used to train machine learning models that can predict whether a forest fire will occur based on given environmental conditions.

---

## Features

This project comes with a wide range of useful analysis and modeling capabilities:

1. **Data Loading and Exploration** - Load datasets and understand their structure and characteristics.
2. **Data Cleaning** - Handle missing values, outliers, and inconsistent data entries.
3. **Exploratory Data Analysis (EDA)** - Generate statistics and visualizations to understand data patterns.
4. **Data Visualization** - Create plots and charts showing relationships between features and the target variable.
5. **Feature Engineering** - Transform and normalize features for better model performance.
6. **Data Preprocessing** - Prepare data for machine learning models.
7. **Model Training** - Train multiple machine learning algorithms on the dataset.
8. **Model Evaluation** - Evaluate models using various metrics (Accuracy, Precision, Recall, F1-Score, ROC-AUC).
9. **Model Comparison** - Compare performance across different algorithms.
10. **Prediction** - Make predictions on new data using trained models.

---

## Project Files

1. **AlgerianForestFire.ipynb**
   - Main Jupyter notebook containing all analysis and modeling code
   - Includes data loading, cleaning, EDA, visualization, and model training
   - Run cells sequentially to reproduce all results and visualizations

2. **Algerian_forest_fires_dataset.csv**
   - Original raw dataset with 249 records from Bejaia Region
   - Contains weather and environmental features
   - Time period: June 2012 onwards
   - Source: Real-world forest fire data

3. **Algerian_forest_fires_dataset_Cleaned.csv**
   - Cleaned and preprocessed version of the original dataset
   - Missing values handled, outliers treated, inconsistencies resolved
   - Ready for immediate use in machine learning models
   - Maintains all 249 records with consistent formatting

4. **README.md**
   - This file with complete project documentation and structure

5. **requirements.txt**
   - All Python dependencies and their versions listed
   - Install all packages with: pip install -r requirements.txt

6. **.gitignore**
   - Git configuration file to exclude unnecessary files from version control
   - Prevents accidental upload of data files, caches, and temporary files

---

## Dataset Details

**Dataset Name:** Algerian Forest Fires  
**Location:** Bejaia Region, Algeria  
**Total Records:** 249 fire/no-fire events  
**Time Period:** June 2012 onwards  
**Target Variable:** Binary classification (Fire / Not Fire)  
**Input Features:** 13 environmental and weather attributes

**Feature Descriptions:**

1. Day - Day of the month (1-31)
2. Month - Month of occurrence (1-12)
3. Year - Year of occurrence
4. Temperature - Temperature in Celsius
5. RH - Relative Humidity (percentage %)
6. Ws - Wind Speed (kilometers per hour)
7. Rain - Rainfall amount (millimeters)
8. FFMC - Fine Fuel Moisture Code (Canadian Fire Weather Index)
9. DMC - Duff Moisture Code (Canadian Fire Weather Index)
10. DC - Drought Code (Canadian Fire Weather Index)
11. ISI - Initial Spread Index (Canadian Fire Weather Index)
12. BUI - Buildup Index (Canadian Fire Weather Index)
13. FWI - Fire Weather Index (Canadian Fire Weather Index)
14. Classes - Target variable (Fire / Not Fire)

---

## Technologies Used

- **Language:** Python 3
- **Development Environment:** Jupyter Notebook
- **Libraries Used:**
  - Pandas (Data manipulation and analysis)
  - NumPy (Numerical computing)
  - Matplotlib (Data visualization)
  - Seaborn (Statistical data visualization)
  - Scikit-learn (Machine learning algorithms)

---

## Project Structure

- `AlgerianForestFire.ipynb` - Main analysis and modeling notebook
- `Algerian_forest_fires_dataset.csv` - Raw dataset
- `Algerian_forest_fires_dataset_Cleaned.csv` - Cleaned dataset
- `README.md` - Project documentation---

## Author

**Haarit Maheta**  