**Precision(P) measures "Of all the samples we classified as true how many are actually true or ability of a classification model to return only relevant instances?"**


Precision=(TruePositives)/(TruePositives+FalsePositives)

Precision=(TruePositives)/(totalsamplesyourclassifierrecognizedaspositive)

**Recall(R) measures "Of all the actual true samples how many did we classify as true or the ability of a classification model to identify all relevant instances?"**

Recall=(TruePositives)/(TruePositives+FalseNegatives)

Recall=(TruePositives)/(totalactualpositives)


F = 2∗P∗R/(P+R) (Harmonic Mean)
**We use the harmonic mean instead of a simple average because it punishes extreme values.**
**single metric that combines recall and precision using the harmonic mean**


[Understanding](https://towardsdatascience.com/beyond-accuracy-precision-and-recall-3da06bea9f6c)