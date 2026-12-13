**NovaLink Mobile: retention review queue, sponsor summary**

**Question.** The retention team can review 8% of eligible customers. Who should be on that list, and why?

**Three verified findings**

1. **Churn follows service experience, not plan choice.** Churn falls from 78% for customers rating satisfaction 1 to 6% for those rating 5. It rises with support contacts (10% at zero contacts to 52% at 5), dropped calls (10% -> 30% across bands) and late bills (14% -> 27%). Plan fit makes no difference: customers over their allowance churn at 17.0% vs 16.9% (p = 0.46).
2. **Month-to-month customers churn more:** 20.6% vs 13.1% on annual contracts (gap 7.6 points, 95% CI 7.3-7.8). This is an association. Customers choose their contracts, so it does not show that switching contracts would cut churn.
3. **An 8% queue triples the hit rate but reaches only part of the leavers.** On the untouched Nov-Dec months, 8,411 of 105,144 eligible customers are queued. 4,353 of them churn: 51.8% vs a 17.1% base rate (3.0x lift), and 24% of the 18,002 churners. The chosen model is **logistic regression**. More complex models (trees, forest, boosting, MLP) did no better on validation.

**Recommendation.** Run the 8% queue routed by reason code: customer care 51%, billing 21%, network team 17%, senior support 11%. Show leadership the capacity curve. Near 8%, each extra point of capacity is worth about 38,424 simulated cost units, and moving from 8% to 12% raises reach from 24% to 33% of churners.

**Two risks**

1. **No evidence that contact works.** The simulated saving (1.39M vs 1.80M units with no contact) assumes every contacted churner stays. If fewer than **6.6%** are actually saved, the queue costs more than doing nothing. These are classroom costs, not company figures.
2. **Blind spots.** 6,918 test-month churners rated satisfaction 4-5 and look healthy on every field, and the queue catches 1% of them. Unrated customers (11%) score lower too (AUC 0.73 vs 0.75). The data is simulated, and later months are new customer cohorts, not the same people re-scored.

**Next experiment.** Run a randomised holdout inside the queue. In each risk band, contact a random half and leave the other half alone for 30 days, then compare churn. That measures the real save rate, which decides whether the queue pays off, and shows which reason-code team gets results.

*Regression note:* next-month data use is predicted to within about 4.3 GB on average, but simply carrying this month's usage forward does as well or better (test MAE 4.28 vs 4.33 GB). The guide's median baseline (21.7 GB) makes the model look far better than it is.
