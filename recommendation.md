# Recommendation

**Recommendation: use a shallow, class-balanced decision tree (depth 3–4) as a transparent triage aid, not as an automated decision-maker. Do not deploy any of the three models for unattended escalation.**

**Evidence.** On the 800-ticket training set, the tuned models scored almost identically on cross-validated F1: Decision Tree 0.445 ± 0.033, Random Forest 0.438 ± 0.051, Gradient Boosting 0.429 ± 0.038. The gaps are under half a fold standard deviation, so F1 cannot rank them. Under the lab's selection rule (best CV F1) the tree was chosen. On the untouched test set it reached F1 0.432, ROC-AUC 0.612 and recall 0.42 (24 of 57 escalations caught, 30 false positives, 33 false negatives). That test F1 matches the CV estimate, so the protocol was not leaky, but the absolute performance is poor. The models mostly rank tickets only slightly better than chance (test AUC 0.61).

Gradient Boosting had the best ranking quality (CV AUC 0.704 vs 0.629 for the tree) and the smallest train–CV gap (0.175), which makes it the most stable and best-calibrated candidate. Random Forest sat between them but cost the most to tune (177 s for 64 combinations, against 26 s for the tree's 140). The tuned tree overfits clearly: train F1 0.885 against CV 0.445, with 70 leaves. Note also that the best-of-grid CV scores are slightly optimistic, because the same folds chose and scored the winner.

**Interpretability and stability.** The selected tree is deeper than a person can read. A post-hoc CV-only check (section 9) showed that depth-3 and depth-4 trees with minimum leaf size 20 and balanced class weights reach CV F1 of 0.475 and 0.471, higher than every tuned model and with SDs of 0.03 to 0.05. They are also readable as a handful of rules. This check was outside the required grid and the test set was not used for it, so it should be confirmed on fresh data before adoption. Complexity score is the dominant driver in the forest importances (0.40), followed by team experience and customer tenure.

**Error consequences.** A false positive costs a senior agent's time. A false negative costs an unhandled critical ticket. With about 29% escalations, an unweighted model drifts toward predicting "no escalation", which is exactly why the unbalanced shallow trees did poorly (F1 0.25–0.37). Balanced weighting or a lowered probability threshold should be set deliberately from the actual cost ratio.

**If transparent rules are mandatory,** the shallow balanced tree is the only acceptable option. If accuracy of ranking matters more than explanation, Gradient Boosting is preferable for its higher AUC and smaller overfitting gap, at the cost of opacity.

**Next steps.** Collect more tickets, since 1,000 rows limit all three models. Add stronger predictors, because the current features carry little signal. Tune the decision threshold against real false-positive and false-negative costs. Re-validate the shallow tree on new data before use.
