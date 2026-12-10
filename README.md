# Exam Monitoring System Using Deep Reinforcement Learning

## 1. Project Overview

This project develops an intelligent exam monitoring system that combines Machine Learning (ML) and Deep Reinforcement Learning (DRL) to support the identification and management of suspicious student behavior during online examinations.

The system uses a classification model to estimate suspicious behavior and a Deep Q-Network (DQN) agent to make monitoring and human-review decisions under limited review capacity.

The goal is to support human proctors by prioritizing potentially suspicious cases rather than automatically declaring students guilty of cheating.

## 2. Main Objectives

- Detect potentially suspicious examination behavior using Machine Learning.
- Apply Deep Reinforcement Learning to support monitoring decisions.
- Prioritize observations for human review.
- Manage limited human-review capacity.
- Evaluate the DQN agent against baseline strategies.

## 3. System Architecture

The system consists of the following main components:

1. **Dataset Processing:** Data cleaning, preprocessing, and feature preparation.
2. **Machine Learning:** Random Forest classification and probability estimation.
3. **Monitoring Environment:** A Gymnasium-based environment that simulates examination monitoring.
4. **Deep Reinforcement Learning:** A DQN agent that learns monitoring and review decisions.
5. **Evaluation:** Comparison with random and classifier-score baseline strategies.

## 4. Technologies Used

- Python
- Jupyter Notebook
- Pandas and NumPy
- Scikit-learn
- PyTorch
- Gymnasium
- Matplotlib and Seaborn

## 5. Dataset

The project uses the Mendeley dataset:

**Students suspicious behaviors detection dataset for AI-powered online exam proctoring**

Source: https://data.mendeley.com/datasets/39xs8th543/1

The dataset is used for developing and evaluating the suspicious-behavior classification component.

Note: The dataset itself is not included in this repository.

## 6. Machine Learning Component

A Random Forest classifier is used to estimate the probability of suspicious behavior.

The model achieved the following results on the held-out test set:

| Metric | Result |
|---|---:|
| Accuracy | 99.45% |
| Precision | 99.80% |
| Recall | 99.02% |
| F1-score | 99.41% |
| ROC-AUC | 99.92% |

These results are from the project evaluation split. Generalization limitations and possible feature leakage must be considered when interpreting performance.

## 7. Reinforcement Learning Component

The project uses a Deep Q-Network (DQN) agent.

The agent learns to select among five actions:

1. Routine monitoring
2. Prioritize observation
3. Closer inspection
4. Request human review
5. Return to routine monitoring

The environment models limited review capacity, delayed human reviews, and a priority queue.

## 8. Evaluation Results

The held-out evaluation produced the following results:

| Strategy | Reviews | Correct Reviews | Precision | Recall |
|---|---:|---:|---:|---:|
| DQN | 101 | 96 | 95.05% | 18.86% |
| Classifier-score baseline | 108 | 89 | 82.41% | 17.49% |
| Random baseline | Variable | Variable | 47.19%* | 10.05% |

*Random baseline precision is the mean across repeated evaluation trials.

The DQN achieved high review precision, but its recall remained low. Therefore, it should be considered a selective review-prioritization approach, not a complete cheating-detection solution.

## 9. Project Structure

```text
Exam-RL-Surveillance/
│
├── notebooks/
│   ├── 01_data_preprocessing.ipynb
│   ├── 02_machine_learning.ipynb
│   └── 03_delayed_review_environment.ipynb
│
├── models/
│   └── (model checkpoints excluded from Git)
│
├── data/
│   └── (datasets excluded from Git)
│
├── README.md
└── .gitignore
```

Adjust the notebook names and folders to match the actual repository structure.

## 10. Limitations

- The system depends on the quality and representativeness of the dataset.
- High classification performance does not guarantee generalization to real examination environments.
- The DQN agent achieved low suspicious-case recall.
- Human review is still necessary before making decisions about student misconduct.
- Further validation is needed in real-world examination settings.

## 11. Future Improvements

- Test with additional examination datasets.
- Improve the DQN reward design and policy performance.
- Investigate better review-prioritization methods.
- Evaluate the system under different review-capacity constraints.
- Develop a real-time monitoring interface.
- Conduct additional tests to assess generalization and fairness.

## 12. Author

**Yonas Habtamu**

Debre Berhan University

## 13. License

A license has not yet been selected for this project.