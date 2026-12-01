# 🏠 Airbnb Listings Analysis

An end-to-end exploratory data analysis of Airbnb listings to uncover what drives **pricing, reviews, and overall listing performance** — and to turn those findings into actionable recommendations for hosts.

![Python](https://img.shields.io/badge/Python-3.9+-blue)
![Pandas](https://img.shields.io/badge/Pandas-EDA-150458)
![Status](https://img.shields.io/badge/Status-Completed-brightgreen)

---

## 📌 Table of Contents
- [Objective](#-objective)
- [Dataset](#-dataset)
- [Project Workflow](#-project-workflow)
- [Key Insights](#-key-insights)
- [Recommendations for Hosts](#-recommendations-for-hosts)
- [Tech Stack](#-tech-stack)
- [Project Structure](#-project-structure)
- [How to Run](#-how-to-run)
- [Author](#-author)

---

## 🎯 Objective

Analyze Airbnb listing data to understand how **room type, location, price, and reviews** influence listing performance, and provide data-driven recommendations that help hosts optimize their listings.

---

## 📂 Dataset

The dataset contains Airbnb listing information including:

| Column | Description |
|---|---|
| `room_type` | Type of listing (entire home, private room, etc.) |
| `price` | Nightly price |
| `neighbourhood` | Neighbourhood of the listing |
| `latitude`, `longitude` | Geographical coordinates |
| `number_of_reviews` | Total reviews received |
| `reviews_per_month` | Average monthly review rate |
| `last_review` | Date of the most recent review |
| `availability_365` | Days available per year |

---

## 🔄 Project Workflow

### 1. Data Cleaning
- Handled missing values in columns such as `reviews_per_month` and `last_review`
- Corrected data types and ensured consistency across key columns
- Removed duplicate and irrelevant rows

### 2. Data Analysis
- Generated descriptive statistics for `price` and `number_of_reviews` to understand central tendency and spread
- Examined relationships between `room_type`, `price`, and `neighbourhood`
- Explored correlations between `price`, `reviews_per_month`, and `availability`

### 3. Data Visualization
- Histograms and scatter plots for distributions and variable relationships
- Price comparisons across room types and neighbourhoods
- Geospatial visualizations showing how listings are spread across the city

### 4. Trend Analysis
- Price trends by room type and neighbourhood to pinpoint the most lucrative areas
- Peak periods in reviews and availability

---

## 💡 Key Insights

- **Location matters:** Neighbourhood has a strong impact on listing price.
- **Room type drives performance:** Room type influences both occupancy and review volume.
- **Pricing factors identified:** The features that most influence price were isolated and ranked.
- **Seasonality exists:** Clear peak times were found in reviews and availability.

> 📊 Add your specific numbers here (e.g., *"Entire homes are priced X% higher than private rooms"*) to make this section stronger.

---

## ✅ Recommendations for Hosts

1. **Price by neighbourhood** — benchmark against comparable listings in the same area instead of using a flat rate.
2. **Choose the right room type** — position listings according to what performs best in your location.
3. **Improve review volume** — encourage guest reviews, since reviews drive visibility and trust.
4. **Plan around peak periods** — adjust pricing and availability during high-demand windows.
5. **Optimize availability** — keep calendars updated to improve visibility and booking potential.

---

## 🛠 Tech Stack

- **Language:** Python
- **Libraries:** Pandas, NumPy, Matplotlib, Seaborn
- **Geospatial:** Folium / Plotly *(update to match what you used)*
- **Environment:** Jupyter Notebook

---

## 📁 Project Structure

```
airbnb-listings-analysis/
│
├── data/                  # Raw and cleaned datasets
├── notebooks/             # Jupyter notebooks (cleaning, EDA, visualization)
├── visuals/               # Exported charts and maps
├── report/                # Final report
├── requirements.txt
└── README.md
```

---

## ▶️ How to Run

```bash
# 1. Clone the repository
git clone https://github.com/<your-username>/airbnb-listings-analysis.git
cd airbnb-listings-analysis

# 2. Install dependencies
pip install -r requirements.txt

# 3. Launch the notebook
jupyter notebook
```

---


---

⭐ If you found this project useful, consider giving it a star!
