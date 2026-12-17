# EEG Signal Analysis

Two learning projects on public EEG datasets using Python, MNE and scikit-learn. Results are in the notebook outputs.

## 1. Motor Imagery Classification

Notebook: `eeg-based-motor-imagery-classification.ipynb`

Classifies imagined left and right fist movement.

- Dataset: [PhysioNet EEG Motor Movement/Imagery](https://physionet.org/content/eegmmidb/1.0.0/) (accessed through a Kaggle copy)
- Participant S025, runs R04, R08 and R12
- Channels C3, Cz, C4
- 8-30 Hz band-pass filter, epochs from 0.5 to 3.5 s after the cue
- Log band power features, standard scaling, logistic regression
- Evaluation: leave one run out, compared with the majority class baseline

Limitations: one participant, very few trials and only three features. The results do not say anything about other people.

## 2. Seizure Detection

Notebook: `seizure_Detection_random_forest_algo.ipynb`

Detects 5 second windows that contain a seizure.

- Dataset: [CHB-MIT Scalp EEG](https://physionet.org/content/chbmit/1.0.0/) (Kaggle copy with only the recordings that have seizures)
- Log band power in delta, theta, alpha, beta and gamma bands for 22 channels
- Random forest with balanced class weights
- Evaluation: 5-fold split by patient, so test patients are not seen during training

Limitations: only recordings with seizures are used, so the false positive rate may be different on normal recordings. This is detection, not prediction. It is not for clinical use.

## Running

Both notebooks were written for Kaggle. Add the datasets to the notebook and run all cells.
