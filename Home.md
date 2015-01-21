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

They are related to each other in many ways.

- A coffee shop has many reviews
- A coffee shop has many reviewers
- A review belongs to a coffee shop
- A review belongs to a reviewer
- A reviewer has many reviews

As far as the end user is concerned, this is a typical review site that allows them to read reviews.
- guests are only allowed to read reviews
- Any user may register in order to post new reviews
- existing users can view their own reviews
- registered users can edit existing reviews they own
  - they are not allowed to modify the originally chosen coffee shop
- delete existing reviews they own.
- only logged in users can add/edit/delete reviews
- users can log in
- users can log out

Through all these actions, we cover the following topics in addition to GS1 stuff.

- Multiple models
- Multiple data sources (MySQL + MongoDB)
- Relations between the models
- Remote hook
- ACL to protect REST endpoints
- User registration
- User authentication
- Angular SDK (CRUD, user registration, user authentication)
- Angular
- Angular UI router
(missing model hook, but we can probably add that to `loopback-getting-started-3`)

In the end, this app covers enough ground to be considered a basic full stack SPA.

---

```
continuation from gs1
```

##clone getting started
`git clone git@github.com/strongloop/loopback-getting-started`

---

```
datasources
```

##create the mysql data source
preconfigured from gs1

##create the mongo data source
`slc loopback:datasource mongoDs`
npm install --save loopback-connector-mongodb

---

```
models
```

##define coffee shop model
already defined from gs1
`slc loopback:model CoffeeShop`

##define review model
- `slc loopback:model Review`
- datasource = mongoDs
- base = PersistedModel

|name    |type  |required|
|--------|------|--------|
|date    |date  |y       |
|rating  |number|n       |
|comments|string|y       |

##define reviewer model
- `slc loopback:model Reviewer`
- datasource = mongoDs
- base = User
- no properties (as they are all inherited from the base model)

---

```
relations
```

No through models for any relations.

- A coffee shop has many reviews
- A coffee shop has many reviewers
- A review belongs to a coffee shop
- A review belongs to a reviewer
  - foreignKey `publisherId`
- A reviewer has many reviews
  - foreignKey `publisherId`


##coffee shop has many reviews
- CoffeeShop hasMany Review
- No through model
- no foreign key

##coffee shop has many reviewer
- CoffeeShop hasMany Review
- No through model
- no foreign key

See `*.json` in `common/models`

---

```
Sample Models
```

Add sample models in /server/boot/sample-data.js

---

```
acl
```

Only in `review.json`

- deny $everyone all endpoints
- allow READ to everyone
- allow $authenticated WRITE to the create property
- allow $owner WRITE to all properties

See `common/models/review.json`.

---

```
remote methods
```

##status
predefined from gs1

---

```
remote hooks
```
##Review.beforeRemote
- See `common/models/review.js`.
  - When creating new reviews, we insert the `publisherId` using the provided
    access token.
  - We also automatically set the date of the review post to the current date
    before creating the review model

---

##client side stuff

```
##serve up client files
```
predefined from gs1


```
client side dirs
```
create the following dirs

- `client/css`
- `client/js`
- `client/js/controllers`
- `client/js/services`
- `client/vendor`
- `client/views`

*note: can delete README.md in client dir, won't effect anything if they don't*

---

```
css
```
as this is not a less in css, just tell the user to copy `client/css/style.css`
into their local `client/css` dir

---

```
angular dependencies
```

download angular dependencies and put them into `client/vendor`

tell the user to go download `angular.js`, `angular-resource.js` and
`angular-ui-router.js` from either their respective home pages or link directly
to `loopback-getting-started-2`'s copy (preferred because we can ensure no bugs
will come from using the wrong versions in the future).

for example, we can link directly to:

https://github.com/strongloop/loopback-getting-started-2/blob/master/client/vendor/angular.js

to get angular, etc.


---

```
index.html
```

standard stuff

- include stylesheet via `link` tag
- create a header with a navigation elements
- main ui-view tag for displaying content
- include the list of dependencies at the bottom
  - first 3 are angular dependencies (the ones that are in `vendor/angular\*.js`
  - the bottom 5 (js/\*.js) are the application dependencies we code ourselves
    - except `lb-services.js` which is generated via `lb-ng`

---

```
client/js/app.js
```

this is where we define out application configurations, in our case two things
matter:

- include dependencies
  - ui.router
  - lbServices

- states
  - these states are used to determine which pages show up when we
    navigate/change urls/click links
  - any state that has the property `authenticate: true` requires the user to
    log in first
    - if they try to log in directly by typing the url, they will see a
      forbidden access page (state = `forbidden`, url = `/forbidden`
  - we have many states, which are all self-describing:
    - add-review
      - must be logged in
    - all-reviews
      - must be logged in
      - shows all reviews
    - edit-review
      - must be logged in
    - delete-review
      - must be logged in
      - auth
    - forbidden
      - lets the user know they can't perform the action
      - contains a link to go back to the login page
    - login
      - redirects to add-review page upon successfully login
    - logout
      - lets the user know they'd been logged out successfully
      - contains a link to to the all-reviews page
    - my-reviews
      - must be logged in
      - same as all-reviews, but only shows the reviews for the logged in user
    - sign-up
      - used to register a new user
    - sign-up-success
      - displays a message to show the user has been registered successfully
      - contains a link to all-reviews state

- interceptor
  - we define one interceptor that triggers when a state change happens
  - if the user is not logged in
  - redirect to the forbidden page

---

```
client/js/controllers/auth.js
```

responsible for handling 3 things
- login
- logout
- user registration

see code in `client/js/controllers/auth.js`.
- when the user is logged in, a currentUser object is set in the root scope
- other parts of the app check this `currentUser` object when performing actions
- when logging out, the `currentUser` object is destroyed

---

```
client/js/controllers/review.js
```

- all actions are split out into individual controllers
  - AllReviewsController
    - performs a Review.find to fetch reviews
    - include filter is used to add coffeeShop and review models
      - this is possible due the relations previously defined
  - AddReviewController
    - coffee shops are populate from the server when the page first loads via
      CoffeeShop.find
      down menu
    - when the form is submitted, we create a review and change to the
      `all-reviews` page when the promise resolves
  - DeleteReviewController
    - there is no view corresponding to this state
    - when triggered, the corresponding review is deleted by id
      - the id is in the url
  - EditReviewController
    - similar to add review controller
    - when the page is first loaded
      - we perform two request at the same time using $q to get the required
         models
      - with these models, we populate the dropdown menu with the available
         coffee shops
      - once we have the coffee shops in dropdown, we select the coffee shop
         that was previously chosen in the original review
      - when the form is submitted
        - we set the coffeeShopId to the selected coffee shop
  - MyReviewController
    - similar to AllReviewsController
    - uses a where filter to restrict the result set based on the publisherId
      - publisherId is set from the current logged in user
    - include filter is used to include coffeeShop and reviewer models

---

```
client/js/services/auth.js
```

- provides a simple interface for low level authentication mechanisms
- uses the `Reviewer` model (which extends the base `User` model)
  - login
    - logs a user in
    - Loopback automatically manages the authentication token
      - token is stored in localstorage (html5 localstroage)
  - logout
    - logs a user out
      - token is stored in localstorage (html5 localstroage)
  - register
    - registers a new user using the provided email and password
      - email and password are the mininum requirements for creating a new user
        in LB

---

```
client/js/services/lb-services.js
```

this file is generated via `lb-ng`. from the project root, run: `lb-ng
server/server.js client/js/services/lb-services.js`.
- specific params are `lb-ng <path/to/server.js> <path/to/output/dir/lb-services.js>
- remember to add 'lbServices' as a module dependency in `client/js/app.js`

---

```
client/views
```

- 7 views in total
- each view corresponds to the states defined in `client/app.js`
- self describing
  - all-reviews.html shows all reviews
  - login.html is the login page
  - etc
- they are all partials (as the main page is loaded via `client/index.html`
- single page app

---

That's it, if you have any questions, feel free to ask. -Simon