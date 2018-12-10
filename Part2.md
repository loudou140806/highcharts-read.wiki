## Color.prototype
1. brighten()
> Brighten the color
2. get() 
>  Return the color a specified format
3. init()
> * Parse the input color to rgba array
> * @param {String} input
4. names
> Collection of named colors. Can be extended from the outside by adding colors to Highcharts.Color.prototype.names.
5. parsers
> Collection of parsers. This can be extended from the outside by pushing parsers to Highcharts.Color.prototype.parsers.
6. setOpacity
> Set the color's opacity to a given alpha value
7. tweenTo
> Return an intermediate color between two colors.
## getTimezoneOffsetOption
> Sets the getTimezoneOffset function. If the timezone option is set, a default
> getTimezoneOffset function with that timezone is returned. If not, the
> specified getTimezoneOffset function is returned. If neither are specified,
> undefined is returned.
## setTimeMethods
> Set the time methods globally based on the useUTC option. Time method can be
>  *   either local time or UTC (default). It is called internally on initiating
>  *   Highcharts and after running `Highcharts.setOptions`.
## H.setOption(options)
> * Merge the default options with custom options and return the new options
> * structure. Commonly used for defining reusable templates.
## H.getOptions
>  * Get the updated default options. Until 3.0.7, merely exposing defaultOptions for outside modules
>  * wasn't enough because the setOptions method created a new object.
## H.SVGElement.prototype
1. opacity
2. SVG_NS
3. textProps
4. init(renderer, nodeName)
>              * Initialize the SVG renderer. This function only exists to make the
>            * initiation process overridable. It should not be called directly.
5. animate(params, options, complete)
> Animate to given attributes or CSS properties.
6. colorGradient(color, prop, elem)
>           * Build and apply an SVG gradient out of a common JavaScript configuration
>              * object. This function is called from the attribute setters.
7. applyTextOutline(textOutline)
>              * Apply a text outline through a custom CSS property, by copying the text
>              * element and apply stroke to the copy. Used internally. Contrast checks
>              * at http://jsfiddle.net/highcharts/43soe9m1/2/ .
8. attr(hash, val, complete, continueAnimation) 
>              * Apply native and custom attributes to the SVG elements.
>              * 
>              * In order to set the rotation center for rotation, set x and y to 0 and
>              * use `translateX` and `translateY` attributes to position the element
>              * instead.
>              *
>              * Attributes frequently used in Highcharts are `fill`, `stroke`,
>              * `stroke-width`.
>              * // Set multiple attributes
>              * element.attr({
>              *     stroke: 'red',
>              *     fill: 'blue',
>              *     x: 10,
>              *     y: 10
>              * });
>              *
>              * // Set a single attribute
>              * element.attr('stroke', 'red');
>              *
>              * // Get an attribute
>              * element.attr('stroke'); // => 'red'
>              * 
>              */
9. afterSetters
>              * This method is executed in the end of {attr}, after setting all attributes in the hash.
>              * In can be used to efficiently consolidate multiple attributes in one SVG property -- e.g.,
>              * translate, rotate and scale are merged in one "transform" attribute in the SVG node.
10. addClass(className, replace)
> Add a class name to an element.
11. hasClass(className)
12. removeClass(className)
13. symbolAttr(hash)
>              * If one of the symbol size affecting parameters are changed,
>              * check all the others only once for each call to an element's
>              * .attr() method
14. clip(clipRect)
>              * Apply a clipping rectangle to this element.
15. crisp(rect, strokeWidth)
>              * Calculate the coordinates needed for drawing a rectangle crisply and
>              * return the calculated attributes.
16. css(styles)
>              * Set styles for the element. In addition to CSS styles supported by 
>              * native SVG and HTML elements, there are also some custom made for 
>              * Highcharts, like `width`, `ellipsis` and `textOverflow` for SVG text
>              * elements.
17. getStyle(prop)
18. strokeWidth
>              * Get the computed stroke width in pixel values. This is used extensively
>              * when drawing shapes to ensure the shapes are rendered crsip and
>              * positioned correctly relative to each other. Using `shape-rendering: 
>              * crispEdges` leaves us less control over positioning, for example when we
>              * want to stack columns next to each other, or position things 
>              * pixel-perfectly within the plot box.
>              *
>              * The common pattern when placing a shape is:
>              * * Create the SVGElement and add it to the DOM.
>              * * Read the computed `elem.strokeWidth()`.
>              * * Place it based on the stroke width.
19. on(style,handler)
>              * Add an event listener. This is a simple setter that replaces all other
>              * events of the same type, opposed to the {@link Highcharts#addEvent}
>              * function.
20. setRadialReference(coordinates)
>              * Set the coordinates needed to draw a consistent radial gradient across
>              * a shape regardless of positioning inside the chart. Used on pie slices
>              * to make all the slices have the same radial reference point.
21. translate(x, y)
>              * Move an object and its children by x and y values.
22. invert(inverted)
>              * Invert a group, rotate and flip. This is used internally on inverted 
>              * charts, where the points and graphs are drawn as if not inverted, then
>              * the series group elements are inverted.
23. updateTransform
>              * Update the transform attribute based on internal properties. Deals with
>              * the custom `translateX`, `translateY`, `rotation`, `scaleX` and `scaleY`
>              * attributes and updates the SVG `transform` attribute.
24. toFront
>              * Bring the element to the front. Alternatively, a new zIndex can be set.
25. align(alignOptions, alignByTranslate, box)
>              * Align the element relative to the chart or another box.
26. getBBox(relaod, rot)
>              * Get the bounding box (width, height, x and y) for the element. Generally
>              * used to get rendered text size. Since this is called a lot in charts,
>              * the results are cached based on text properties, in order to save DOM
>              * traffic. The returned bounding box includes the rotation, so for example
>              * a single text line of rotation 90 will report a greater height, and a
>              * width corresponding to the line-height.
27. show(inherit)
>              * Show the element after it has been hidden. 
28. hide
>              * Hide the element, equivalent to setting the `visibility` attribute to
>              * `hidden`.
29. fadeOut(duration)
>              * Fade out an element by animating its opacity down to 0, and hide it on
>              * complete. Used internally for the tooltip.
30. add(parent)
>              * Add the element to the DOM. All elements must be added this way.