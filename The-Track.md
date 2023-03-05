Yeah, it's "The Track". Get it??


***


# Initiatives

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


## Misc

### Bugs

* re-certify MD on facebook
  * need new privacy policy

### Features

* add cookie permissions
* calculate travel time between two stations
  * would literally require Dijkstra's algorithm lol
* change line frequency
  * perhaps a simple low, medium, and high per mode would suffice


***


# Recently Completed

## 3.0

See all the juicy goodness in the 3.0 release [here](https://github.com/the-nemz/metro-dreamin/wiki/3.0).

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