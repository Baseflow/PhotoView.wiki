# Changelog

### v1.2.2
* New version of Support library (v13)
* Support for Gradle integration
* Removed thrown error, when underlying ImageView was garbage collected
* LogManager (interface to Logger) so logs can be disabled/redirected when needed
* Targets latest android sdk (18)
* Support for restoring state (zoom/position) of underlying ImageView
* Added support for rotation
* Fixed incomplete touch event propagation (no reason to use HackyViewPager as of now)
* Added Travis CI support
* Added Github Maven repository of PhotoView (see **branch maven**)
* Taking into account padding of ImageView   
* Changed and deprecated naming of [IPhotoView](https://github.com/chrisbanes/PhotoView/blob/v1.2.2/library/src/uk/co/senab/photoview/IPhotoView.java) interface

Full list of fixed issues is here: [PhotoView Milestone 1.2.2](https://github.com/chrisbanes/PhotoView/issues?milestone=2&state=closed)

### v1.2.1
* Lowered minSdk version to 4
* Fixed memory leaks
* Added OnViewTapListener, OnLongClickListener
* ViewPager support
* Added min and max zoom level (limits)
* Support for XML based PhotoView usage

### v1.2.0
* Add method to set the ScaleType. This also takes effect when zooming/panning.
* Fix memory leak due to instantiating an object on every Matrix change (which happens a LOT).
* Fix panning flicker on Gingerbread (or older) devices.
* Fix usage of PhotoView in the Graphical Layout Editor (Eclipse).Thanks to James Wilding.