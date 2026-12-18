# Biodiversity in U.S. National Parks

An exploratory data analysis project examining species conservation statuses, observation counts, and biodiversity trends across four U.S. National Parks using **Python**, **Pandas**, and **Jupyter Notebook**.

---

## 📌 Problem Statement

Understanding which species are most at risk—and whether certain categories of wildlife (mammals, birds, plants, etc.) are disproportionately endangered—helps conservation teams prioritize resources. This project merges and cleans species metadata with park observation records to uncover patterns across conservation status and habitat.

---

## 🛠️ Tools & Technologies

* **Language:** Python 3
* **Libraries:** Pandas, Matplotlib, Seaborn
* **Environment:** Jupyter Notebook
* **Version Control:** Git & GitHub

---

## 🧹 Data Cleaning & Analysis Workflow

1. **Data Audit & Merging:** Inspected `species_info.csv` and `observations.csv` for missing values, duplicates, and data types before combining them for cross-park analysis.
2. **Handling Missing Values:** Standardized missing conservation status labels (filling `NaN` values as `'No Intervention'`) so every species record could be accurately grouped.
3. **Categorical Distribution Analysis:** Analyzed the breakdown of conservation statuses (`Species of Concern`, `Threatened`, `Endangered`, `In Recovery`) across wildlife categories.
4. **Statistical Testing & Comparison:** Compared endangered/protected rates across species categories and aggregated total observations by park.

---

## 🔍 Key Takeaways

* **Majority Unlisted:** Most observed species across the parks fall under `'No Intervention'`, while a smaller subset requires active conservation tracking.
* **Category Differences:** Certain biological categories (such as mammals and birds) show higher proportions of protected or at-risk species compared to others.
* **Observation Patterns:** Total sighting counts vary across parks, reflecting differences in both park size and species prevalence.

---

## 🚀 How to Run Locally

1. Clone the repository:
   ```bash
   git clone [https://github.com/longm7718-cpu/biodiversity-national-parks.git](https://github.com/longm7718-cpu/biodiversity-national-parks.git)
   cd biodiversity-national-parks
   ```
2. Launch Jupyter Notebook:
   ```bash
   jupyter notebook
   ```
3. Open the project notebook and run the cells sequentially to reproduce the cleaned datasets, tables, and visualizations.

---

## 💼 Need Messy Data Cleaned or Analyzed?

If you need Excel or CSV files cleaned, merged, formatted, or summarized with clear insights, I offer fast turnaround on Fiverr:

👉 **[Hire me on Fiverr — Clean, Format & Organize Excel or CSV Files](https://www.fiverr.com/users/morganrlong)**
