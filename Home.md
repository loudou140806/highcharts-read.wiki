1. # Highcharts对象上的方法
  Highcharts 简写为H
## H.error
Provide error messages for debugging, with links to online explanation. This function can be overridden to provide custom error handling.[error code](https://github.com/highcharts/highcharts/blob/master/errors/errors.xml)

## H.Fx
An animator object used internally. One instance applies to one property (attribute or style prop) on one element. Animation is always initiated through {@link SVGElement#animate}.
  ### Fx.prototype
  * dSetter: Set the current step of a path definition on SVGElement.
  * update: Update the element with the current animation step.
  * run(from, to, unit): Run an animation.
  * step(gotoEnd): Run a single step in the animation.
  * initPath(elem, fromD, toD):  Prepare start and end values so that the path can be animated one to one.
  * fillSetter = strokeSetter: Handle animation of the color attributes directly.
## H.extend(a, b)
Utility function to extend an object with the members of another
## H.merge([extend], objA, objB )
Utility function to deep merge two or more objects and return a third object. If the first argument is true, the contents of the second object is copied into the first object. The merge function can also be used with a single object argument to create a deep copy of an object.
## H.pInt
shortcut for parseInt
## H.isString
Utility function to check for string type.
## H.isArray
Utility function to check if an item is an array.
## H.isObject 
Utility function to check if an item is of type object.
## H.isDOMElement
Utility function to check if an Object is a HTML Element.
## isClass
Utility function to check if an Object is an class.
## H.isNumber 
Utility function to check if an item is of type number.
H.erase
Remove the last occurence of an item from an array.
# defined
Check if an object is null or undefined.