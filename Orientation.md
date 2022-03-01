With the coming of package `2.x.x` you can create charts in the "horizontal" orientation, meaning the chart geometry is going horizontally.

The first thing this means is that `ValueAxis` and `CategoryAxis` can now bind to either horizontal or vertical sides of the chart.  Let's formally define what "orientation" means in YACC.

* vertical: the x-component is _category_ and the y-component is _value_.  Chart elements (like bars) orient up-and-down.
* horizontal: the x-component is _value_ and the y-component is _category_.  Chart elements orient side-to-side.
* discrete 2d: the x-component is _category_ and the y-component is _category_, for example a Heatmap (part of `2.x.x`).
* 2d: the x-component is _value_ and the y-component is _value_, for example a Scatter (not yet available).

> Internally, the `ISeriesData` values **do not change with the orientation**.  The _category_ value is always mapped to `X` and the _value_ is always mapped to `Y`.

The only time coordinates are "flipped" is when actually generating geometry, for example a `Rectangle` created by the column series.