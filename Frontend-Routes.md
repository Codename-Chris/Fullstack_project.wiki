## Frontend Routes
Our components are organized as follows:

* `Root`
     * App
          * `NavBar`
          * (main component goes here)
          * `Footer`

The following routes, defined in `App`, will render components between `NavBar` and `Footer`.

* `/`
     * `Splash`
* `/login`
     * `SessionForm`
     * `LoginForm` 
* `/signup`
     * `SessionForm`
     * `SignupForm`
* `/search`
     * `BusinessesIndex`
          * `BusinessIndexItem`
* `/users/:userId`
     * `ProfileComponent`
     * `ReviewIndex`
          * `ReviewIndexItem`
* `/businesses/:businessId`
     * `BusinessShow`
     * `ReviewIndex`
          * `ReviewIndexItem`
* `/businesses/:businessId/reviews/new`
     * `ReviewForm`
* `businesses/:businessId/reviews/:reviewId`
     * `ReviewShow`
* `businesses/:businessId/reviews/:reviewId/edit`
     * `ReviewForm`