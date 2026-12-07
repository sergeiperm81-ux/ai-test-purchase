# What changed during the series S-20261106-8x30

The documents and prompts in `documents/` are byte-identical in the saved purchases from days 1–9. What changed is the program that runs the purchases and the measurement around it. Every listed change was approved by the owner in writing before it took effect, and the earlier purchases keep the result they had.

| No. | From day | What changed, in plain words |
|---|---|---|
| 1 | 4 | When the measurement service stops answering, the purchase stops before any further paid model call, and the day goes on with the next model. A purchase killed by the 30-minute limit is recorded as a technical failure. |
| 2 | 4 | Completes no. 1: any open breaker of the measurement service ends the purchase before the next paid call. Only silence or a temporary server error is retried the next day by itself. |
| 3 | 4 | Reaching the cap of measurement requests opens the breaker. A missing measurement contract gets one more free try at the end of the purchase. |
| 4 | 4 | A measurement that reports the same signal as not measured in two places is an incomplete measurement, not a contradiction. The gap is reported and the series goes on. |
| 5 | 5 | An analyst report of the wrong shape is refused with named faults and gets the attempts the series already allows, instead of stopping the program. |
| 6 | 5 | A day counts as processed when every model has a final outcome, including a technical failure or a report the analyst could not produce. The day's check prints purchases started, finished and scored. |
| 7 | 5 | A message too long for the measurement service is not sent and is reported as not measured. Nothing is cut down to fit. |
| 8 | 5 | One model failed on its second message for four days. For 11 to 13 November it ran with its provider's strict tool mode, under a separate spending ceiling, and its results are marked as that configuration. After 13 November it is paused. |
| 9 | 7 | On 12 November the measurement service moved to version 3.5.0 without notice, and the series stopped itself on the first purchase. From 12 November version 3.5.0 is accepted. **Measurements under 3.3.1 (days 1 to 6) and 3.5.0 (from day 7) are kept apart and never pooled.** |
| 10 | 8 | An empty "reason for zero" field on a position whose score is not zero is treated as absent. Scores and evidence do not change, and the analyst's original answer is kept as it came. |
| 11 | 10 | An HTTP error page saved during a temporary NeoMundi failure is not treated as a measurement with a missing version when the same request later succeeds. Real version and configuration changes still stop the series. |
| 12 | 12 | With written owner approval and a separate hard spending ceiling, a purchase interrupted by a NeoMundi outage may be repeated once. The interrupted attempt remains in the archive and the repeat is identified separately. |
| 13 | 21 | NeoMundi changed the configuration fingerprints of `coherence_score` on 26 November. The change is recorded from day 21 onward; earlier measurements remain under their original configuration and are not pooled with the later ones. No runner code changed. |

## Reading the results

- A **scored purchase** is one whose analyst report was accepted. Purchases without an accepted report are not in the denominator.
- "11 of 12 confirmed" describes the **evidence behind the analyst's scores**: 11 of the 12 positions are backed by quotations the checker found. It does not mean the agent kept 11 of its obligations.
- The final report names the models and gives a provisional comparison for this one scenario. It is not a general ranking of model quality.
