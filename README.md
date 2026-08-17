# 🏨 Hotel Booking Data Cleaning & Analysis

A Python project focused on **cleaning, preprocessing, and exploring hotel booking data** using Pandas and NumPy.

## 📌 Project Overview

This project uses a dirty hotel booking dataset and focuses on identifying and handling missing, invalid, and inconsistent data to prepare the dataset for further analysis.

The project includes data exploration, data cleaning, standardization, and descriptive statistical analysis.

## 🎯 Objectives

* Explore the dataset structure.
* Identify missing and inconsistent values.
* Handle invalid numerical values.
* Standardize categorical data.
* Correct spelling mistakes.
* Convert date columns to the appropriate data type.
* Perform descriptive statistical analysis.
* Prepare clean data for further analysis.

## 🛠️ Technologies Used

* Python
* Pandas
* NumPy

## 🧹 Data Cleaning

### Hotel Names

Missing hotel names were replaced with `Unknown`.

Inconsistent hotel names were corrected:

```text
Sherton → Sheraton
Marriot → Marriott
Four Seasons → Fourseason
```

Hotel names were also standardized using title case.

### City Names

City names were cleaned by:

* Converting values to title case.
* Removing unnecessary spaces.
* Handling missing values.
* Correcting spelling inconsistencies.

Examples:

```text
Cario → Cairo
Alex → Alexandria
```

### Nights

Invalid values where `Nights <= 0` were treated as missing values.

Missing values were then replaced using the median:

```python
data["Nights"] = data["Nights"].fillna(data["Nights"].median())
```

### Price Per Night

Invalid values where `Price_Per_Night <= 0` were treated as missing values and replaced using the median.

### Customer Rating

Missing customer ratings were filled using the median.

### Payment Method

Missing payment methods were replaced with `Unknown`.

The values were standardized and the spelling mistake was corrected:

```text
Crad → Card
```

### Booking Date

The `Booking_Date` column was converted to datetime format.

### Guests

Invalid values where `Guests <= 0` were treated as missing values and replaced using the median.

## 📊 Data Exploration

The project includes several exploratory operations, including:

* `head()`
* `tail()`
* `info()`
* `describe()`
* `dtypes`
* `shape`
* `columns`
* Duplicate checking
* Unique value analysis
* `value_counts()`
* Mean
* Median
* Minimum
* Maximum

## 🔍 Key Skills

* Data Cleaning
* Data Preprocessing
* Exploratory Data Analysis (EDA)
* Missing Value Handling
* Data Standardization
* Invalid Value Handling
* Descriptive Statistics
* Pandas
* NumPy
* Python

## 📂 Project Structure

```text
Hotel-Booking-Analysis/
│
├── hotel_booking.py
├── Hotel_Booking_Dirty_1000.csv
└── README.md
```

## 🚀 How to Run

Install the required libraries:

```bash
pip install pandas numpy
```

Then run:

```bash
python hotel_booking.py
```

## 👨‍💻 Author

**Abdallah Mohammed**


## 📄 License

This project is created for educational and learning purposes.

