Feature Selection on SECOM Dataset
This repository demonstrates a comprehensive filter-based feature selection pipeline applied to the UCI SECOM (Semi-conductor Manufacturing) dataset. The project focuses on reducing a high-dimensional dataset (590+ features) to its most predictive components to improve model performance and efficiency.

📊 Dataset Overview
The SECOM dataset contains signals collected from sensors during the semi-conductor manufacturing process.

Total Features: 591 (590 sensor measurements + 1 timestamp).

Target Variable: Pass/Fail (Classification).

Complexity: The data contains numerous missing values, redundant features, and low-variance noise.

Resources:

UCI Machine Learning Repository: SECOM

Live Data Source used in this project

🛠️ Feature Selection Pipeline
The notebook implements a multi-stage filtering process to refine the feature set:

Duplicate Removal: Identifies and drops columns with identical values.

Variance Thresholding: Removes features with a variance lower than 0.01, eliminating "near-constant" predictors.

Correlation Analysis: Drops highly collinear features (Pearson Correlation >0.8) to reduce multicollinearity.

ANOVA (Analysis of Variance): Utilizes f_classif to select the top features with the most significant impact on the Pass/Fail target.

📈 Results
The pipeline successfully reduces the feature space while improving accuracy:

Stage	Feature Count	Model Accuracy (Logistic Reg)
Raw Data	590	~90.12%
After Filter Pipeline	34	~92.04%
