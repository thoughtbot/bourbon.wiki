Visit our [wiki Pages](https://github.com/thoughtbot/bourbon/wiki/_pages)

### :warning: Changelog has moved: [View Releases](https://github.com/thoughtbot/bourbon/releases)
### [v3.1.4](https://github.com/thoughtbot/bourbon/commits/v3.1.4)
April 21 2013
* `border-image()` mixin now plays nicely with the new `linear-gradient()` mixin changes.

### [v3.1.3](https://github.com/thoughtbot/bourbon/commits/v3.1.3)
April 14 2013
* Fixed bug with backwards compatibility of the older `linear-gradient()` syntax—specifically `side-and-corner` support.

##### Important note
* If you wish to upgrade to the new `linear-gradient()` spec syntax, view the [upgrade guide](https://github.com/thoughtbot/bourbon/issues/220#issuecomment-16352560)

### [v3.1.2.1](https://github.com/thoughtbot/bourbon/commits/v3.1.2.1)
April 10 2013
* Updated radial-gradient [mixin](http://bourbon.io/docs/#radial-gradient) and [function](http://bourbon.io/docs/#radial-gradient-function) to output new spec.
* Updated linear-gradient [mixin](http://bourbon.io/docs/#linear-gradient) and [function](http://bourbon.io/docs/#linear-gradient-function) to output new spec.
* Removed `moz, ms, o` vendor-prefixes from the `linear-gradient()` and `radial-gradient()` mixins and function.
* Updated [background-image](http://bourbon.io/docs/#background-image) and [background shorthand](http://bourbon.io/docs/#background) mixins to output new gradient specs.
* Added new [backface-visibility mixin](http://bourbon.io/docs/#backface-visibility)
* Removed unneeded vendor prefixes from [transition](http://bourbon.io/docs/#transitions) and [perspective](http://bourbon.io/docs/#perspective) mixins.
* Removed unnecessary `ms` vendor prefix from [keyframes mixin](http://bourbon.io/docs/#keyframes)
* Fixed bug in the prefixer mixin that was throwing unnecessary warnings. [issue 205](https://github.com/thoughtbot/bourbon/issues/205)
* Added [placeholder](http://bourbon.io/docs/#placeholder) support for Firefox 19+

##### Deprecation warning — must read!
* The `background-size()` mixin has been deprecated.

### [v3.1.1](https://github.com/thoughtbot/bourbon/commits/v3.1.1) 
Feb 19 2013
* Added new [transform-style mixin](http://bourbon.io/docs/#transform)
* Fixed bug with [retina-image addon](http://bourbon.io/docs/#retina-image) to load correct 1x asset-pipeline image.
* Fixed bug with [hide-text addon](http://bourbon.io/docs/#hide-text)
* Removed deprecated [box-shadow mixin](http://bourbon.io/docs/#box-shadow) from the [button addon](http://bourbon.io/docs/#buttons).

### [v3.1.0](https://github.com/thoughtbot/bourbon/commits/v3.1.0) 
Feb 8 2013
* Added new [retina-image addon](http://bourbon.io/docs/#retina-image)
* Added new [keyframes mixin](http://bourbon.io/docs/#keyframes)
* Added new [Pixel to Ems addon](http://bourbon.io/docs/#px-to-em)
* Added new [placeholder mixin](http://bourbon.io/docs/#placeholder)
* Added new [size addon](http://bourbon.io/docs/#size)
* Added new [triangle addon](http://bourbon.io/docs/#triangle)
* Added new [vendor prefix settings](http://bourbon.io/docs/#prefixer-settings)
* Added the stylesheets path to Sass' load_paths. This allows non Rails apps to use the assets bundled with the gem directly, instead of copying them manually into each projects, and manually updating them.

##### Deprecation warning — must read!

* The `box-shadow()` mixin has been deprecated.

### [v3.0.1](https://github.com/thoughtbot/bourbon/commits/v3.0.1)
Dec 7 2012
* Refactored the compact() function to use sass's variable-arguments feature.
* Removed unused variables from the radial-gradient function.

### [v3.0.0](https://github.com/thoughtbot/bourbon/commits/v3.0.0)
Dec 6 2012
* Requires Sass 3.2+
* Removed the need to pass `-r ./stylesheets/sass/bourbon/lib/bourbon.rb` flag to the sass watch command.
* Removed the `compact()` ruby function. Bourbon is now an all sass library and platform agnostic!!
* `Compact()` function rewritten in SASS. Thanks to @nottrobin for helping nail this down.
* Refactored `prefixer` mixin to be more succinct.
* New `$all-text-inputs-hover` variable for targeting the :hover pseudo-class of `$all-text-inputs`
* New `$all-text-inputs-focus` variable for targeting the :focus pseudo-class of `$all-text-inputs`
* New mixins:  `perspective()` and `perspective-origin()`
* Updated mixins to use variable arguments supported in sass 3.2.

##### Deprecation warning — must read!
* Some Border-radius mixins have been deprecated. These include:
  * `border-radius()`
  * `border-top-left-radius()`
  * `border-top-right-radius()`
  * `border-bottom-left-radius()`
  * `border-bottom-right-radius()`
* See the [border-radius docs](http://bourbon.io/docs/#border-radius) for a list of border-radius mixins that have **NOT** been deprecated.


### [v2.1.3](https://github.com/thoughtbot/bourbon/commits/v2.1.3)
Dec 5 2012
* Fixed incorrect clearfix mixin for IE6/7

### [v2.1.2](https://github.com/thoughtbot/bourbon/commits/v2.1.2)
Nov 2 2012
* New command line tools (bourbon help, --help, -h, --version, -v, --force, --path)
* Added asset-pipeline support for `@font-face` mixin with `$asset-pipeline:true` argument
* New `hidpi-media-query` Mixin
* New `image-rendering` Mixin

### [v2.1.0](https://github.com/thoughtbot/bourbon/commits/v2.1.0)
* Added `@font-face` mixin
* Added a `function-property-name()` function to enhance the `transition` mixins
* Added shorthand `position` mixin back due to user requests
* Minor Bug Fixes

### [v2.0.0](https://github.com/thoughtbot/bourbon/commits/v2.0.0)
* Added `hide-text` mixin
* Improved `radial-gradients` and `transition` mixins to be more vanilla and extensible
* Added `:disabled` styles to the `button` mixins
* Added support for changing position of `deprecated-linear-gradient`
* Removed deprecated `animation-basic` mixin
* Removed `position` Mixin