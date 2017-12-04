Gather SW exposes an open API to retrieve data stored in the cache. There are currently two endpoints to retrieve data from.

## All Data

`https://community-events-pwa.herokuapp.com/api/v1/all-data`

Returns a JSON object containing three arrays of objects. The arrays contain:

* Events
* Organisations
* Venues

Events are linked to venues and organisations through a foreign key relationship.

## Upcoming events

`https://community-events-pwa.herokuapp.com/api/v1/upcoming-events`

Returns an array of JSON objects representing events. Each event object contains:

* id
* title
* start
* end
* ticketURL
* organiser
* venueName
* venueAddress
* geographic
* organiserLogo
