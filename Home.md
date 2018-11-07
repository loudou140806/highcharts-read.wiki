# Highcharts对象上的方法

## Highcharts.error
Provide error messages for debugging, with links to online explanation. This function can be overridden to provide custom error handling.[error code](https://github.com/highcharts/highcharts/blob/master/errors/errors.xml)

## Highcharts.Fx
An animator object used internally. One instance applies to one property (attribute or style prop) on one element. Animation is always initiated through {@link SVGElement#animate}.
  ### Fx.prototype
  * dSetter: Set the current step of a path definition on SVGElement.
  * update: Update the element with the current animation step.
  * run(from, to, unit): Run an animation.
  * step(gotoEnd): Run a single step in the animation.
  * initPath(elem, fromD, toD):  Prepare start and end values so that the path can be animated one to one.
