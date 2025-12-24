# oil_well_location_selection_with_bootstrapping
Este es el repositorio en el que se creará todo para el proyecto del sprint 12 del curso de Triple Ten 
# Oil Well Location Selection with Bootstrapping

## 📌 Project Description
This project was developed for the oil extraction company **OilyGiant**, with the goal of identifying the most profitable region to develop **200 new oil wells**.

Using geological exploration data from **three different regions**, a predictive model is built to estimate oil reserves in new wells. The project combines **machine learning, economic evaluation, and risk analysis** to support data-driven decision-making.

---

## 🎯 Project Objectives
- Build a regression model to predict oil reserve volumes.
- Select the top 200 wells with the highest predicted reserves from each region.
- Calculate total profit based on business constraints.
- Evaluate risks using **bootstrapping**.
- Choose the region with the **highest average profit** and **loss risk below 2.5%**.

---

## 📊 Data Description
Geological exploration data for three regions is provided in the following files:

- `geo_data_0.csv`
- `geo_data_1.csv`
- `geo_data_2.csv`

Each dataset contains:
- `id` — unique oil well identifier  
- `f0`, `f1`, `f2` — geological features  
- `product` — oil reserves (in thousands of barrels)

---

## ⚙️ Business Conditions
- Only **Linear Regression** is used for modeling.
- 500 wells are evaluated per region.
- The **top 200 wells** are selected for profit calculation.
- Total budget: **$100 million USD**.
- Revenue per barrel: **$4.5 USD**.
- Revenue per unit (1,000 barrels): **$4,500 USD**.
- Acceptable loss risk: **< 2.5%**.

---

## 🧠 Methodology
1. Data loading and preprocessing
2. Model training using Linear Regression
3. Reserve prediction for each region
4. Profit calculation based on selected wells
5. Risk assessment using **bootstrapping (1,000 samples)**
6. Region comparison and final selection

---

## 📈 Key Results
- Profit distributions were generated for each region.
- Confidence intervals and loss probabilities were calculated.
- Only regions meeting the risk threshold were considered.
- The final region was selected based on **highest average profit** with acceptable risk.

---

## 🛠️ Tools & Libraries
- Python
- pandas
- NumPy
- scikit-learn
- matplotlib

---

## ✅ Conclusion
This project demonstrates how machine learning models combined with statistical risk analysis can support high-stakes business decisions. Bootstrapping proved essential for understanding profit uncertainty and minimizing financial risk when selecting oil extraction regions.

---

## 📌 Author
**Felipe Yánez**  
Data Scientist
