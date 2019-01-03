Here's the basic flow of the forecast process:

![A high-level view of the forecast.](https://github.com/thisismactan/Canada-2019/raw/master/Miscellanea/forecast_flowchart.png)

### Elaborate, please
**1. Data**: The meat of these data is historical **election data** at the precinct level---specifically, I use data from the 2004, 2006, 2008, and 2011 federal elections for model-building. From there it's easy to create election datasets at any level of government---district, provincial, regional, or national. Supplementary data also include candidate-related data and demographic data at the district level.

**2. Modeling**: From these data, I build a predictive model for the election result in each district. Notice that the forecast is fundamentally district-level: it outputs the national forecast by summing up the results in each of the country's 338 parliamentary constituencies.

**3. Polls**: Ultimately, whatever the model looks like, it will largely be based on national polling and regional breakdowns. 

**4. Simulation**: Using the polls (as well as demographic data at the district level) as inputs into the models, I simulate many elections. In each simulated election, I simulate the result in each district and sum up the number of seats won by each party. This has two benefits: one, it ensures that all the parties' seat counts total 338; and two, it allows me to place _probabilistic forecasts_ on each district's result, which will allow for post-election evaluation of the model once the results are in.

**5. Forecast**: By running a large number of simulated elections and counting the number of times each party wins a majority or a plurality of seats in the House of Commons, we obtain probabilities for each outcome. That, together with the simulated distribution of seat counts from the simulated elections, comprises the forecast.

## Sources for raw data
- **Election results data** are downloadable from Elections Canada: http://www.elections.ca/content.aspx?section=ele&lang=e
- **Candidate lists** are also downloadable from Elections Canada, albeit with some mild manual pre-cleaning by me
- **Shapefiles** are also also downloadable from Elections Canada: https://open.canada.ca/data/en/dataset/737be5ea-27cf-48a3-91d6-e835f11834b0 
- **Demographics data** are downloadable from Statistics Canada highlight tables, with some moderate manual pre-cleaning: https://www12.statcan.gc.ca/census-recensement/2016/dp-pd/hlt-fst/index-eng.cfm
- **Polling data** is scraped from polls listed on the Wikipedia articles for the polling in general elections, e.g. https://en.wikipedia.org/wiki/Opinion_polling_in_the_43rd_Canadian_federal_election. National data is directly scraped; provincial data is compiled by hand.