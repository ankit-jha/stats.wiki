**Precision(P) measures "Of all the samples we classified as true how many are actually true or ability of a classification model to return only relevant instances?"**

Precision is how many of the returned hits were true positive i.e. how many of the found were correct hits.

Precision=(TruePositives)/(TruePositives+FalsePositives)

Precision=(TruePositives)/(totalsamplesyourclassifierrecognizedaspositive)

**Recall(R) measures "Of all the actual true samples how many did we classify as true or the ability of a classification model to identify all relevant instances?"**

Recall literally is how many of the true positives were recalled (found), i.e. how many of the correct hits were found.

Recall=(TruePositives)/(TruePositives+FalseNegatives)

Recall=(TruePositives)/(totalactualpositives)

Recall is same as sensitivity

**Accuracy**

Accuracy=(TruePositives+TrueNegatives)/(TruePositives+FalsePositives+TrueNegatives+FalseNegatives)

Accuracy=(totalsamplesyourclassifierrecognizedcorrectly)/(totalsamplesyourclassified)

**F1 Score**

F1 = 2∗P∗R/(P+R) (Harmonic Mean)

**We use the harmonic mean instead of a simple average because it punishes extreme values.**
**It's a single metric that combines recall and precision using the harmonic mean**


[Understanding](https://towardsdatascience.com/beyond-accuracy-precision-and-recall-3da06bea9f6c)

[Sensitivity And Specificity](https://www.differencebetween.com/difference-between-sensitivity-and-vs-specificity/)