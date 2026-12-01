# Lab 7 Submission – Service-Ticket Escalation

| Item | Location |
|---|---|
| Reproducible notebook (executed; data audit, split, CV, tuning, test) | `Lab7_Escalation_Models.ipynb` |
| CV comparison table (mean ± SD, F1 and ROC-AUC) | `outputs/cv_comparison.csv` |
| Search spaces and selected hyperparameters | `outputs/search_spaces_and_selected.csv` |
| Final test metrics and confusion matrix | `outputs/test_metrics.json`, `outputs/confusion_matrix.png` |
| Extra check: shallow trees (CV only) | `outputs/shallow_tree_check.csv` |
| 400–600 word recommendation | `recommendation.md` |
| Data | `data/_classification_escalation.csv` |

Run: `pip install -r requirements.txt` then `jupyter nbconvert --to notebook --execute Lab7_Escalation_Models.ipynb` from this folder (about 5 minutes). Seed: 42.
