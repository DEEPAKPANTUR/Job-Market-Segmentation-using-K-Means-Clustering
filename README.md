# Job-Market-Segmentation-using-K-Means-Clustering
This project is designed to help understand and implement K-Means Clustering algorithms for segmenting the job market.

Job Market Segmentation: K-Means Clustering Analysis & Conclusion 

1. Executive Summary & Analytical Objective 
This report summarizes the end-to-end data preprocessing, feature 
engineering, standardization, and unsupervised K-Means clustering analysis 
conducted on JobMarketData.csv. The primary objective was to uncover 
latent market tiers across 388 job listings by segmenting roles according to 
compensation bands, organizational scale, required experience, technical 
skill breadth, and remote work flexibility.

2. Data Preprocessing & Feature Engineering Summary 
Raw job market records contained structural anomalies, formatting 
inconsistencies, and missing values that required systematic remediation 
prior to distance-based modeling:  
Anomaly & Missing Value Remediation: Replaced 66 #VALUE! error 
entries in Min Salary and Max Salary with missing indicators, parsed bounds 
from the composite Salary string column (recovering records among the 62 
null entries), and imputed remaining gaps using column medians. Stripped 
comma formatting from Company Size and imputed its 15 missing records 
using the median (1,000 employees). 
Categorical-to-Numerical Feature Engineering: Engineered quantitative 
features from unstructured text fields, including Avg Salary (midpoint 
compensation), Skill_Count (number of distinct technical skills listed), 
Location_Count (multi-city availability), and Is_Remote (binary indicator 
for remote work eligibility). 
Distance-Based Scaling (StandardScaler): Because K-Means relies on 
Euclidean distance, all eight selected numerical features were standardized 
to zero mean (μ = 0) and unit variance (σ = 1) so high-magnitude salary 
figures would not overwhelm experience or binary indicators.
 
3. K-Means Model Evaluation & Cluster Profiles 
Training the K-Means algorithm with k = 3 clusters yielded well-defined 
market segments, achieving a Silhouette Score of 0.3057 and a Davies
Bouldin Index of 1.2506. These metrics confirm coherent internal cluster 
grouping and meaningful separation across noisy, real-world compensation 
data.

4. Final Conclusion & Strategic Takeaway 
Key Conclusion: Unsupervised K-Means clustering successfully partitioned 
the job market dataset into three actionable tiers—Standard Mid-Market 
(76.0%), Senior High-Compensation (21.4%), and Remote Niche (2.6%)—
demonstrating that compensation growth is strongly coupled with multi skill 
breadth and organizational scale. 
Compensation vs. Skill Breadth: Transitioning from Cluster 1 (Standard) to 
Cluster 0 (Senior High-Pay) more than doubles average compensation (from 
₹9.63L to ₹22.08L) and correlates with an increase in required technical 
skills (from 5.12 to 6.25 skills per listing) alongside higher minimum 
experience. 
Organizational Structure & Remote Flexibility: Cluster 2 reveals that fully 
remote opportunities with competitive pay (₹17.40L average) are 
predominantly offered by smaller, agile enterprises (~1,920 employees) 
rather than massive legacy corporations (~65,028 employees in Cluster 1). 
Methodological Validation: Rigorous data cleaning (resolving #VALUE! 
anomalies and median imputation) combined with StandardScaler 
normalization prevented extreme salary outliers from distorting centroid 
geometry, enabling reliable downstream talent benchmarking and salary prediction modeling.


Thank You
