# TR2_customer_retention
Data-driven decision support for customer retention (Olist): early warning, LLM review analysis and human-in-the-loop apps.
Which customers of the Olist marketplace will become dissatisfied (1–2★), why, and how can employees act on it? The system works at two moments, and an employee approves every message:
- **Before the review (proactive):** at the seller's shipping deadline, simple triggers and a LightGBM risk model (with SHAP reasons) select orders for a pre-approved message to the seller and the customer.
- **After the review (reactive):** an LLM (Claude Haiku 5.5) reads the review text and labels the issue type and intent. A routing rule decides who is contacted and with which action, and the LLM drafts the reply.

## Key results (test period, last 20% of orders in time)
- The S2 model (shipping deadline) beats all simple baselines (PR-AUC 0.21 vs 0.12) but not a logistic regression: the value comes from the information available at that moment, not from model complexity.
- The LLM issue labels reach human-level agreement (Claude–humans κ = 0.79 / 0.73; Claude–Gemini κ = 0.83).
- The LLM text score does **not** predict repeat purchase (AUC 0.52), so it is used as expressed satisfaction / intent, not as churn.
- Together the two parts reach **85%** of dissatisfied customers (26% before their review, 59% after) in about **44 minutes of staff time per day**, compared with about 135 minutes to answer the reviews by hand.

## How to run
1. Python 3.11+; cell 1 installs the packages. The versions used are printed in cell 2.
2. **Data:** the Olist dataset is downloaded automatically from Kaggle with `kagglehub` (Olist & Sionek, 2018, CC BY-NC-SA 4.0). It is not included in this repository.
3. **API keys:** set `ANTHROPIC_API_KEY` and `GEMINI_API_KEY` as environment variables, or enter them in the hidden prompt. Keys are never stored in the notebook.
4. **Restart & Run All.** Thanks to the cached labels in `outputs/`, a full run makes no new paid labelling calls (the timing pilot in cell 26 is switched off). The sentence embeddings are not included because of their size; they are recomputed locally on the first run (free, a few minutes).
5. The two apps (cells 40 and 48) open in Gradio. They are prototypes: nothing is actually sent to customers or sellers.

## Notes
- Academic, non-commercial project. The review texts were already anonymised by Olist; only the review text was sent to the LLM services, never order or customer IDs.
- The effect of the messages on ratings or repurchase is not measured. Section 9.3 proposes a randomised experiment for that.
