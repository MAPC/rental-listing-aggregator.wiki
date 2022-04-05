# Questions

* How many land on a day?
* How many land in a week?
* Logic for slack app?
* Is there cleaning that happens before or during  the aggregator?
* Why does the slack not match the postgres query?

## Calls Made to Craigslist and Processing of Listings
Fetches results from Craigslist using the url: [https://boston.craigslist.org/jsonsearch/apa?map=1](https://boston.craigslist.org/jsonsearch/apa?map=1)
* this returns approx 1500~ results that consist of individual listings and `GeoCluster` records which are groupings of listings
<img width="1032" alt="Screen Shot 2022-04-05 at 2 47 58 PM" src="https://user-images.githubusercontent.com/12685178/161828335-f9fb27c0-e0e7-4907-9cc8-95c8bc2254b3.png">

For each of the results if there is a result that is a `GeoCluster` it makes another request to that URL to get the listings associated with that `GeoCluster`
<img width="989" alt="Screen Shot 2022-04-05 at 2 48 53 PM" src="https://user-images.githubusercontent.com/12685178/161828361-45dac1c0-20bd-4a49-b87f-cd3e177ea5ec.png">

