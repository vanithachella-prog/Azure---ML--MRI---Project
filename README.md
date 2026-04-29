# 🤖 Healthcare AI/ML Project – HTI Referral Model Enhancement & Validation (Azure ML)

## 🔹 Overview
Contributed to enhancing and validating an existing **Machine Learning model** used for High-Tech Imaging (HTI) referrals in healthcare.

The model predicts whether MRI referrals follow clinical guidelines by analysing structured referral data and clinician notes, reducing manual review effort and improving decision-making efficiency.

---

## 🔹 Business Problem

- Manual review of imaging referrals was time-consuming and inconsistent  
- Incorrect or non-compliant referrals impacted clinical workflow and resource utilisation  
- Existing model required improvements in accuracy, feature extraction, and maintainability  

---

## 🔹 Existing Solution (Before Enhancement)

- Logistic Regression model  
- Keyword-based feature extraction from clinician notes  
- Built on:
  - Azure Data Factory (data orchestration)  
  - Azure Machine Learning (model development)  
  - MDP Data Lake (data storage)  

---

## 🔹 Key Enhancements Delivered

### ⚙️ Model & Platform Improvements
- Upgraded model to **Azure ML SDK v2** for improved performance and maintainability  
- Enhanced metadata dataset with proper data types for better feature handling  
- Improved system efficiency by aligning with updated Azure capabilities  

---

### 🔍 Feature Engineering Improvements
- Fixed and enhanced **regex-based keyword extraction** (case-insensitive search)  
- Improved identification of clinical terms from referral notes  
- Increased model predictability through better feature extraction  

---

### 🔁 Model Retraining & Validation
- Retrained model using updated dataset (2026 production data)  
- Compared performance against previous model (2021 benchmark)  
- Documented full retraining and validation process  

---

### 📊 Model Performance (Post-Enhancement)

- Accuracy: **88.5%** (↑ from 79.1%)  
- Recall: **99.96%** (significant improvement; minimal missed cases)  
- Precision: **88.5%**  
- False Negatives reduced from **336 → 2**  

👉 Result: Strong improvement in capturing correct referrals with minimal misses  

---

### 📈 Referral Quality Improvement

- Old Model: **78%**  
- New Model: **88%**  

👉 ~10% improvement in adherence to clinical guidelines  

---

### ⚠️ Threshold & Outlier Handling

- Validated business thresholds for key metrics  
- Identified **~22% outliers** in dataset  
- Implemented logic to:
  - Exclude outliers from core performance metrics  
  - Output outliers to a separate file for further analysis  

---

### 🧪 User Acceptance Testing (UAT)

- Conducted structured UAT on 2026 dataset  
- Validated:
  - Accuracy, Precision, Recall  
  - Threshold compliance  
  - Referral quality  
  - Outlier impact  

- Provided business-facing reporting with clear insights and recommendations  

---

## 🔹 Business Outcomes

- Reduced manual review effort for HTI referrals  
- Improved referral accuracy and clinical compliance  
- Increased confidence in AI-driven decision-making  
- Enhanced data quality and model reliability  
- Enabled scalable and maintainable ML solution in Azure  

---

## 🔹 Tools & Technologies

- Azure Machine Learning (SDK v2)  
- Azure Data Factory  
- Azure Data Lake (MDP)  
- Python (model logic & validation)  
- SQL (data validation & extraction)  

---

## 🔹 Key Contributions

- Supported model enhancement and platform upgrade  
- Improved feature extraction logic (regex & keywords)  
- Performed model retraining and validation  
- Conducted UAT and interpreted results for business stakeholders  
- Analysed outliers, thresholds, and referral quality  
- Translated technical outputs into business insights  

---

## 🔹 Key Learnings

- Importance of feature engineering in healthcare ML models  
- Trade-offs between precision and recall in clinical use cases  
- Handling outliers and data variability in production datasets  
- End-to-end ML lifecycle: enhancement → retraining → validation → business adoption  

---

## 🔹 Future Enhancements

- Real-time model monitoring and alerts  
- Continuous retraining pipeline  
- Integration with reporting dashboards (Power BI)  
- AI-driven insights for clinicians (Copilot integration)  


## 🔹 Note
This project is based on real-world healthcare scenarios.  
Data and visuals are not shared due to confidentiality.
