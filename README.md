# Efficiency-of-ML-algorithms-for-predicting-Lemna-minuta-growth-based-on-temperature
Undergraduate research project (2024) applying machine learning to predict the growth of Lemna minuta under different temperature conditions. Models (logistic regression, decision tree, random forest) were evaluated using ROC curves to assess predictive performance.
This project explores the use of machine learning algorithms to predict the growth performance of *Lemna minuta* (duckweed) under different temperature conditions.

## Authors
- **Angela Lama Vargas 1,2**  
- **Wilser Andrés García Quispes 1** (Advisor)
- **Giovana Patricia Vadillo Gálvez 2** (Advisor)

## 🧪 Research Context
- **1**Laboratory of Genomics and Integrative Biology, School of Biological Sciences, National University of San Marcos (UNMSM), Lima, Peru
- **2**Laboratory of Plant Physiology, School of Biological Sciences, National University of San Marcos (UNMSM), Lima, Peru 
- **Year:** 2024
- **Book of Abstracts:** https://d36uo5rgyynebe.cloudfront.net/ciencias-biologicas/Libro_de_resumenes_2025_version_1_7cb18af487.pdf 

 This work was conducted as part of an undergraduate research project and presented at the **ICBAR 2025 conference**.

 ## Project Overview
*Lemna sp.* is a fast-growing aquatic plant with applications in:
- bioremediation  
- animal nutrition  
- biomass production  
However, its growth is highly dependent on environmental conditions, especially temperature. This project evaluates the efficiency of machine learning models in predicting *Lemna minuta* growth based on temperature variations.

## Objectives
- Analyze the effect of temperature on *Lemna* growth  
- Train machine learning models using biological data  
- Compare model performance using ROC-AUC 

## Experimental Design
- Two temperature conditions:
  - **A:** Ambient temperature (~20°C)  
  - **C:** Incubator (~25°C)  

- 6 replicates per condition  
- Total dataset: **3287 samples**

- Variables measured:
  - Leaf area  
  - Root length  

 Over **1000 images** were collected and processed using **ImageJ** for quantitative analysis.

 ## Machine Learning Models
The following models were implemented in R:
- Logistic Regression  
- Decision Tree  
- Random Forest

## Results
Model performance was evaluated using ROC curves:
- **Logistic Regression:** AUC ≈ 0.71 (best performance)  
- **Random Forest:** AUC ≈ 0.69  
- **Decision Tree:** AUC ≈ 0.67  
Overall, models achieved moderate predictive performance, consistently above random classification.

## Data Visualization & Interpretation
### Scatter Plot of Leaf Area vs Root Length - Fig.1.png
The scatter plot shows the relationship between leaf area (x-axis) and root length (y-axis) in Lemna minuta samples.
A strong clustering of points is observed along y = 0, which indicates that a large proportion of samples exhibited no measurable root length, even across a wide range of leaf area values (approximately 0–6). 
Additionally, most data points are concentrated in the region where both leaf area and root length are between 0 and 6, while very few observations exceed these values. This indicates a limited range of variation in the dataset.

Overall, the plot suggests:
- High frequency of zero root length values
- Restricted distribution of both variables
- No strong linear relationship between leaf area and root length

This pattern may reflect biological variability and helps explain the moderate performance of the predictive models.

### Root Length Distribution by Temperature - Fig.2.png
The graph compares temperatures between two groups (A and C): 
- Group A has more tightly clustered values between 4.0 and 5.4
- Group C shows greater variation, with a very high maximum (9.8) but similar medians (5.0) and identical minimums (4.0).
  
### ROC Curve Comparison of Machine Learning Models - Fig.3.png
All models achieved AUC values close to 0.7, indicating moderate and acceptable predictive performance, above random classification.
- Among them, logistic regression (AUC ≈ 0.71) showed the best performance, which suggests better generalization. This may be explained by its robustness to outliers, which are particularly relevant in this dataset where zero values in root length were observed.
- On the other side, the random forest model (AUC ≈ 0.69) also performed well, thanks to its ability to capture more complex patterns through ensemble learning. However, its performance may have been affected by the presence of noisy or irregular data.
- In contrast, the decision tree (AUC ≈ 0.67) showed the lowest performance. It could be caused by its sensitivity to data variability and reduced generalization capacity.

Overall, while all models provide useful predictions, simpler models such as logistic regression can outperform more complex approaches when working with structured biological data (containing variability and outliers).

## Experimental Evidence - Fig.5.png
### Representative sample under ambient conditions - Fig.6,7,8.png
### Representative sample under incubation conditions - Fig. 9,10,11.png

## Research Poster - Fig.4.png
This project was presented at the **ICBAR 2025 conference**, highlighting the integration of experimental biology and machine learning.

## Limitations
- Presence of zero-inflated values in root length  
- Limited variability in the dataset  
- Small number of experimental conditions (only two temperatures)  

These factors may have affected model performance and generalization.

## Tools & Technologies
- R (statistical computing)  
- ROCR (model evaluation)  
- randomForest, party (ML models)  
- ggplot2 (visualization)  
- ImageJ (image analysis) 

## Future Work
- Include additional environmental variables (light, pH, nutrients)  
- Apply more robust models (e.g., gradient boosting, neural networks)  
- Address zero-inflated data using appropriate transformations or models  






