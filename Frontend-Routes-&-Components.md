* `Root`
  * `App`
    * `NavBar`
    * `Explore`
      * `SearchBar`
      * `EventsIndex`
        * `EventIndexItem`
      * `Map`
    * `UserProfile`
      * `UserDetail`
      * `ClubsIndex`
        * `ClubsIndexItem`
      * `UpcomingEventsIndex`
        * `UpcomingEventsIndexItem`
      * `PastEventsIndex`
        * `PastEventsIndexItem`
    * `EventShow`
      * `EventDetail`
      * `TeamIndex`
        * `TeamIndexItem`
          * `PlayerIndex`
            * `PlayerIndexItem`
    * `ClubsIndex` 
      * `ClubsIndexItem`
    * `ClubShow`
    * `HostEventModal`
    * `EditEventModal`

# Entry: 
* Root
    * App
      * NavBar
    * [ Main Component ]

NavBar is rendered on every page with React-Router Switch below filtering main content for site content.

# Logged in/out: 
 * `/`
    * `NavBar`
    * `Website search`
 * `/explore`
    * `Explore`
      * `SearchBar`
      * `EventsIndex`
        * `EventIndexItem`
      * `MapShow`
        * `MapShowItem`

Explore page fetches data from backend and passes props down to `EventsIndex` and `MapShow` May have to adjust SearchBar's place in hierarchy.

 * `/events/:id`
    * `EventShowPage`
        * `EventShowPageItemContainer`
        * `TeamsContainer`
        * `CommentContainer`


Event page fetches data from single event and passes to presentational components, through mixture of ownProps and Redux store. 

* `/users/:id`
    * `UserShowPageContainer`
        * `UserShowPageItemContainer`


User page fetches data from user and conditionally loads data if present. Tabs below add/remove className to display user information. Tabs may be extrapolated into new component for readability. Edit or add user routes available depending on logged in / owner status.


* `/events/`
    * `HostEventFormContainer`
        * `HostEventForm`

Basic single page form.

* `/host/`
    * `HostEventFormContainer`
        * `HostEventForm`

* `/clubs/:id`
    * `ClubShowContainer`
        * `ClubShowPage`

Largely similar to user show page in terms of styling. Club page fetches data from user and conditionally loads data if present. Tabs below add/remove className to display user information. Tabs may be extrapolated into new component for readability. Join/edit club routes available depending on logged in / owner status.


* `/clubs/search`
    * `ClubSearchContainer`
        * `ClubSearch`
          * `ClubIndexItem`
            

ClubSearch component fetches list of clubs and filters an array based on search queries. In render, filtered array is looped through and relevant club information passed down to `ClubIndexItem` component


# Modals
 * User auth




        

        