# Responsible AI: Fairness Audits and AI Vendor Evaluation

**Before a model makes decisions about people, who bears the cost when it's wrong?**

Three pieces of work on the question every enterprise AI deployment eventually hits. Is this model fair? What does making it fairer cost in accuracy? And is the AI tool a vendor is pitching actually validated for the job? Each one ends the way it would in a real company, with a recommendation a non-technical leader can act on.

> From the AI ethics and leadership course in my M.S. in Data, Analytics and Insights at UW-Madison. The insurance data is a teaching dataset provided for the course.

## 1. Auditing an insurance model for bias

[`notebooks/01_fairness_audit_auto_insurance_model.ipynb`](notebooks/01_fairness_audit_auto_insurance_model.ipynb)

**The situation:** An insurer plans to non-renew customers whose predicted claim probability is above 60%. Agents have raised a concern that the model is unfair to blue-collar workers.

**What I found:** The model is not rigged, but its outcomes are unequal, and the reason matters.

- Blue-collar customers really do file claims more often (35% vs. 24%), and the model is well calibrated for both groups. Its predictive power is essentially the same too (AUC 0.80 vs. 0.79).
- Even so, blue-collar customers are flagged for non-renewal at **more than twice the rate** (16.0% vs. 7.2%). Among customers who would *not* have filed a claim, blue-collar workers are wrongly flagged at 6.1% vs. 2.6%.
- No threshold fixes it. When two groups have different base rates, a single cutoff can't equalize error rates and calibration at the same time. This is the same impossibility result behind the COMPAS debate.

![False positive and false negative rates by group across thresholds](images/error_rates_by_group_across_thresholds.png)

**Bottom line for leadership:** Choosing between "equal error rates" and "equal accuracy of flags" is a policy decision, not a modeling one, and someone accountable needs to make it explicitly.

## 2. How much accuracy does fairness cost?

[`notebooks/02_accuracy_fairness_tradeoff_proxy_removal.ipynb`](notebooks/02_accuracy_fairness_tradeoff_proxy_removal.ipynb), building on a starter notebook from the course instructor.

**The question:** Even with job class excluded from the model, other features can stand in for it. I checked every predictor's correlation with blue-collar status and found two proxies: commercial vehicle use (r = 0.43) and years in home (r = −0.25). Then I built and compared six models, removing proxies step by step.

| Model | AUC | Flagging-rate gap (blue-collar minus others) |
|---|---|---|
| Full model | 0.779 | 10.2 points |
| No commercial use | 0.764 | 2.3 points |
| **No top proxies** (recommended) | **0.758** | **0.3 points** |
| Claims and driving record only | 0.686 | 0.3 points |
| Behavioral risk only | 0.695 | 0.2 points |
| Prior claims only | 0.629 | −0.3 points |

![Accuracy vs. fairness across six models](images/accuracy_vs_fairness_six_models.png)

**Recommendation:** Removing the two proxy variables closes almost the entire flagging gap for about two points of AUC. That's a cheap trade, and the one I'd take to underwriting and legal. I'd also flag that a 60% threshold on a 26% base rate barely cancels anyone, so the business case for the policy deserves a second look either way.

## 3. Evaluating an AI hiring vendor

[`memos/ai_hiring_platform_evaluation.md`](memos/ai_hiring_platform_evaluation.md)

A memo from Sales and SE leadership to the head of talent acquisition on whether to adopt an AI hiring platform (HireVue) for AE, SDR and SE hiring at a large enterprise software company. It separates the three kinds of product being sold, because each one needs a different test:

- **Workflow automation** (scheduling, routing): low risk, easy to justify
- **Predictive assessments** (game-based and AI-scored): the real question is criterion validity. Does a score predict quota attainment in complex enterprise sales, or just 90-day retention?
- **AI interviewer and hiring agent:** judged on agent reliability (consistency, robustness, calibration)

**Recommendation:** A constrained SDR pilot with validity data collected at 6 and 12 months. No AI-scored assessments for AE or SE hiring until the vendor can show evidence specific to those roles. The memo ends with five questions the vendor has to answer before any contract gets signed, written the way I'd want a customer to pressure-test my own product.

## Also from this course

For the final project, I designed an AI-assisted quality-scoring system for Sales Engineering CRM records, built to hold up against people gaming it. It has three layers: weighted field compliance, a cross-field quality check trained on a labeled "known good" baseline, and retrospective calibration reviewed quarterly. It also addresses two fairness tensions directly. First, writing fluency can stand in for deal quality, so it scores content markers like a named blocker or a next step, not prose. Second, it uses a separate baseline for each language so non-native English writers aren't penalized. The principle throughout is augmentation over automation: the score informs the manager's read of a deal and never replaces it.

**Stack:** Python, pandas, statsmodels, scikit-learn, seaborn, matplotlib
