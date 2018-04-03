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
        * Route: `/#/`

## Session Form

* `SessionFormContainer` + `SessionForm`
    * Route: `/#/login` `/#/signup`
    * State: `errors`

## Reservation Search

* `ReservationSearchFormContainer`
    * `ReservationSearchFormContainer`
        * Route: `/api/search/?phrase=<phrase_to_search>`
        * State: `restaurants[:id]`, `reservations[:id]`
 
## User Profile 

* `UserProfileIContainer`
    * `UserReservationIndex`
        * `UserReservationIndexItem`
        * Route: `/users/:id`
        * State: `users[:id]`

## Restaurants
 * `RestaurantSearchContainer`+ `RestaurantSearch`
        * Route: `/api/search/?phrase=<phrase_to_search>`
        * State: `restaurants[:id]`, `reservations[:id]`
        * SHOULD THIS BE DIFFERENT THAN THE RESERVATION SEARCH FORM??????
 * `RestaurantIndexContainer` + `RestaurantIndex` + `ReviewIndexItem`
        * Route: `/restaurants`
        * State: `restaurants[:id]`
 * `RestaurantShowContainer` + `RestaurantShow`
        * Route: `/restaurants/:id`
        * State: `restaurants[:id]`, `users[:id]`

## Reviews

* `ReviewFormContainer` + `ReviewForm`
        * Route: `api/restaurants/:id/reviews`
        * State: `restaurants[:id]`, `users[:id]`
* `ReviewIndexContainer` + `ReviewIndex` `ReviewIndexItem`
        * Route: `api/restaurants/:id/reviews`
        * State: `restaurants[:id]`, `users[:id]`

## Favorites 
* `FavoriteFormContainer` `FavoriteForm`
        * Route: `api/restaurants/:id/reviews`
        * State: `restaurants[:id]`, `users[:id]`