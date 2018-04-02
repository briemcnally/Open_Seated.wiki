# Seated Component Hierarchy

***

## General 
* `Root`
    * `App`
        * `NavBar`
        * `MainPage`
        * `Footer`

## NavBar 
* `NavBar`
    * Components:
        * `SessionButtonsContainer` + `SessionButtons`
            * State: `session`

## MainPage
* `MainPage`
    * `RestaurantSearchContainer`+ `RestaurantSearch`
    * `RestaurantIndexContainer` + `RestaurantIndex` + `ReviewIndexItem` 
    * `RestaurantShowContainer` + `RestaurantShow`

## `Session Form`

* `SessionFormContainer` + `SessionForm`
    * Route: `/#/login` `/#/signup`
    * State: `errors`

## `Reservation Search`

* `ReservationSearchFormContainer`
    * `ReservationSearchFormContainer`
 
## `User Profile 

* `UserProfileIndexContainer`
    * `UserReservationIndex`
        * `UserReservationIndexItem`

## `Restaurants`
 * `RestaurantSearchContainer`+ `RestaurantSearch`
 * `RestaurantIndexContainer` + `RestaurantIndex` + `ReviewIndexItem` 
 * `RestaurantShowContainer` + `RestaurantShow`

## `Reviews`

* `ReviewFormContainer` + `ReviewForm`
* `ReviewIndexContainer` + `ReviewIndex` `ReviewIndexItem`

## Favorites 
* `FavoriteFormContainer` `FavoriteForm`
