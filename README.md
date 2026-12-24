# Network Intrusion Detection System.
# Explainable AI for Intrusion Detection Systems

Classifies network traffic as Normal or Attack, compares five models,
and uses SHAP and LIME to show which features influence predictions.

## Dataset
A CIC-IDS2017 file with 4,519 records and 78 columns
(4,515 records after removing infinite values).
FlowDuration is excluded from the features.

## Models
- LSTM (Keras)
- Temporal Convolutional Network (keras-tcn)
- Multi-Layer Perceptron (scikit-learn)
- XGBoost
- Voting ensemble (Random Forest + XGBoost)

## Results
Test set of 903 records. Precision, recall and F1 are macro averages.

| Model | Accuracy | Precision | Recall | F1 |
|---|---|---|---|---|
| LSTM | 99.45% | 99.37% | 99.49% | 99.43% |
| TCN | 99.34% | 99.23% | 99.40% | 99.31% |
| MLP | 99.22% | 99.10% | 99.30% | 99.20% |
| XGBoost | 99.78% | 99.73% | 99.81% | 99.77% |
| Voting ensemble | 100% | 100% | 100% | 100% |

## Explainability
SHAP (summary and violin plots) and LIME (single prediction)
are applied to the XGBoost model.

## Setup
    pip install numpy pandas matplotlib seaborn scikit-learn xgboost tensorflow keras keras-tcn shap lime

The code uses `keras.utils.np_utils`, which needs an older Keras version.
Place the data in `Dataset/`, then run the notebook cells in order.

## Limitations
- Scores this high on a small dataset may not hold on new traffic.
- The notebook loads a saved train/test split from `model/data.npy`.
- Scaling is fitted before splitting.
- The LSTM and TCN use the test set as validation data.
- LIME feature labels are misaligned because `columns` is passed
  instead of `features`.
