For convenience's (and transparency's) sake, I include the accuracy of the different models I'm testing here so that I don't have to run leave one out cross-validation (LOOCV) every time.

# Linear regression
## Attempt 1: Doesn't include fundraising numbers, as we don't have those data yet.
* LOOCV RMSE: 

|                 Region |        n |   LPC |   CPC |   NDP |  Green |     Bloc|
|------------------------|----------|-------|-------|-------|--------|---------|
|  Canada                |      924 |0.0480 |0.0538 |0.0488 |0.0232  |   0.0200|

* LOOCV RMSE by region:

|                 Region |        n |   LPC |   CPC |   NDP |  Green |     Bloc|
|------------------------|----------|-------|-------|-------|--------|---------|
|  Alberta               |       84 |0.0273 |0.0442 |0.0328 |0.0158  |         |
|  Atlantic              |       96 |0.0763 |0.0954 |0.0772 |0.0369  |         |
|  British Columbia      |      108 |0.0474 |0.0367 |0.0423 |0.0422  |         |
|  Ontario               |      318 |0.0422 |0.0350 |0.0381 |0.0179  |         |
|  Prairie               |       84 |0.0576 |0.0360 |0.0636 |0.0145  |         |
|  Quebec                |      225 |0.0408 |0.0654 |0.0472 |0.00957 |0.0403   |
|  The frigid northlands |        9 |0.0684 |0.0568 |0.0664 |0.0421  |         |

![](https://github.com/thisismactan/Canada-2019/blob/master/Output/Model%20graphs/linear_model_errors_region.png)

* LOOCV RMSE by year:

|          Election year |        n |   LPC |   CPC |   NDP |  Green |     Bloc|
|------------------------|----------|-------|-------|-------|--------|---------|
|  2006                  |      308 |0.0403 |0.0537 |0.0325 |0.0122  |0.0197   |
|  2008                  |      308 |0.0545 |0.0627 |0.0544 |0.0263  |0.0193   |
|  2011                  |      308 |0.0481 |0.0432 |0.0559 |0.0279  |0.0209   |

![](https://github.com/thisismactan/Canada-2019/blob/master/Output/Model%20graphs/linear_model_errors_years.png)

# Random forest
## Attempt 1: Default options.
* Predictors: National/regional popular vote share, lagged district/national/regional vote share, campaign contributions,
fraction of campaign contributions, whether province is Quebec or not.
* LOOCV RMSE: 

|                 Region |        n |   LPC |   CPC |   NDP |  Green |     Bloc|
|------------------------|----------|-------|-------|-------|--------|---------|
|  Canada                |      924 |0.0482 |0.0547 |0.0466 |0.0199  |   0.0203|

* LOOCV RMSE by region:

|                 Region |        n |   LPC |   CPC |   NDP |  Green |     Bloc|
|------------------------|----------|-------|-------|-------|--------|---------|
|  Alberta               |       84 |0.0291 |0.0510 |0.0278 |0.0169  |         |
|  Atlantic              |       96 |0.0706 |0.0877 |0.0757 |0.0263  |         |
|  British Columbia      |      108 |0.0502 |0.0431 |0.0462 |0.0363  |         |
|  Ontario               |      318 |0.0414 |0.0367 |0.0364 |0.0172  |         |
|  Prairie               |       84 |0.0575 |0.0460 |0.0539 |0.0138  |         |
|  Quebec                |      225 |0.0448 |0.0650 |0.0442 |0.00865 |0.0411   |
|  The frigid northlands |        9 |0.0743 |0.0728 |0.0787 |0.0297  |         |

![](https://github.com/thisismactan/Canada-2019/blob/master/Output/Model%20graphs/rf_errors_region.png)

* LOOCV RMSE by year:

|          Election year |        n |   LPC |   CPC |   NDP |  Green |     Bloc|
|------------------------|----------|-------|-------|-------|--------|---------|
|  2006                  |      308 |0.0418 |0.0593 |0.0298 |0.0122  |0.0215   |
|  2008                  |      308 |0.0557 |0.0606 |0.0534 |0.0236  |0.0209   |
|  2011                  |      308 |0.0461 |0.0422 |0.0527 |0.0221  |0.0184   |

![](https://github.com/thisismactan/Canada-2019/blob/master/Output/Model%20graphs/rf_errors_year.png)

## Attempt 2: Default options.
* Predictors: National/regional popular vote share, lagged district/national/regional vote share, campaign contributions,
fraction of campaign contributions, whether province is Quebec or not, *population and population growth rate*.
* LOOCV RMSE: 

|                 Region |        n |   LPC |   CPC |   NDP |  Green |     Bloc|
|------------------------|----------|-------|-------|-------|--------|---------|
|  Canada                |      924 |0.0483 |0.0541 |0.0459 |0.0199  |   0.0198|

* LOOCV RMSE by region:

|                 Region |        n |   LPC |   CPC |   NDP |  Green |     Bloc|
|------------------------|----------|-------|-------|-------|--------|---------|
|  Alberta               |       84 |0.0282 |0.0493 |0.0284 |0.0168  |         |
|  Atlantic              |       96 |0.0722 |0.0855 |0.0749 |0.0224  |         |
|  British Columbia      |      108 |0.0508 |0.0440 |0.0440 |0.0361  |         |
|  Ontario               |      318 |0.0409 |0.0365 |0.0365 |0.0171  |         |
|  Prairie               |       84 |0.0575 |0.0464 |0.0533 |0.0139  |         |
|  Quebec                |      225 |0.0452 |0.0646 |0.0425 |0.00850 |0.0401   |
|  The frigid northlands |        9 |0.0714 |0.0686 |0.0800 |0.0321  |         |

![](https://github.com/thisismactan/Canada-2019/blob/master/Output/Model%20graphs/rf_pop_errors_region.png)

* LOOCV RMSE by year:

|          Election year |        n |   LPC |   CPC |   NDP |  Green |     Bloc|
|------------------------|----------|-------|-------|-------|--------|---------|
|  2006                  |      308 |0.0423 |0.0592 |0.0295 |0.0123  |0.0212   |
|  2008                  |      308 |0.0557 |0.0587 |0.0521 |0.0235  |0.0205   |
|  2011                  |      308 |0.0460 |0.0426 |0.0522 |0.0220  |0.0177   |

![](https://github.com/thisismactan/Canada-2019/blob/master/Output/Model%20graphs/rf_pop_errors_year.png)

## Attempt 3: 10-fold cross-validation to tune `mtry` parameter (number of predictors used for each tree).
* Predictors: National/regional popular vote share, lagged district/national/regional vote share, campaign contributions, fraction of campaign contributions, whether province is Quebec or not, population growth rate, *percent over 65, percent with a university certificate or degree, percent female, and percent visible minority.*
* 10-fold cross-validation found that the best values for `mtry` were 9 for the Liberals and Conservatives, 8 for the NDP, 17 for the Greens, and 12 for the Bloc.
* LOOCV RMSE: 

|                 Region |        n |   LPC |   CPC |   NDP |  Green |     Bloc|
|------------------------|----------|-------|-------|-------|--------|---------|
|  Canada                |      924 |0.0466 |0.0527 |0.0451 |0.0191  |   0.0203|

* LOOCV RMSE by region:

|                 Region |        n |   LPC |   CPC |   NDP |  Green |     Bloc|
|------------------------|----------|-------|-------|-------|--------|---------|
|  Alberta               |       84 |0.0274 |0.0466 |0.0279 |0.0176  |         |
|  Atlantic              |       96 |0.0680 |0.0873 |0.0736 |0.0265  |         |
|  British Columbia      |      108 |0.0489 |0.0435 |0.0433 |0.0323  |         |
|  Ontario               |      318 |0.0402 |0.0360 |0.0362 |0.0166  |         |
|  Prairie               |       84 |0.0564 |0.0448 |0.0540 |0.0138  |         |
|  Quebec                |      225 |0.0427 |0.0604 |0.0404 |0.00883 |0.0411   |
|  The frigid northlands |        9 |0.0721 |0.0731 |0.0814 |0.0326  |         |

![](https://github.com/thisismactan/Canada-2019/blob/master/Output/Model%20graphs/rf_demographics_errors_region.png)

* LOOCV RMSE by year:

|          Election year |        n |   LPC |   CPC |   NDP |  Green |     Bloc|
|------------------------|----------|-------|-------|-------|--------|---------|
|  2006                  |      308 |0.0403 |0.0570 |0.0297 |0.0124  |0.0218   |
|  2008                  |      308 |0.0529 |0.0572 |0.0516 |0.0231  |0.0208   |
|  2011                  |      308 |0.0456 |0.0427 |0.0505 |0.0201  |0.0181   |

![](https://github.com/thisismactan/Canada-2019/blob/master/Output/Model%20graphs/rf_demographics_errors_year.png)

## Attempt 4: Attempt 3 with some pruning of features.
* See code for values of `mtry` and predictors.
* LOOCV RMSE: 

|                 Region |        n |   LPC |   CPC |   NDP |  Green |     Bloc|
|------------------------|----------|-------|-------|-------|--------|---------|
|  Canada                |      924 |0.0198 |0.0222 |0.0195 |0.0079  |   0.0084|

* LOOCV RMSE by region:

|                 Region |        n |   LPC |   CPC |   NDP |  Green |     Bloc|
|------------------------|----------|-------|-------|-------|--------|---------|
|  Alberta               |       84 |0.0121 |0.0202 |0.0120 |0.0075  |         |
|  Atlantic              |       96 |0.0289 |0.0347 |0.0327 |0.0085  |         |
|  British Columbia      |      108 |0.0214 |0.0186 |0.0182 |0.0148  |         |
|  Ontario               |      318 |0.0170 |0.0156 |0.0156 |0.0071  |         |
|  Prairie               |       84 |0.0233 |0.0186 |0.0229 |0.0057  |         |
|  Quebec                |      225 |0.0181 |0.0262 |0.0178 |0.0037  |0.0169   |
|  The frigid northlands |        9 |0.0299 |0.0289 |0.0314 |0.0116  |         |

![](https://github.com/thisismactan/Canada-2019/blob/master/Output/Model%20graphs/rf2_demographics_errors_region.png)

## Attempt 5: A simplified model that can be run without fundraising data.
* See code for values of `mtry` and predictors.
* LOOCV RMSE: 

|                 Region |        n |   LPC |   CPC |   NDP |  Green |     Bloc|
|------------------------|----------|-------|-------|-------|--------|---------|
|  Canada                |      924 |0.0221 |0.0252 |0.0208 |0.0109  |   0.0085|

* LOOCV RMSE by region:

|                 Region |        n |   LPC |   CPC |   NDP |  Green |     Bloc|
|------------------------|----------|-------|-------|-------|--------|---------|
|  Alberta               |       84 |0.0146 |0.0247 |0.0140 |0.0084  |         |
|  Atlantic              |       96 |0.0326 |0.0380 |0.0355 |0.0164  |         |
|  British Columbia      |      108 |0.0225 |0.0209 |0.0200 |0.0212  |         |
|  Ontario               |      318 |0.0190 |0.0172 |0.0158 |0.0079  |         |
|  Prairie               |       84 |0.0262 |0.0207 |0.0246 |0.0070  |         |
|  Quebec                |      225 |0.0204 |0.0307 |0.0187 |0.0037  |0.0171   |
|  The frigid northlands |        9 |0.0315 |0.0284 |0.0324 |0.0152  |         |

![](https://github.com/thisismactan/Canada-2019/blob/master/Output/Model%20graphs/rf_simple_errors_region.png)

* LOOCV RMSE by year:

|          Election year |        n |   LPC |   CPC |   NDP |  Green |     Bloc|
|------------------------|----------|-------|-------|-------|--------|---------|
|  2006                  |      308 |0.0172 |0.0242 |0.0124 |0.0051  |0.0089   |
|  2008                  |      308 |0.0225 |0.0240 |0.0224 |0.0089  |0.0086   |
|  2011                  |      308 |0.0193 |0.0178 |0.0220 |0.0091  |0.0075   |

![](https://github.com/thisismactan/Canada-2019/blob/master/Output/Model%20graphs/rf_simple_errors_year.png)

# Gradient boosting
## Attempt 1: Uses 77-fold cross-validation to tune hyperparameters.
* Predictors: National/regional popular vote share, lagged district/national/regional vote share, campaign contributions,
fraction of campaign contributions, whether province is Quebec or not, population and population growth rate.
* Something clearly awful has happened with the Bloc. (Turns out this was a data error.)
* LOOCV RMSE: 

|                 Region |        n |   LPC |   CPC |   NDP |  Green |     Bloc|
|------------------------|----------|-------|-------|-------|--------|---------|
|  Canada                |      924 |0.0495 |0.0544 |0.0481 |0.0205  |   0.0174|

* LOOCV RMSE by region:

|                 Region |        n |   LPC |   CPC |   NDP |  Green |     Bloc|
|------------------------|----------|-------|-------|-------|--------|---------|
|  Alberta               |       84 |0.0356 |0.0572 |0.0290 |0.0153  |         |
|  Atlantic              |       96 |0.0736 |0.0904 |0.0778 |0.0267  |         |
|  British Columbia      |      108 |0.0533 |0.0427 |0.0472 |0.0377  |         |
|  Ontario               |      318 |0.0433 |0.0387 |0.0379 |0.0185  |         |
|  Prairie               |       84 |0.0616 |0.0402 |0.0596 |0.0128  |         |
|  Quebec                |      225 |0.0399 |0.0592 |0.0418 |0.00892 |0.0457   |
|  The frigid northlands |        9 |0.0799 |0.0962 |0.0103 |0.0264  |         |

![](https://github.com/thisismactan/Canada-2019/blob/master/Output/Model%20graphs/xgb_errors_region.png)

* LOOCV RMSE by year:

|          Election year |        n |   LPC |   CPC |   NDP |  Green |     Bloc|
|------------------------|----------|-------|-------|-------|--------|---------|
|  2006                  |      308 |0.0415 |0.0586 |0.0343 |0.0119  |0.0200   |
|  2008                  |      308 |0.0531 |0.0583 |0.0538 |0.0229  |0.0190   |
|  2011                  |      308 |0.0530 |0.0454 |0.0536 |0.0244  |0.0119   |

![](https://github.com/thisismactan/Canada-2019/blob/master/Output/Model%20graphs/xgb_errors_years.png)