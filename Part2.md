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
