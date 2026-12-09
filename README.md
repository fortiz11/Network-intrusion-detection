
# Machine Learning-Based Network Intrusion Detection

## Project Overview

The goal of this project is to develop and evaluate supervised machine learning and deep learning models that distinguish malicious network traffic from normal network traffic using network-flow characteristics.

This project compares traditional machine learning algorithms and artificial neural networks to evaluate their effectiveness in detecting network intrusions. Neural network optimization and classification threshold tuning are also explored to improve attack detection and evaluate the trade-off between precision and recall.

## Dataset

This project uses the **UNSW-NB15 dataset**, developed by the University of New South Wales (UNSW Canberra).

The dataset contains network traffic records representing normal activity and nine categories of cyberattacks.

**Dataset Source:** [UNSW-NB15 Official Dataset](https://research.unsw.edu.au/projects/unsw-nb15-dataset)

The prepared training and testing datasets were used:

| Dataset | Records | Columns |
|---------|--------:|--------:|
| Original Training | 175,341 | 45 |
| Cleaned Training | 107,740 | 45 |
| Testing | 82,332 | 45 |

### Target Variable

The primary prediction target is `label`:

- `0` = Normal traffic
- `1` = Malicious traffic

This project focuses on binary classification rather than identifying individual attack categories.

## Exploratory Data Analysis

Exploratory data analysis was conducted to understand the dataset's structure, quality, and class distribution.

The analysis included:

- Dataset dimensions and feature types.
- Missing and infinite values.
- Duplicate records.
- Normal and malicious traffic distribution.
- Distribution of individual attack categories.
- Class distribution before and after duplicate removal.

A total of 67,601 duplicate records were identified and removed from the training dataset.

| Traffic Type | Before Cleaning | After Cleaning |
|--------------|----------------:|---------------:|
| Normal | 56,000 | 51,890 |
| Malicious | 119,341 | 55,850 |
| Total | 175,341 | 107,740 |

Duplicate removal significantly reduced the class imbalance within the training dataset.

## Data Preprocessing

The following preprocessing steps were implemented:

### Data Cleaning

- Checked for missing and infinite values.
- Removed duplicate training records while excluding the `id` column from duplicate comparisons.
- Removed `id` and `attack_cat` from the input features.
- Separated the target variable `label` from the input features.
- Preserved the original testing dataset for consistent evaluation.

### Categorical Feature Encoding

One-hot encoding was applied to the following categorical features:

- `proto` — Network protocol.
- `service` — Network service.
- `state` — Connection state.

The encoder was fitted on the training dataset and reused to transform the testing dataset.

### Numerical Feature Scaling

StandardScaler was applied to the 39 numerical features to standardize their values.

Scaling parameters were calculated from the training dataset and reused for the testing dataset to prevent test-data leakage during preprocessing.

### Final Feature Dimensions

| Feature Type | Before Preprocessing | After Preprocessing |
|--------------|---------------------:|--------------------:|
| Numerical | 39 | 39 |
| Categorical | 3 | 155 |
| Total | 42 | 194 |

The final preprocessed datasets contained:

- Training: 107,740 records × 194 features.
- Testing: 82,332 records × 194 features.

## Machine Learning Algorithms

### 1. Logistic Regression

Logistic Regression was implemented as the baseline classification model.

The model learns weighted relationships between network traffic features and uses a Sigmoid function to estimate the probability of malicious traffic.

**Configuration:**

- Maximum solver iterations: 1,000.
- Binary classification.
- Standardized input features.

### 2. Random Forest

Random Forest was implemented as an ensemble learning model capable of capturing nonlinear relationships and interactions between network traffic features.

**Configuration:**

- Number of decision trees: 100.
- Random state: 42.
- Parallel processing enabled.

### 3. Artificial Neural Network (ANN)

A feedforward artificial neural network was implemented using TensorFlow and Keras to investigate whether deep learning could improve network intrusion detection.

**Architecture:**

| Layer | Neurons | Activation |
|-------|--------:|------------|
| Input | 194 | — |
| Hidden Layer 1 | 64 | ReLU |
| Dropout | 30% | — |
| Hidden Layer 2 | 32 | ReLU |
| Dropout | 20% | — |
| Hidden Layer 3 | 16 | ReLU |
| Output | 1 | Sigmoid |

**Training Configuration:**

- Optimizer: Adam.
- Loss function: Binary cross-entropy.
- Learning rate: 0.001.
- Epochs: 50.
- Batch size: 32.
- Validation split: 20%.
- Classification threshold: 0.50.

## Neural Network Optimization

A second neural network was trained with modified architecture and training hyperparameters to investigate potential performance improvements.

| Configuration | Baseline ANN | Optimized ANN |
|---------------|--------------|---------------|
| Hidden Layer 1 | 64 | 128 |
| Hidden Layer 2 | 32 | 64 |
| Hidden Layer 3 | 16 | 32 |
| Learning Rate | 0.001 | 0.0005 |
| Validation Split | Standard | Stratified |
| Early Stopping | No | Yes |
| Batch Size | 32 | 32 |
| Maximum Epochs | 50 | 50 |
| Completed Epochs | 50 | 31 |

Early stopping monitored validation loss with a patience of 10 epochs and restored the best-performing model weights.

The optimized neural network achieved its lowest validation loss at epoch 21 and completed training at epoch 31.

## Classification Threshold Optimization

Classification threshold optimization was performed on the optimized neural network to investigate the trade-off between precision and recall.

A total of 17 classification thresholds were evaluated using the validation dataset:

- Minimum threshold: 0.10.
- Maximum threshold: 0.90.
- Step size: 0.05.
- Selection metric: F1-score.

The threshold with the highest validation F1-score was selected and applied to the testing dataset.

| Metric | Value |
|--------|------:|
| Original Threshold | 0.50 |
| Selected Threshold | 0.45 |
| Validation F1-score | 92.77% |
| Final Testing Recall | 99.08% |

Threshold optimization did not require additional model training or changes to the neural network's weights.

Lowering the classification threshold increased attack detection sensitivity at the expense of additional false positives.

## Evaluation Metrics

Model performance was evaluated using the following metrics:

| Metric | Description |
|--------|-------------|
| Accuracy | Proportion of all correctly classified network records. |
| Precision | Proportion of predicted malicious records that are actually malicious. |
| Recall | Proportion of actual malicious records successfully detected. |
| F1-score | Harmonic mean of precision and recall. |
| Confusion Matrix | Breakdown of correct predictions, false positives, and false negatives. |

Precision, recall, and F1-score in the model comparison use malicious traffic as the positive class.

## Final Results

The following results were obtained using the original UNSW-NB15 testing dataset:

| Model | Accuracy | Precision | Recall | F1-score |
|-------|---------:|----------:|-------:|---------:|
| Logistic Regression | 80.79% | 75.13% | 97.34% | 84.80% |
| Random Forest | **87.17%** | 81.95% | 98.36% | **89.41%** |
| Baseline ANN | 87.02% | **83.75%** | 94.82% | 88.94% |
| Optimized ANN | 85.88% | 80.30% | 98.52% | 88.48% |
| Threshold-Optimized ANN | 84.45% | 78.38% | **99.08%** | 87.53% |

### Key Findings

- Random Forest achieved the highest overall accuracy and F1-score.
- Random Forest improved accuracy by approximately 6.38 percentage points compared to Logistic Regression.
- The baseline ANN achieved the highest precision.
- Neural network optimization increased malicious traffic recall but reduced overall accuracy.
- Threshold optimization achieved the highest recall of 99.08%.
- Increasing attack detection sensitivity introduced additional false positives.
- Greater model complexity did not necessarily result in better overall classification performance.

## Visualizations

The project includes visualizations for:

- Normal and malicious traffic distribution.
- Class distribution before and after duplicate removal.
- Attack category distribution.
- Neural network training and validation accuracy.
- Neural network training and validation loss.
- Neural network confusion matrix.
- Classification threshold performance.
- Final model performance comparison.

## Tools and Technologies

- Python
- Jupyter Notebook
- Google Colab
- Visual Studio Code
- pandas
- NumPy
- scikit-learn
- Matplotlib
- TensorFlow
- Keras
- Git and GitHub

## Project Limitations

- The models were evaluated using a single benchmark dataset.
- Five-fold cross-validation was not performed.
- Formal feature importance analysis was not conducted.
- Individual attack categories remain imbalanced despite improved binary class balance.
- Preprocessing was performed before creating the neural network validation subsets, potentially allowing validation information to influence preprocessing parameters.
- Multiple neural network hyperparameters were modified simultaneously, making it difficult to isolate the effect of individual changes.
- The models were not evaluated against live network traffic.
- Neural network training results may vary between executions.

## Future Work

- Implement five-fold cross-validation.
- Fit preprocessing tools independently within training and validation splits.
- Conduct feature importance analysis and feature selection.
- Perform systematic hyperparameter tuning.
- Investigate additional algorithms such as XGBoost.
- Explore multiclass classification of individual attack categories.
- Evaluate performance against previously unseen attack categories.
- Investigate real-time network intrusion detection.
- Reduce false positives while maintaining high attack detection rates.

## Conclusion

This project demonstrated the effectiveness of supervised machine learning and deep learning techniques for binary network intrusion detection.

Random Forest achieved the strongest overall performance, while the threshold-optimized neural network achieved the highest malicious traffic detection rate.

The results highlight the importance of balancing precision and recall when developing intrusion detection systems. Although maximizing recall reduces the number of missed attacks, excessive false positives can increase operational workload and contribute to alert fatigue.

The findings demonstrate that model selection should consider both classification performance and the operational requirements of the cybersecurity environment.

## References

UNSW Canberra. (n.d.). *The UNSW-NB15 dataset*. https://research.unsw.edu.au/projects/unsw-nb15-dataset
