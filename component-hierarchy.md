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
    * `RestaurantSearchContainer`
    * `RestaurantIndexContainer`
    * `RestaurantShowContainer`
    * `ReviewIndexContainer` 

## `Session Form`

* `SessionFormContainer` + `SessionForm`
    * Route: `/#/login` `/#/signup`
    * State: `errors`

## Reservation Search

* ReservationSearchIndexContainer
    * ReservationSearchIndex
        * ReservationSearchIndexItem


## User Profile 

* UserProfileIndexContainer 
    * UserReservationIndex
        * UserReservationIndexItem

## Restaurant Profile

* RestaurantProfileIndexContainer
    * RestaurantReservationIndex
        * RestaurantReservationIndexItem

## Review Form 

* ReviewFormContainer 
     *ReviewForm 