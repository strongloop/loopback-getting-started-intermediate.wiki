See [Integrating with Getting Started Part 1](https://github.com/strongloop/loopback-example-intermediate/wiki/Integrating-coffee-shop-app-with-Getting-Started)

#Tutorial outline
Coffee shop reviews is a website that is used to post reviews on coffee shops,
like a yelp for coffee shops.

Data will be persisted to two different datasources. Reviewers will be stored in
in a mysql database (msql datasource), while coffee shops and reviews will be
stored in a mongodb database (mongodb datasource).

Data consists of 3 different entities:
- coffee shop
- review
- reviewer

---

##clone getting started
`git clone git@github.com/strongloop/loopback-getting-started`

---

##create the mysql data source
preconfigured from gs1

##create the mongo data source
`slc loopback:datasource mongoDs`
npm install --save loopback-connector-mongodb

---

##define coffee shop model
already defined from gs1
`slc loopback:model CoffeeShop`

##define review model
`slc loopback:model Review`
datasource|mongoDs

|name    |type  |required|
|--------|------|--------|
|date    |date  |y       |
|rating  |number|n       |
|comments|string|y       |

##define reviewer model
`slc loopback:model Reviewer`
datasource = mongoDs

---
