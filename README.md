# Naive Bayes Classifier for User Ratings (Python)

A Gaussian Naive Bayes model that classifies users from their ratings of news articles, evaluated with train/test accuracy and a ROC curve. It uses the same dataset as the [logistic regression project](https://github.com/raghdafaris/logistic-regression-binary-classification), so the two can be compared directly.

**Author:** [Raghda Al-Taei](https://www.linkedin.com/in/raghda-merry-al-taei-030738120) · M.Sc. Computer Engineering (AI)

## Results

| Model | Train accuracy | Test accuracy |
|---|---|---|
| Naive Bayes (this repo) | 80.31% | 72.50% |
| Logistic regression (L2, tuned) | 95% | **80%** |

![ROC curve](images/NB.png)

**Takeaway:** Naive Bayes assumes each rating is independent of the others. That assumption doesn't hold for correlated user ratings, which is why it trails a tuned logistic regression by 7.5 points on the test set, even though it trains much faster.

Full write-up: [report (PDF)](docs/Naive%20Bayes%20Classifier.pdf)

## How to run

```bash
pip install numpy pandas scipy scikit-learn matplotlib
jupyter notebook "Naive Bayes Classifie.ipynb"
```

The notebook reads `data/Train_data.mat` and `data/Test_Data.mat`.

*Originally built during my M.Sc. in Computer Engineering (AI) at Amirkabir University (2017), revisited and documented in 2024.*

More projects: [github.com/raghdafaris](https://github.com/raghdafaris)
