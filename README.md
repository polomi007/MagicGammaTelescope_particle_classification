# MAGIC Gamma Telescope Classification

This project applies multiple machine learning models to the **MAGIC Gamma Telescope dataset** from the **UCI Machine Learning Repository** to classify particle events as **gamma** or **hadron**. The study compares model performance using **accuracy** and **class-wise precision**, with the goal of identifying which algorithms are most effective for this binary classification task.

## Project Objective

The objective of this project is to build and compare machine learning models for classifying high-energy particle detection events. The models were trained on the MAGIC dataset and evaluated to measure how accurately they distinguish **gamma-ray signals** from **hadronic background noise**.

## Dataset

- **Source:** UCI Machine Learning Repository
- **Dataset:** MAGIC Gamma Telescope Dataset
- **Problem Type:** Binary Classification
- **Target Classes:**
  - `gamma`
  - `hadron`

The dataset contains numerical features derived from Cherenkov radiation images captured by the MAGIC telescope.

## Models Applied

The following machine learning models were trained and evaluated:

- **K-Nearest Neighbors (KNN)**
- **Naive Bayes**
- **Logistic Regression**
- **Support Vector Machine (SVM)**
- **Neural Network**

## Workflow

### 1. Data Preprocessing
- Loaded the MAGIC Gamma Telescope dataset
- Prepared features and target labels
- Standardized data where required for model performance
- Split the dataset into training and testing sets

### 2. Model Training
Trained multiple classification models to compare different learning approaches:

- Distance-based learning with **KNN**
- Probabilistic classification with **Naive Bayes**
- Linear decision boundary with **Logistic Regression**
- Margin-based classification with **SVM**
- Non-linear pattern learning with a **Neural Network**

### 3. Model Evaluation
Models were evaluated using:

- **Accuracy**
- **Precision for gamma class**
- **Precision for hadron class**

This allowed comparison not only of overall correctness but also of class-specific prediction quality.

## Performance Results

| Model | Accuracy | Precision (Gamma / Hadron) |
|------|----------|-----------------------------|
| KNN | 82% | 77% / 84% |
| Naive Bayes | 72% | 71% / 73% |
| Logistic Regression | 79% | 70% / 83% |
| SVM | 86% | 83% / 88% |
| Neural Network | 86% | 89% / 85% |

## Result Analysis

The results show clear variation in performance across the models:

- **SVM** and **Neural Network** achieved the highest overall accuracy at **86%**
- **Neural Network** achieved the highest **gamma precision (89%)**, making it the strongest model for correctly identifying gamma events
- **SVM** achieved the highest **hadron precision (88%)**, showing better reliability in identifying hadron events
- **KNN** performed reasonably well with **82% accuracy**, but remained below the top-performing models
- **Logistic Regression** delivered moderate performance, suggesting that a linear model may not fully capture the dataset’s complexity
- **Naive Bayes** performed the weakest, indicating that its feature independence assumption is likely too restrictive for this problem

## Valuable Conclusion

This project shows that the MAGIC Gamma Telescope dataset benefits from models capable of learning **complex non-linear decision boundaries**.

The main conclusion is:

- **SVM and Neural Network are the strongest models overall**
- If the priority is **balanced high performance and strong hadron detection**, **SVM** is the better choice
- If the priority is **better gamma-event identification**, **Neural Network** is the better choice
- Simpler models such as **Naive Bayes** and **Logistic Regression** are useful as baselines, but they do not match the predictive strength of more advanced classifiers on this dataset

A useful interpretation is that the data likely contains **non-linear feature relationships**, which explains why **SVM** and **Neural Networks** outperform linear and probabilistic baseline models.

## Key Takeaways

- Compared five machine learning models on a real scientific classification dataset
- Evaluated both **overall accuracy** and **class-wise precision**
- Found that **SVM** and **Neural Network** provide the best predictive performance
- Observed that model selection depends on whether the focus is on **gamma detection**, **hadron detection**, or **overall balance**

## Note from Author: Practical Deployment Considerations (Time & Cost)

While SVM and Neural Networks achieved the highest accuracy (86%), practical deployment requires evaluating **compute cost, training time, inference latency, and scalability**.

### Model-wise Practical Trade-offs

| Model | Training Time | Inference Speed | Compute Cost | Practical Use Case |
|------|--------------|----------------|--------------|-------------------|
| KNN | Low | Very Slow (scales with data size) | Low–Moderate | Not suitable for real-time systems; better for small datasets |
| Naive Bayes | Very Low | Very Fast | Very Low | Fast baseline model; suitable for low-resource environments |
| Logistic Regression | Low | Very Fast | Very Low | Efficient, interpretable, good for production baselines |
| SVM | High (especially with large datasets) | Fast | Moderate–High | Strong performance; suitable when accuracy matters more than training cost |
| Neural Network | High | Fast (after training) | High (GPU preferred) | Best for complex patterns; suitable for scalable, high-performance systems |

### Key Observations

- **KNN** becomes impractical at scale due to high inference time (distance computation for every prediction)
- **Naive Bayes** and **Logistic Regression** are highly efficient but underperform due to limited ability to capture complex patterns
- **SVM** provides strong performance but has **higher training cost**, especially with large datasets and non-linear kernels
- **Neural Networks** require the **highest computational resources**, but once trained, inference is efficient and scalable

### Deployment-Oriented Conclusion

- For **low-cost, fast deployment**: Logistic Regression or Naive Bayes
- For **balanced performance vs cost**: SVM
- For **maximum predictive performance and scalability (with compute availability)**: Neural Network

### Final Author Insight

The dataset exhibits **non-linear structure**, which explains the superior performance of SVM and Neural Networks. However, in real-world systems, **model selection is not driven by accuracy alone**, but by:

- latency constraints
- infrastructure cost
- scalability requirements

Thus, the optimal model depends on whether the system prioritizes:
- **speed and cost-efficiency**, or
- **maximum predictive accuracy**

## Tech Stack

- Python
- Pandas
- NumPy
- Scikit-learn
- Matplotlib / Seaborn

## Future Improvements

- Add **recall**, **F1-score**, and **confusion matrix** for deeper evaluation
- Perform **hyperparameter tuning** for SVM and Neural Network
- Use **cross-validation** for more robust model comparison
- Apply **PCA** or feature analysis for dimensionality reduction and interpretability

## Author

**Polomi Singha**
