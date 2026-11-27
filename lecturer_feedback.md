Andile, there is a lot to like in this capstone.

You removed the 9,587 exact duplicates before splitting, kept description groups together so the same listing can't land in both train and test, and recovered missing brand, model and year from the listing text.

You compared a mean baseline, Ridge and Gradient Boosting using grouped cross-validation, tuned 18 settings and measured the tuning gain (about 2%), and checked what the text-recovery features add (about 22% lower CV error).

Reporting everything in rupees (test MAE about ₹268k, R² 0.67, median error 15%), looking at errors by price band, naming the luxury-car misses and adding prediction intervals is exactly the kind of honest evaluation a good data scientist does.

The report and the 10-slide deck are well structured.
