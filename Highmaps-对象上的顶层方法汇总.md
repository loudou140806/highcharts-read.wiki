# 1. Highcharts对象上的方法
  Highcharts 简写为H
# compatibility section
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
## H.pad (number, length, padder)
Left-pad a string to a given length by adding a character repetetively.
eg.  `a(3, 3, '-')
"--3"`
## H.wrap(obj, method, func)
Wrap a method with extended functionality, preserving the original function.
## H.getTZOffset (timestamp)获取与0点的时间偏移
Get the time zone offset based on the current timezone information as set in the global options.
## H.dateFormat(format, timestamp, capitalize) 
Formats a JavaScript date timestamp (milliseconds since Jan 1st 1970) into a human readable date string. The format is a subset of the formats for PHP.
`                       //-- Day
                        // Short weekday, like 'Mon'
                        'a': shortWeekdays ?
                            shortWeekdays[day] : langWeekdays[day].substr(0, 3),
                        // Long weekday, like 'Monday'
                        'A': langWeekdays[day],
                        // Two digit day of the month, 01 to 31
                        'd': pad(dayOfMonth),
                        // Day of the month, 1 through 31
                        'e': pad(dayOfMonth, 2, ' '),
                        'w': day,
                        // Week (none implemented)
                        //'W': weekNumber(),

                        //-- Month
                        // Short month, like 'Jan'
                        'b': lang.shortMonths[month],
                        // Long month, like 'January'
                        'B': lang.months[month],
                        // Two digit month number, 01 through 12
                        'm': pad(month + 1),

                        //-- Year
                        // Two digits year, like 09 for 2009
                        'y': fullYear.toString().substr(2, 2),
                        // Four digits year, like 2009
                        'Y': fullYear,

                        //-- Time
                        // Two digits hours in 24h format, 00 through 23
                        'H': pad(hours),
                        // Hours in 24h format, 0 through 23
                        'k': hours,
                        // Two digits hours in 12h format, 00 through 11
                        'I': pad((hours % 12) || 12),
                        // Hours in 12h format, 1 through 12
                        'l': (hours % 12) || 12,
                        // Two digits minutes, 00 through 59
                        'M': pad(date[D.hcGetMinutes]()),
                        // Upper case AM or PM
                        'p': hours < 12 ? 'AM' : 'PM',
                        // Lower case AM or PM
                        'P': hours < 12 ? 'am' : 'pm',
                        // Two digits seconds, 00 through  59
                        'S': pad(date.getSeconds()),
                        // Milliseconds (naming from Ruby)
                        'L': pad(Math.round(timestamp % 1000), 3)
`
## H.formatSingle(format,val)
Format a single variable. Similar to sprintf, without the % prefix.
## H.format
Format a string according to a subset of the rules of Python's String.format method.
`
var s = Highcharts.format(
  The {color} fox was {len:.2f} feet long',
 { color: 'red', len: Math.PI }
 );
 // => The red fox was 3.14 feet long
`
## H.getMagnitude(num)获取数字的位数
Get the magnitude of a number.
##  H.normalizeTickInterval(interval, multiples, magnitude, allowDecimals, hasTickAmount)
Take an interval and normalize it to multiples of round numbers.
##  H.stableSort (arr, sortFunction)
Sort an object array and keep the order of equal items. The ECMAScript standard does not specify the behaviour when items are equal. like with regular Array.prototype.sort.
## H.arrayMin(data)
Non-recursive method to find the lowest member of an array. `Math.min` raises a maximum call stack size exceeded error in Chrome when trying to apply more than 150.000 points. This method is slightly slower, but safe.
## H.arrayMax(data)
Non-recursive method to find the lowest member of an array. `Math.max` raises a maximum call stack size exceeded error in Chrome when trying to apply more than 150.000 points. This method is slightly slower, but safe.
## H.destroyObjectProperties(obj, except)
Utility method that destroys any SVGElement instances that are properties on the given object. It loops all properties and invokes destroy if there is a destroy method. The property is then delete.
## H.discardElement(element)
Discard a HTML element by moving it to the bin and delete.
## H.correctFloat(num, prec)
Fix JS round off float errors.
## H.setAnimation(animation, chart)
Set the global animation to either a given value, or fall back to the given chart's animation option.
## H.animObject(animation)
Get the animation in object form, where a disabled animation is always returned as `{ duration: 0 }`.
`
         /**
         * The time unit lookup
         */
        H.timeUnits = {
            millisecond: 1,
            second: 1000,
            minute: 60000,
            hour: 3600000,
            day: 24 * 3600000,
            week: 7 * 24 * 3600000,
            month: 28 * 24 * 3600000,
            year: 364 * 24 * 3600000
        };
`
##  H.numberFormat(number, decimals, decimalPoint, thousandsSep)
* @param {Number} number - The input number to format.
* @param {Number} decimals - The amount of decimals. A value of -1 preserves the amount in the input number.
* @param {String} [decimalPoint] - The decimal point, defaults to the one given in the lang options, or a dot.
* @param {String} [thousandsSep] - The thousands separator, defaults to the one given in the lang options, or a space character.
## H.getStyle(el, prop, toInt) 
Get the computed CSS value for given element and property, only for numerical properties. For width and height, the dimension of the inner box (excluding padding) is returned. Used for fitting the chart within the container.
## H.inArray(item. arr)
Search for an item in an array. return the index of item in the array.
## H.grep(arr, callback)
Filter a array by a callback. similar to `Array.filter`
## H.find(arr, callback)
Return the value of the first element in the array that satisfies the provided testing function.similar to [].find
## H.map(arr,  fn)
Map an array by a callback.similar to [].map
## H.offset
Get the element's offset position, corrected for `overflow: auto`.
## H.stop(el, prop)
Stop running animation. @todo A possible extension to this would be to stop a single property, when we want to continue animating others. Then assign the prop to the timer in the Fx.run method, and check for the prop here. This would be an improvement in all cases where we stop the animation from .attr. Instead of stopping everything, we can just stop the actual attributes we're setting.
## H.each(arr, fn, ctx)
` H.each = function(arr, fn, ctx) { // modern browsers`
            `return Array.prototype.forEach.call(arr, fn, ctx);`
        `};`
## H.objectEach(obj, fn, ctx)
Iterate over object key pairs in an object.
## H.addEvent(el, type, fn)
Add an event listener.
## H.removeEvent(el, type, fn)
Remove an event that was added with {@link Highcharts#addEvent}.
## H.fireEvent(el, type, eventArguments,defaultFunction )
Fire an event
## H.animate(el, params, opt)
An animation configuration. Animation configurations can also be defined as booleans, where `false` turns off animation and `true` defaults to a duration of 500ms.(but I see it's 400ms in source code)
## H.seriesType(type, parent, options, props, pointProps)
Factory to create new series prototypes.
## H.uniqueKey
Get a unique key for using in internal element id's and pointers. The key is composed of a random hash specific to this Highcharts instance, and a counter.
`var id = H.uniqueKey(); // => 'highcharts-x45f6hp-0'`
