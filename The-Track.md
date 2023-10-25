Yeah, it's "The Track". Get it??


***


# Initiatives

## Performance

### Firestore Optimization

Reduce Firestore costs by combining line and station documents into one map document.

### Memoization

Investigate ways to improve performance by not calculating things like transfers on each click. This should help with loading and editing large systems.

## Layers

Add map layers to show info about an area. There will be radio buttons to show/hide these additional layers.

### Density Layer

* create a custom Mapbox layer to show population density/how built up an area is
* will probably use analyzed satellite imagery
* follow a pattern like [this blog post](https://blog.mapbox.com/3d-mapping-global-population-density-how-i-built-it-141785c91107)

### Other Layers

* topographic layer
* satellite layer
* POI layer


## Scoring

Re-imagine the "Density Score" and add a system-wide score.

### Station Score

Dependent on:
* the to-be-built density layer which will be used to measure how built-up the area around the station is
* a calculation of the POIs nearby
  * must be able to prioritize the POIs by significance (i.e. a large university > a small primary school)
* connections to lines (including walking connections)

### Line Score

Dependent on:
* distance between stations
  * both average distance and standard deviation
  * different distances will be preferred based on the line mode
* connections to other lines
* uniqueness of the line?
* score of stations on the line
* waypoints?
* elevation change per distance between stations/waypoints as negative

### System Score

Dependent on:
* scores of stations
* scores of lines
* number of lines, stations, and waypoints
  * should use diminishing returns (logarithmic) so more is not necessarily much better
* percentage of system that is interlined
* population coverage
  * use to-be-built density layer
  * within half mile of metro stations, quarter mile from bus stations, etc
  * factor in percent population coverage within bounding box
    * account for systems that have just one vertical or horizontal line by having minimum width/height


## Challenges

After the scoring system is implemented, the door is open to make Challenges. On a weekly/monthly/etc cadence, a new challenge will be advertised on the /explore page. A challenge will be to build a map for a particular place that obtains a high score. All maps submitted to the challenge will be private until the end of the challenge when they will be made public, and no further updates will be allowed. The owner of the highest scored map submitted will get a badge on their profile. Maps submitted to challenges will have an indication on the map preview - perhaps a checkered flag? While editing, the map could be prevented from zooming out too far or panning to other areas to ensure the maps are of the intended place.


## Authenticated Server Side API Calls

Update server side API calls to account for the logged-in user's credentials. This would facilitate implementing features like blocking and /edit <-> /view redirects.

We curerntly only account for user permissions once a page is loaded. So things like saving map changes, starring, commenting, etc. are, of course, authenticated. However the initial load of a map is performed on the server and uses priveledged credentials. This is generally fine, but having the user-authenticated API calls would provide flexibility for future initiatives.

Try to follow a guide like [this one](https://colinhacks.com/essays/nextjs-firebase-authentication) to implement this.

### Blocking Users

As the site grows and inter-user interactions increase, there is more of a need to for a Block feature.

Provided the authenticated server side API calls is completed, this should be possible by adding a new subcollection `users/[userId]/blockedUsers` where each document has an id that matches the blocked user's userId. We can then reference the existence of a signed in user's userId in order to block access via a [security rule](https://firebase.google.com/docs/firestore/security/rules-conditions#access_other_documents).

### /view <-> /edit Redirects

Add middleware to check if a request should be automatically 307 redirected between /view and /edit depending on a if a user is logged in and if that user owns said map.


# GTFS Integration

Use GTFS data to vastly expand the default map options.

## Requirements

* query [Transitland](https://www.transit.land/) APIs
  * transform the data into an MD-friendly format
  * handle the different timetables and variations of lines
* update new map ui


## Misc

### Bugs

* re-certify MD on facebook
  * need new privacy policy
* server-sitemap is timing out due to the number of maps now on MD
  * update this to a server index sitemap with each sitemap having <5000 entries
* ensure system subcollections are deleted after a system is archived

### Features

* add cookie permissions
* calculate travel time between two stations
  * would literally require Dijkstra's algorithm lol
* change line frequency
  * perhaps a simple low, medium, and high per mode would suffice
* support more colors, particularly grayscale colors
* toggle waypoint/station default as they are added
  * will also reduce number of requests to geocoding API
* add client exception tracker
* group lines by mode, toggle showing lines of a particular mode
* use angle created when adding a station to a line as a factor in determining what position in which it should be slotted


***


# Recently Completed

## 3.0 - Dec 22 to Feb 23

See all the juicy goodness in the 3.0 release [here](https://github.com/the-nemz/metro-dreamin/wiki/3.0).

## Misc

### Bugs

* handle map saved with no lines or stations - 2.3.1
* check for infinite slope in waypoint offset calculation - 2.3.2
* do not count waypoints as stations - 2.3.2
* station name being reverted on first change - 2.3.3
* inverted waypoint convert GA event - 2.3.3
* small issue with vehicle movement of lasso-shaped lines - 2.3.5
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