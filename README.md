## 🧠 Research: Extending CNN-based Pneumonia Detection to Pulmonary Tuberculosis

**Author:** Aryan Patel  
**Word Count:** ~4,000  
**Date:** 2022  
**Subject:** Computer Science (IB Extended Essay)

### 🩻 Overview

This research investigates whether **existing convolutional neural network (CNN)** architectures used for **pneumonia detection** can be **extended to detect pulmonary tuberculosis (TB)** using chest X-ray datasets.

The project explores the impact of **kernel size variation** on CNN accuracy and evaluates how model performance shifts when trained on pneumonia data and tested on tuberculosis datasets.

### 🧪 Methodology

- Used a **public pneumonia detection CNN** (by _Natashia_, Towards Data Science) as the base model.
    
- Trained and tested using **Kaggle chest X-ray datasets**:
    
    - Pneumonia: _5,863 images_ (Guangzhou Women and Children’s Medical Center)
        
    - Pulmonary Tuberculosis: _4,200 images_ (Dhaka, Doha, Malaysia dataset)
        
- Tested kernel sizes of **1×1**, **3×3**, and **5×5**.
    
- Accuracy recorded across three trials per configuration.
    

### 📈 Key Findings

- CNNs trained for pneumonia detection achieved **partial generalization** to TB detection.
    
- **Best accuracy:**
    
    - Pneumonia — 77.08% (kernel 3×3)
        
    - Tuberculosis — 61.11% (kernel 1×1)
        
- Increasing kernel size **did not improve** accuracy — suggesting that finer-grained features (smaller kernels) capture lung infection patterns more effectively.
    

### 🔍 Insights

- Demonstrated potential for **cross-disease transferability** of CNN models.
    
- Identified **image quality, dataset bias, and foreign objects** in X-rays as key factors affecting model reliability.
    
- Proposed extensions:
    
    - Alternative ML classifiers (e.g., decision trees, KNN)
        
    - Studies on low-resolution and biased medical images
        

### 🧾 Conclusion

While the hypothesis (larger kernels → higher accuracy) was disproven, results confirmed that **pneumonia-trained CNNs can detect tuberculosis** to a moderate degree.  
This supports further exploration into **multi-disease detection systems** using transfer learning and CNN architecture tuning.
