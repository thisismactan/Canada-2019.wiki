For convenience's (and transparency's) sake, I include the accuracy of the different models I'm testing here so that I don't have to run leave one out cross-validation (LOOCV) every time.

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

![Overall distribution of errors by party and region.](https://github.com/thisismactan/Canada-2019/blob/master/Miscellanea/Model%20graphs/rf_errors_region.png)

* LOOCV RMSE by year:

|          Election year |        n |   LPC |   CPC |   NDP |  Green |     Bloc|
|------------------------|----------|-------|-------|-------|--------|---------|
|  2006                  |      308 |0.0418 |0.0593 |0.0298 |0.0122  |0.0215   |
|  2008                  |      308 |0.0557 |0.0606 |0.0534 |0.0236  |0.0209   |
|  2011                  |      308 |0.0461 |0.0422 |0.0527 |0.0221  |0.0184   |

![Overall distribution of errors by party and year.](https://github.com/thisismactan/Canada-2019/blob/master/Miscellanea/Model%20graphs/rf_errors_year.png)
