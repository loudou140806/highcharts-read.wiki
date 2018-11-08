# 1. Highcharts对象上的方法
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
## H.pInt(s, msg)
shortcut for parseInt
## H.isString(str)
Utility function to check for string type.
## H.isArray(obj)
Utility function to check if an item is an array.
## H.isObject(obj, strict)
Utility function to check if an item is of type object.
## H.isDOMElement(obj)
Utility function to check if an Object is a HTML Element.
## isClass(obj)
Utility function to check if an Object is an class.
## H.isNumber(n)
Utility function to check if an item is of type number.
## H.erase(arr, item)
Remove the last occurence of an item from an array.
# H.defined(obj)
Check if an object is null or undefined.
## H.attr(elem, prop, value)
Set or get an attribute or an object of attributes. To use as a setter, pass a key and a value, or let the second argument be a collection of keys and values. To use as a getter, pass only a string as the second argument.
## H.splat
Check if an element is an array, and if not, make it into an array.
## H.syncTimeout(fn, delay, context)
Set a timeout if the delay is given, otherwise perform the function synchronously.
## H.pick
return the first value that is not null or undefined.
## H.css(el, styles)
Set CSS on a given element.
## H.createElement(tag, attribs,styles, parent, nopad)
Utility function to create an HTML element with attributes and styles.
## H.extendClass(parent, members)
Extend a prototyped class by new members.
