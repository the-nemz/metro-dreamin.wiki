Wow! Someone is really perusing the repo! Come on in to the MetroDreamin' wiki. Here's some stuff that I'm working on.

## Initiatives

### Social

Dubbed the "3.0" release, this update will focus on new social features and ways to interact with the site besides building maps.

#### Features

* branch a map
  * duplicate another user's map as the basis for a new map
  * display a lineage for map
* commenting on maps
  * support deleting comments
  * replace map urls with map title
* user profiles
  * display maps made by user
* smarter search and feature behavior

### System

These full stack improvements will facilitate new features not currently possible with a create-react-app front end and will keep the project modern and robust.

#### Improvements

* server side rendering
  * use Next.js
  * set meta information for different pages
  * backed firebase auth?
* generate image on map save
  * use as meta image for view
  * probably use a geojson to image package
  * store publicly in firebase filestore
* start incorporating typescript
* resolve firestore query complexity limitations
  * may need to migrate the views to a relational database