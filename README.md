# Data Analytics – Task 01: Data Cleaning on Airbnb NYC 2019 Dataset

This project was completed as **Task 1** of the **Oasis Infobyte Summer Internship Program (OIBSIP) – Data Analytics track**. It focuses on **cleaning and preprocessing** the **New York City Airbnb Open Data (2019)** dataset so it is consistent, accurate, and ready for downstream analysis.

## 📌 Project Overview

The goal of this task is to take a raw, real-world dataset and apply systematic data cleaning techniques to fix quality issues before any analysis is performed. The notebook documents the full cleaning pipeline applied to `AB_NYC_2019.csv`, producing the final `AB_NYC_2019_cleaned.csv`.

Typical steps covered in the notebook include:

- Loading and inspecting the raw dataset (shape, data types, summary statistics)
- Identifying and handling missing values (e.g., in `name`, `host_name`, `last_review`, `reviews_per_month`)
- Detecting and removing duplicate records
- Fixing inconsistent or incorrect data types
- Detecting and treating outliers (e.g., unrealistic values in `price`, `minimum_nights`)
- Standardizing text/categorical fields (e.g., `neighbourhood_group`, `room_type`)
- Dropping irrelevant or redundant columns where necessary
- Validating the cleaned dataset and exporting it as `AB_NYC_2019_cleaned.csv`

## 🗂️ Repository Structure

```
OIBSIP-DataAnalytics-01/
├── AB_NYC_2019.csv            # Original/raw Airbnb NYC 2019 dataset
├── AB_NYC_2019_cleaned.csv    # Final cleaned dataset (output of the cleaning process)
├── main.ipynb                 # Jupyter Notebook containing the full data cleaning workflow
└── README.md                  # Project documentation
```

## 📊 Dataset

**AB_NYC_2019.csv** is the publicly available *New York City Airbnb Open Data* dataset, containing listing-level information such as:

| Column | Description |
|---|---|
| `id` | Unique listing ID |
| `name` | Listing title |
| `host_id`, `host_name` | Host details |
| `neighbourhood_group`, `neighbourhood` | Location info |
| `latitude`, `longitude` | Geographic coordinates |
| `room_type` | Type of room (Entire home/apt, Private room, Shared room) |
| `price` | Price per night |
| `minimum_nights` | Minimum nights required to book |
| `number_of_reviews` | Total number of reviews |
| `last_review` | Date of the last review |
| `reviews_per_month` | Average reviews per month |
| `calculated_host_listings_count` | Number of listings by the host |
| `availability_365` | Number of days available in a year |

## 🛠️ Tools & Libraries Used

- **Python 3**
- **Pandas** – data inspection, cleaning, and transformation
- **NumPy** – numerical operations and handling missing/outlier values
- **Matplotlib / Seaborn** – (optional) visual checks during cleaning, e.g. boxplots for outlier detection
- **Jupyter Notebook** – interactive analysis environment

## 🚀 Getting Started

### Prerequisites
Make sure you have Python 3 installed along with the required libraries:

```bash
pip install pandas numpy matplotlib seaborn jupyter
```

### Running the Notebook

1. Clone this repository:
   ```bash
   git clone https://github.com/DharshiniPujarolla/OIBSIP-DataAnalytics-01.git
   cd OIBSIP-DataAnalytics-01
   ```
2. Launch Jupyter Notebook:
   ```bash
   jupyter notebook main.ipynb
   ```
3. Run the cells sequentially to reproduce the analysis.

## 📈 Cleaning Outcomes

The notebook addresses data quality issues such as:

- Missing values in columns like `name`, `host_name`, `last_review`, and `reviews_per_month`
- Duplicate listing records
- Incorrect or inconsistent data types (e.g., dates, numeric fields)
- Outliers/unrealistic entries in `price` and `minimum_nights`
- Inconsistent category labels in fields like `neighbourhood_group` and `room_type`

The result is a clean, structured dataset (`AB_NYC_2019_cleaned.csv`) ready to be used for exploratory analysis, visualization, or modeling.

*(Refer to `main.ipynb` for the detailed cleaning steps and before/after comparisons.)*

## 🎯 About OIBSIP

This project is part of the **Oasis Infobyte Internship Program**, where interns complete hands-on data analytics tasks to strengthen practical, real-world data skills.

## 👩‍💻 Author

**Dharshini Pujarolla**
GitHub: [@DharshiniPujarolla](https://github.com/DharshiniPujarolla)

## 📄 License

This project is open-source and available for learning purposes.
