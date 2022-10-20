Wow! Someone is really perusing the repo! Come on in to the MetroDreamin' wiki. Here's some stuff that I'm working on.

# Initiatives

## Social

Dubbed the "3.0" release, this update will focus on new social features and ways to interact with the site besides building maps.

### Features

* branch a map
  * duplicate another user's map as the basis for a new map
  * display a lineage for map
* commenting on maps
  * support deleting comments
  * replace map urls with map title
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


## GTFS Integration

Use GTFS data to vastly expand the default map options.

### Requirements

* query [Transitland](https://www.transit.land/) apis
  * transform the data into an MD-friendly format
  * handle the different timetables and variations of lines
* update new map ui


## Misc

### Bugs

* check for infinite slope in waypoint offset calculation ✔️
* inverted waypoint convert GA event ✔️
* do not count waypoints as stations ✔️
* handle map saved with no lines or stations ✔️
* station name being reverted on first change ✔️
* re-certify MD on facebook
  * need new privacy policy

### Features

* drag to reorder stations in line view
* add cookie permissions
* blink outline around focused line ✔️
* implement a map counter
* delete a map
* setting to turn off vehicles
* hybrid station/waypoints - not all lines stop


***


# Recently Completed

## Map Improvements

### interline segments - Aug 22
  * finally parallel lines appear along side of one another
  * calculating the offsets for these was a brain teaser. required some trig!
### vehicles - Oct 22
  * animated circles that slow down and stop and stations before accelerating away
  * remain as close to previous position as possible when line is updated
### optimization - Aug to Oct 2022
  * refactor and update Map to a functional component
  * remove layer setTimeout stuff
  * render as few layers as possible (group lines together, vehicles together, etc)
  * still waiting on a resolution to [this mapboxgl github issue](https://github.com/mapbox/mapbox-gl-js/issues/6155) to fully finish this for segments

  
## Line Features

### line modes - Oct 22
  * choose between five modes from bus to high speed rail, defaulting to metro/subway
  * impacts travel time and vehicle speed, pause, and acceleration

### waypoints - Oct 22
  * points where a line travels through but does not stop
  * solves the issue of straight lines between stations
  * do not show waypoint markers in viewonly