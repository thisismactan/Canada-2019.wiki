## The importance of pre-registration
More and more, scientific journals are requiring that submissions be *pre-registered*. That is, before conducting a study, the researchers must specify their research question and how they plan to address it, outlining ahead of time the outcomes and relationships they're interested in. This is good academic practice, as it prevents *p*-hacking, which, to paraphrase the eminently quotable economist Ronald Coase, is the practice of "torturing the data until it confesses". Simply due to statistical noise, it's frequently the case that you can find some statistically significant result which may simply be a quirk of your particular sample that isn't applicable to the general population. Needless to say, doing this is not good science.

But academia's current (and heavy) bias toward publishing statistically significant results doesn't discourage this practice; if anything, it encourages it. Pre-registration largely prevents this: by forcing the researcher to focus on a particular outcome or outcomes before collecting any of the data, it limits the amount of torturing the researcher can do to a dataset. 

I'm not trying to answer a research question here. But in the spirit of pre-registration, I'll describe here the diagnostics I'll use to evaluate the forecast's performance after the results are all in. This way, you can be assured that I'm not cherry-picking the diagnostics that make the forecast look good. These diagnostics may be subject to change over the next eight months or so, but they'll be fixed once the writs of election have been issued.

## Post-election diagnostics
### Seat counts
The most politically relevant outcome is simply how many seats each party won. Those are the statistics that determine which party will steer the country through the next five years. Of course, I don't expect the forecast to nail the number of seats, which is why there's a point estimate and a 90% credible interval. If the credible intervals for each party include the actual seat totals, then it's reasonable to say that the forecast was "right". In addition, we may break this up by province or region, although this is less important.

### District-level classification power
Moving to the district level, we also want to know how well the model discriminates between seats that go to each party. For this, I'll use [AUC](https://towardsdatascience.com/understanding-auc-roc-curve-68b2303cc9c5), which maxes out at 1 for a model that perfectly discriminates between classes and bottoms out at 0.5 for a model that doesn't do any better than randomly guessing. The fact that there will almost certainly be four (and likely five) parties winning seats complicates this a little, but not too much.

### Model calibration
Although this is perhaps the least politically relevant, I believe this is the (statistically) most important diagnostic for a probabilistic district-level model. The idea behind model calibration is that, if a model isn't completely certain about an outcome, then it should be "wrong" about that outcome with some probability. This should be reflected in the empirical distribution of cases where the model made errors. More concretely, in the case of our forecast, out of all of the districts where the model was 60 to 70 percent certain of the outcome, the favored party should win about 60 to 70 percent of the time, and a different party should win about 30 to 40 percent of the time.

This can be summarized in a **calibration table**, which pools test cases into bins based on the model's certainty for each test case and computes the percentage of the time the most likely outcome according to the model actually occurred. In a well calibrated model, the empirical probability for each bin should line up fairly well with the average predicted probability in that bin. Here, for example, is the calibration table for the 2018 House elections:

|Prob. bracket|Districts|% right|
|-------------|---------|-------|
|50% - 60%    |19       |73.7%  |
|60% - 70%    |12       |66.7%  |
|70% - 80%    |12       |91.7%  |
|80% - 90%    |25       |96.0%  |
|90% - 95%    |25       |88.0%  |
|95% - 99%    |38       |97.4%  |
|> 99%        |304      |100%   |

The model is well calibrated in high-certainty districts, but less so in the toss-ups and competitive seats. This is more easily visible on a calibration plot that compares the probability bracket to the percent called correctly:

![Model calibration for the 2018 US House elections.](https://github.com/thisismactan/Canada-2019/blob/master/Miscellanea/2018_house_calibration.png)

A well calibrated model should have the points line up close to the 45-degree line. There's still the matter of deciding what probability buckets to use---as you can see, the model calibration alone isn't quite fair to the 2018 forecast, since the number of districts in the competitive buckets is so small. Figuring out which buckets to use will come only after the model's been built and can start producing actual probabilities.