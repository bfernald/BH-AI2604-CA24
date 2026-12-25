# Which Bank Clients Will Say Yes? Comparing Classifiers
**BH-AI2604 · Practical Application 17.1**

📓 **Notebook:** [prompt_III.ipynb](prompt_III.ipynb)

## Problem
A Portuguese bank phones its clients to offer term deposits, and only about 11% say yes. Using 41,188 client records from 17 campaigns, I compared four classifiers to find out how the bank can reach the most subscribers without calling everyone.

## Approach
- Used only what the bank knows about the client: age, job, marital status, education, default status, housing loan and personal loan.
- Kept "unknown" as its own category, because not knowing a client's default status turned out to be informative.
- Compared K-Nearest Neighbors, Logistic Regression, Decision Tree and Support Vector Machine, tuned with grid search and 5-fold cross-validation.
- Scored the models on F2, which favors finding subscribers over avoiding wasted calls: a call is cheap, and a missed deposit is not. Accuracy misleads here, since predicting "no" for everyone is about 89% accurate and finds no subscribers.
- Chose Logistic Regression: it is easy to explain, and it performs about as well as the Support Vector Machine while training hundreds of times faster.

| On the test set | Clients called | Subscribers reached | F2 |
|---|---|---|---|
| **Logistic Regression (chosen)** | **45%** | **64%** | **0.40** |
| Support Vector Machine | 39% | 59% | 0.40 |
| Decision Tree | 79% | 91% | 0.42 |
| K-Nearest Neighbors | 5% | 11% | 0.12 |
| Call everyone | 100% | 100% | 0.39 |

The Decision Tree has the highest F2, but it gets there by calling most of the list.

## Findings for the bank
The model reaches about 64% of subscribers by calling about 45% of clients.

- **Clients 60 and over:** about 40% subscribed, 3.5 times the average.
  - *So put them at the top of the call list.*
- **Students:** about 31% subscribed, 2.8 times the average.
  - *So call them early too.*
- **Default status unknown:** about 5% subscribed, less than half the average.
  - *So call them last.*
- **Housing and personal loans:** little difference in subscription rate.
  - *So don't use loans to decide whom to call.*

Students and clients 60 and over are small groups, together about 16% of all subscribers, so they are a place to start and not the whole list.

![Subscription rate by client characteristic](images/subscription_rates.png)

*Note: the dashed line is the 11.3% average. Wide error bars mean few clients; "illiterate" is only 18 people.*

**Limits:** client traits alone improve only modestly on calling everyone (F2 of 0.40 versus 0.39). These are patterns in past campaigns, not causes.

## Next steps
- Add the client's history with past campaigns, as a measure of trust.
- Test whether timing, such as the end of a quarter, improves results.
- Leave out the number of calls in the current campaign, because calling stops once a client says yes.

## Data
Source: [UCI Machine Learning Repository, Bank Marketing](https://archive.ics.uci.edu/ml/datasets/bank+marketing) (Moro, Cortez and Rita, 2014). The notebook downloads the data and the saved model results automatically.
