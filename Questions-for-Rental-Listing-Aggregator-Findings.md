# Aggregator Questions

* How many land on a day? _Or stated as_: How many listings are recorded on when the aggregator process runs?
> * How many of those listings were also in the prior week?
> * How many of those listings were not in the prior week? 
> * What day/time is aggregator set to run
* How many land in a week?
> * Do any listings get recorded outside of the day aggregator is kicked off?
> * How many distinct records are newly posted to craigslist each week?
> * How many distinct records were posted in a prior week, but seen in the aggregator the week after?
* Logic for slack app?
> * Where is this logic located?
> * Is the intention and logic written to just share all listings captured in one day's run?
> * Why does the slack not match the postgres query? /Why doesn't the Slack bot count match a count of last_seen from a single day when the aggregator ran?
* Is there cleaning that happens before or during  the aggregator?

## Calls Made to Craigslist and Processing of Listings
Fetches results from Craigslist using the url: [https://boston.craigslist.org/jsonsearch/apa?map=1](https://boston.craigslist.org/jsonsearch/apa?map=1)
This returns approx 1500~ results that consist of individual listings and `GeoCluster` records which are groupings of listings
<img width="1032" alt="Screen Shot 2022-04-05 at 2 47 58 PM" src="https://user-images.githubusercontent.com/12685178/161828335-f9fb27c0-e0e7-4907-9cc8-95c8bc2254b3.png">

For each of the results if there is a result that is a `GeoCluster` it makes another request to that URL to get the listings associated with that `GeoCluster`
<img width="989" alt="Screen Shot 2022-04-05 at 2 48 53 PM" src="https://user-images.githubusercontent.com/12685178/161828361-45dac1c0-20bd-4a49-b87f-cd3e177ea5ec.png">

## What day/time is aggregator set to run the following cron job
```3 0 * * 3  cd /opt/rental-listing-aggregator/current && RACK_ENV=production /usr/share/rvm/wrappers/ruby-2.7.1/bundle exec rake scraper:scrape 2>&1 | /usr/bin/logger -t rental_listing_aggregator```
The first record was created at "2022-04-06 04:03" the last was entered at "2022-04-06 12:01"
There is a 4 hour time difference between rental-listings.mapc.org and pg.mapc.org. Which accounts for the creation date time difference. So the create date should show that this runs between approx 12AM and 6AM. The number of results is reported at 1AM and since the results finish running at 6AM that result set would change numbers.

## Document of progress
Request is made to CL
  Request Returned
    Result count reported from Request to Slack
    Results pushed to postgres
      Individual listings pushed directly to postgres
      Geoclustered listings require extra call that return a subset of individual listing that are then pushed to postgres


## Goals of FY22 Digital Tasks
The intention is to identify listing counts & avg price by bedroom at different stages of the rental listing analysis process. Ideally, we would be able to produce a Sankey like diagram that identifies the interventions and subsequent listing count and avg price by bedroom 
![image](https://user-images.githubusercontent.com/2421382/162043882-093425e6-4b5c-46dd-ae89-084d1d444e6b.png)

We will then use this understanding and data to test new interventions, previously developed with BU Spark students.

**As listed in the FY22 Scope**
_Substantiation of BU SPARK process methods:_ As part of MAPC’s collaboration with Computer Science students at the University of Boston, through a program called SPARK, the students have identified new methods for improving the deduplication process and validation of bedroom counts and non-full unit rental in the listings data. This task is to validate improvements for potential incorporation in to the rental listing processing system. 

**Notes/Quotes**
_Cliff – this is a priority _
_Ryan – output is a grid of methods/code/counts _
_Sherry – we don’t have a data analyst or GIS person, so any help from MAPC to identify trends is helpful. We have questions about trends on certain topics—we can share those questions with MAPC for help answering them. _



