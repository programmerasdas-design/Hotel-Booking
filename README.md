# 🏨 Hotel Booking Data Cleaning & Analysis

A Python-based data analysis project focused on **cleaning, preprocessing, exploring, and analyzing hotel booking data**.

## 📌 Project Overview

This project works with a dirty hotel booking dataset and prepares it for reliable analysis by identifying and correcting missing, invalid, and inconsistent data.

The project uses **Pandas, NumPy, and Matplotlib** for data manipulation, preprocessing, statistical analysis, and visualization.

## 🎯 Objectives

* Explore the hotel booking dataset.
* Identify missing and inconsistent data.
* Clean invalid numerical values.
* Standardize categorical data.
* Convert dates into the correct format.
* Perform descriptive statistical analysis.
* Prepare the dataset for visualization and further analysis.

## 🛠️ Technologies Used

* 🐍 Python
* 🐼 Pandas
* 🔢 NumPy
* 📊 Matplotlib
* ☁️ Google Colab

## 🧹 Data Cleaning

### Hotel Names

Missing hotel names were replaced with `Unknown`, and inconsistent names were corrected.

Examples:

```text
Sherton → Sheraton
Marriot → Marriott
Four Seasons → Fourseason
```

Hotel names were also standardized using title case.

### City Names

City names were cleaned by:

* Converting text to title case.
* Removing unnecessary spaces.
* Handling missing values.
* Correcting inconsistent names.

Examples:

```text
Cario → Cairo
Alex → Alexandria
```

### Nights

Invalid values where the number of nights was less than or equal to zero were treated as missing values.

Missing values were then replaced using the **median**.

```python
data["Nights"] = data["Nights"].fillna(data["Nights"].median())
```

### Price Per Night

Invalid prices less than or equal to zero were treated as missing values and replaced using the median.

### Customer Rating

Missing customer ratings were replaced using the median.

### Payment Method

Missing payment methods were replaced with `Unknown`.

The values were standardized and spelling mistakes were corrected:

```text
Crad → Card
```

### Booking Date

The `Booking_Date` column was converted to a datetime data type for easier date-based analysis.

### Guests

Invalid guest values less than or equal to zero were treated as missing and replaced using the median.

## 📊 Exploratory Data Analysis

The project includes descriptive analysis such as:

* Dataset shape and columns
* Data types
* Duplicate values
* Unique hotel names
* Unique cities
* Value counts
* Mean values
* Median values
* Minimum and maximum values
* Statistical summaries

## 📈 Visualization

The cleaned dataset can be used to create visualizations such as:

* Number of bookings by number of nights
* Booking status distribution
* Number of bookings by hotel
* Average price by room type
* Nights vs. price per night
* Bookings by city

## 📂 Project Structure

```text
Hotel-Booking-Analysis/
│
├── hotel_booking.py
├── Hotel_Booking_Dirty_1000.csv
└── README.md
```

## 🚀 How to Run

1. Clone the repository.
2. Install the required libraries:

```bash
pip install pandas numpy matplotlib
```

3. Make sure the dataset is in the correct directory.
4. Run:

```bash
python hotel_booking.py
```

## 🔍 Key Skills Demonstrated

* Data Cleaning
* Data Preprocessing
* Exploratory Data Analysis (EDA)
* Missing Value Handling
* Data Standardization
* Outlier/Invalid Value Handling
* Descriptive Statistics
* Data Visualization
* Python Programming

## 👨‍💻 Author

**Abdallah Mohammed**


## 📄 License

This project is created for educational and learning purposes.
