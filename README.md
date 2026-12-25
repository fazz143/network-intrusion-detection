# Network Intrusion Detection

A machine learning project that tells normal network traffic from attacks. It compares Logistic Regression and XGBoost on the NSL-KDD dataset.

[Open the notebook in Google Colab](https://colab.research.google.com/github/fazz143/network-intrusion-detection/blob/main/network_intrusion_detection.ipynb)

![Attacks found by XGBoost in each attack family](cover.jpg)

## Results

Measured on the official test file (22,544 connections), which was not used for training or for choosing settings.

| Model | Attack recall | Precision | Accuracy | False alarms |
|---|---|---|---|---|
| Logistic Regression | 53.6% | 97.4% | 72.8% | 1.9% |
| **XGBoost** | **80.8%** | **96.4%** | **87.4%** | **4.0%** |

Attack recall is the share of attacks the model finds. Results can differ slightly with other library versions.

## Method

1. Label encoding for the text features, and median imputation for any missing values
2. 80% of the training file to train, 20% to validate
3. The alarm level is set on the validation data so that about 1% of normal traffic raises a false alarm
4. One final test on the official test file

## What I found

- XGBoost finds most DoS (95%) and Probe (98%) attacks.
- It finds only 30% of R2L attacks. They look like normal traffic and are rare in the training data.
- It finds 74% of attacks whose type never appears in the training data.

## Limits

NSL-KDD is based on network traffic from 1998, so these results do not show how the model would do on a modern network.

## Run it

Open the notebook in Colab with the link above and choose **Runtime > Run all**. The data is downloaded by the notebook.

## Built with

Python, pandas, scikit-learn, XGBoost, Matplotlib

## Data

[NSL-KDD](https://www.unb.ca/cic/datasets/nsl.html), Canadian Institute for Cybersecurity, University of New Brunswick. The notebook reads a [copy on GitHub](https://github.com/defcom17/NSL_KDD).

M. Tavallaee, E. Bagheri, W. Lu and A. Ghorbani, "A Detailed Analysis of the KDD CUP 99 Data Set", Second IEEE Symposium on Computational Intelligence for Security and Defense Applications (CISDA), 2009.
