# Changelog

 
## v1.2.x

### v1.2.0
* Add method to set the ScaleType. This also takes effect when zooming/panning.
* Fix memory leak due to instantiating an object on every Matrix change (which happens a LOT).
* Fix panning flicker on Gingerbread (or older) devices.
* Fix usage of PhotoView in the Graphical Layout Editor (Eclipse).Thanks to James Wilding.