# Changelog

### v1.2.4
* Full migration from MVN build to Gradle build
* Removed unnecessary `android:allowBackup` from library manifest
* `getDisplayMatrix()` now returns copy of display matrix, not a reference to currently used one
* Reinit library in `onAttachedToWindow()` prevents problem with `ImageView no longer exists` error (issue #225)
* Allow to change all scaling levels at once (not one-by-one)
* Fixed usage of LogManager (now can the library be correctly silenced)
* OnScaleChangedListener now responds to animation events correctly (PR #255)

### v1.2.3
* Extracting currently visible part of PhotoView as Bitmap (code: [e66d077f](https://github.com/chrisbanes/PhotoView/commit/e66d077fc0829caa8595dc6d5346bcd18479161c), sample: [3f2b0c0](https://github.com/chrisbanes/PhotoView/commit/3f2b0c08f5260b2b313c97534ece954db9a29029))
* Option to set custom OnDoubleTapListener ([edd33932](https://github.com/chrisbanes/PhotoView/commit/edd3393217e2c1e408369216fc98656e1b8eda69))
* Fixed problem of edge dragging with ViewPager (issues #98 and #103)
* Added example integration with Android-Universal-Image-Loader
* Fixed problem with NaN/Infinite scale factors ([f2b4114d](https://github.com/chrisbanes/PhotoView/commit/f2b4114d045fcf5e3c3aef3d20459830cc7e9fbe))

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