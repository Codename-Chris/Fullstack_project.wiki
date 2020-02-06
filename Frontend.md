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
     * `SearchMap`
     * `BusinessesIndex`
          * `BusinessesIndexItem`
* `/users/:userId`
     * `ProfileComponent`
     * `ReviewIndex`
          * `ReviewIndexItem`
* `/businesses/:businessId`
     * `BusinessesShow`
     * `ReviewIndex`
          * `ReviewIndexItem`
* `/businesses/:businessId/review/new`
     * `ReviewForm`
* `businesses/:businessId/review/:reviewId`
     * `ReviewShow`
* `businesses/:businessId/review/:reviewId/edit`
     * `ReviewForm`