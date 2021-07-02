# Frontend Component Composition

### The components organization:

* Root
    * App
        * NavBar
            * NavLinks
            * CurrentUser
            * Logout button if logged in
        * Main Component
            * Locations index
        * Footer

***
The following routes determine the structure of the single page web app based on the routes the user takes. Initially the user will default to the home page (`Home` component). The `NavBar` and `Footer` component remain constant regardless of the route of the page, the only change is within the body of the page. All the routes will be defined in the `App` component

## Not Logged In

* `/`
    * Splash
    * SearchBar (Applies to both logged in and logged out users)
        * Location
        * Dates
        * Guests number

* `/search`
    * SearchBar
    * MapAPI
    * Results
        * locationIndexItem

* `/search/locations/:locationId`
    * Location Information
    * Button to book location 

* `/login`
    * LoginForm

* `/signup`
    * SignUpForm

## Logged In

* `/users/:userId`
    * Profile
        * upcomingTrips
        * reviews
        * saved
* `search/locations/:locationId/book`
    * BookingForm

* `locations/new`
    * CreateLocationForm

* `locations/:location_id/edit`
    * EditLocationForm

* `locations/:location_id`
    * LocationShowPage