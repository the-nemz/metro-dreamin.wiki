Wow! Someone is really perusing the repo! Come on in to the MetroDreamin' wiki. Here's some stuff that I'm working on.

# Initiatives

## Social

Dubbed the "3.0" release, this update will focus on new social features and ways to interact with the site besides building maps.

### Features

* new design!
  * take inspiration from youtube
  * view page will look more like the video player page
* branch a map
  * duplicate another user's map as the basis for a new map
  * display a lineage for map
* commenting on maps
  * support deleting comments
  * replace map urls with map title
  * associate comment with geolocation?
* user profiles
  * display maps made by user
* smarter search and feature behavior


## System

These full stack improvements will facilitate new features not currently possible with a create-react-app front end and will keep the project modern and robust.

### Improvements

* server side rendering
  * use Next.js
  * set meta information for different pages
  * backend firebase auth?
* generate image on map save
  * use as meta image for view
  * probably use a geojson to image package
  * store publicly in firebase filestore
* start incorporating typescript
* resolve firestore query complexity limitations
  * may need to migrate the views to a relational database

### Performance

* improve history/undo behavior
  * limit history length to finite number of changes (easy)
  * only store delta, not full system state (hard)
* look into if JSON.parse(JSON.stringify(system)) is causing a bottleneck for large maps
* use individual firebase components
* perhaps use onSnapshot and firestore as the source of truth for the system instead of a large object


## GTFS Integration

Use GTFS data to vastly expand the default map options.

### Requirements

* query [Transitland](https://www.transit.land/) apis
  * transform the data into an MD-friendly format
  * handle the different timetables and variations of lines
* update new map ui


## Misc

### Bugs

* maps are getting too large for firestore to store in one document
  * switch to storing all stations and lines as individual documents within collections under the view document
* re-certify MD on facebook
  * need new privacy policy

### Features

* drag to reorder stations in line view
* add cookie permissions
* implement a map counter
* delete a map
* hybrid station/waypoints - not all lines stop
  * add waypointOverrides to station data
  * add waypoint indicator on station view line buttons
* interchanges
  * visually connect separate stations where an in-system transfer is possible but the coordinates are distinct
  * render all interchange transfers on station view and in line view
  * add a subview to Station focus to facilitate finding stations to link into an interchange
    * this will behave similarly to the color change view of the Line focus
  * render white line with black stroke connecting the stations on top of the interlineSegments layer
* implement autosave
  * every minute if there are unsaved changes
  * prompt to turn on autosave
  * add saved indicator


***


# Recently Completed

## Misc

### Bugs

* handle map saved with no lines or stations - 2.3.1
* check for infinite slope in waypoint offset calculation - 2.3.2
* do not count waypoints as stations - 2.3.2
* station name being reverted on first change - 2.3.3
* inverted waypoint convert GA event - 2.3.3
* small issue with vehicle movement of tennis racket-shaped lines - 2.3.5
* ensure stations sandwiched by waypoints can still register as transfers - 2.3.6


### Features

* blink outline around focused line - 2.2.1
* setting to turn off vehicles - 2.3.4
* reserve station order of line - 2.3.5
* toggle visibility of waypoints - 2.3.7


## Map Improvements

### interline segments - Aug 22 - 2.1
  * finally parallel lines appear along side of one another
  * calculating the offsets for these was a brain teaser. required some trig!
### optimization - Aug to Oct 22 - 2.1
  * refactor and update Map to a functional component
  * remove layer setTimeout stuff
  * render as few layers as possible (group lines together, vehicles together, etc)
  * still waiting on a resolution to [this mapboxgl github issue](https://github.com/mapbox/mapbox-gl-js/issues/6155) to fully finish this for segments
### vehicles - Oct 22 - 2.2
  * animated circles that slow down and stop and stations before accelerating away
  * remain as close to previous position as possible when line is updated


## Line Features

### line modes - Oct 22 - 2.2
  * choose between five modes from bus to high speed rail, defaulting to metro/subway
  * impacts travel time and vehicle speed, pause, and acceleration

### waypoints - Oct 22 - 2.2
  * points where a line travels through but does not stop
  * solves the issue of straight lines between stations
  * do not show waypoint markers in viewonly