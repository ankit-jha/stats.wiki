Nearest neighbor averaging can be pretty good for small p — i.e. p <= 4 and large-ish N.
• Nearest neighbor belongs to class of smoothing techniques such as kernel and
spline smoothing.
• Nearest neighbor methods can be lousy when p is large.
Reason: the curse of dimensionality. Nearest neighbors
tend to be far away in high dimensions.
• We need to get a reasonable fraction of the N values of yi
to average to bring the variance down—e.g. 10%.
• A 10% neighborhood in high dimensions need no longer be
local, so we lose the spirit of estimating E(Y |X = x) by
local averaging.