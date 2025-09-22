# 📊 Data Cleaning and Preprocessing Project

## 🔍 Objective
To clean and preprocess a raw dataset containing missing values, duplicates, inconsistent text formats, and date formatting issues using Python (Pandas).

---

## 🧰 Tools Used
- Google Colab

---

## 📁 Dataset
**Name:** Netflix Movies and TV Shows  
**Source:** [Kaggle - Netflix Movies and TV Shows](https://www.kaggle.com/datasets/shivamb/netflix-shows)

---

## 🧹 Data Cleaning Steps

1. **Loaded the dataset** using `pandas.read_csv()`
2. **Explored the dataset** with `.info()`, `.describe()` and `.head()`
3. **Handled missing values** by:
   - Dropping or filling nulls with default values
4. **Removed duplicate rows**
5. **Standardized text data** by:
   - Stripping whitespace
   - Converting to lowercase
   - Replacing inconsistent country names
6. **Converted date columns** to `datetime` format (`dd-mm-yyyy`)
7. **Renamed column headers** to lowercase with underscores
8. **Fixed incorrect data types** (e.g., `release_year` as `int`)
9. **Exported cleaned dataset** to `netflix_cleaned.csv`

---

## 📂 Files Included
- `netflix_cleaned.csv` – Cleaned dataset
- `netflix_cleaning.ipynb` – Jupyter Notebook/Colab script
- `netflix_titles.csv` - Data Imported from Kaggle 
- `README.md` – Project description and guide

---

## 📌 Summary of Changes

- Dropped/fixed missing values in `country`, `director`, `date_added`
- Removed 100+ duplicate rows
- Standardized country names (e.g., "United States" → "USA")
- Converted dates to `dd-mm-yyyy` format
- Cleaned and unified column names
- Ensured correct data types throughout

---

## 🚀 How to Run

1. Open the notebook: `netflix_cleaning.ipynb`
2. Run all cells in Google Colab or Jupyter 
3. Output: Cleaned dataset saved as `netflix_cleaned.csv`

---

## 👤 Author

- **Name:** **Harikishan S.P**
- **GitHub:** [kishan540226](https://github.com/kishan540226)

