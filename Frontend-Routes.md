* `/`
  * `Splash` - front page
* `/login`
  * `SessionForm` - login form, modal
* `/signup`
  * `SessionForm` - signup form, modal
* `/listing` - automatically render on page
  * `ListingIndex` - based on search params
    * `ListingIndexItem` - most likely a modal based on Zillow's site rendering
* `/users/:userId`
  * `ProfileComponent` - Zillow Account settings, show Profile, Notifications, Document Preferences
  * `ListingIndex` - List of all listings posted by user (account owner)
    * `ListingIndexItem` - Show details of a particular listing
* `/listings/new` - User able to create new listing
  * `ListingForm` - Form for user to fill out for generate the new listing 
* `/listings/:listingsId` - User can search by listing to show a particular listing
  * `ListingShow`
* `/listings/:listingsId/edit` - User can edit a listing(required to be the original creator of the listing)
  * `ListingForm`
