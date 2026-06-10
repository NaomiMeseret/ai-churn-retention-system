# Revenue-Weighted Churn Prevention for Company A

This project was built for the GCI World 2026 final assignment. The goal was to use Company A's telecom customer data to find a business problem, build a machine learning model, and turn the analysis into a practical consulting proposal.

I focused on churn prevention, but not just as a normal "predict who will leave" problem. The main idea is that not every churned customer has the same business value. A customer with high monthly revenue should be treated differently from a low-revenue customer, even if both have similar churn risk.

## Project Idea

Company A has a serious churn problem in the provided dataset: about 49.6% of customers churned during the observation window. I built a model that predicts churn probability, then combined the model score with customer revenue to create a retention priority system.

The final proposal is:

> Use churn prediction to identify at-risk customers, then prioritize retention actions for customers with both high churn risk and high revenue value.

## What I Built

- Exploratory data analysis on customer behavior, usage, revenue, equipment age, and service friction
- Feature engineering for churn-related signals such as usage trend, revenue trend, friction score, and revenue per usage
- A baseline Logistic Regression model
- A Random Forest model for churn prediction
- A revenue-risk segmentation matrix
- A business impact calculation for a targeted Tier 1 retention campaign
- A final presentation written as a business proposal, not only a technical report

## Main Results

| Item | Result |
|---|---:|
| Dataset size | 100,000 customers |
| Churn rate | 49.6% |
| Best model | Random Forest |
| AUC-ROC | 0.6691 |
| Accuracy | 0.6186 |
| Precision | 0.6086 |
| Recall | 0.6458 |
| F1 score | 0.6266 |
| Tier 1 customers | 1,726 |
| Tier 1 actual churn rate | 69.4% |
| Base-case annual net benefit | $51,110 |

## Business Recommendation

I divided customers into four groups based on predicted churn risk and monthly revenue:

| Tier | Segment | Recommended Action |
|---|---|---|
| Tier 1 | High risk + high revenue | Personal retention call or targeted offer |
| Tier 2 | Low risk + high revenue | Loyalty engagement and proactive service check |
| Tier 3 | High risk + low revenue | Low-cost automated SMS/app offer |
| Tier 4 | Low risk + low revenue | Standard service |

The most important group is Tier 1. These customers are expensive to lose, so they should receive the highest-priority retention action.

## Repository Files

```text
NaomiMeseret.ipynb        Final executed notebook
NaomiMeseret.pptx        Final presentation deck
build_pptx.js            Script used to generate the presentation
outputs/charts/          Charts generated from the notebook
requirements.txt         Python packages used in the analysis
```

The raw dataset is not included in this repository. To run the notebook locally, place the course-provided data files here:

```text
telecom/Client.csv
telecom/Record.csv
```

## How to Run

Install the Python packages:

```bash
pip install -r requirements.txt
```

Then open the notebook:

```bash
jupyter notebook NaomiMeseret.ipynb
```

The notebook expects the `telecom` folder to contain `Client.csv` and `Record.csv`.

## Notes

The model is not meant to be a perfect churn detector. Its value is in ranking customers by relative risk so that the company can target retention resources more intelligently. Before a full rollout, I would recommend a 30-day pilot campaign and an A/B test to measure actual retention lift.

## References

- Harvard Business Review, *The Value of Keeping the Right Customers*: https://hbr.org/2014/10/the-value-of-keeping-the-right-customers
- Bain & Company, *Prescription for Cutting Costs*: https://media.bain.com/Images/BB_Prescription_cutting_costs.pdf
- scikit-learn Random Forest documentation: https://scikit-learn.org/stable/modules/generated/sklearn.ensemble.RandomForestClassifier.html
- scikit-learn model evaluation documentation: https://scikit-learn.org/stable/modules/model_evaluation.html
- Company A telecom dataset, GCI World 2026 final assignment
