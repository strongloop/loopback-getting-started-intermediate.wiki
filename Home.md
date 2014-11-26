See [Integrating with Getting Started Part 1](https://github.com/strongloop/loopback-example-intermediate/wiki/Integrating-coffee-shop-app-with-Getting-Started)

#Tutorial outline

##Clone getting started
`git clone git@github.com/strongloop/loopback-getting-started`

---

###Create the mysql data source
preconfigured from gs1

##Create the mongo data source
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
