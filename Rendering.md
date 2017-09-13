## Chatty Framework
The .NET Framework likes to call certain methods like `LayoutUpdated` very frequently, so internally the `Chart` implementation goes to great lengths to debounce this, and call additional methods only when absolutely necessary.  In particular, `LayoutUpdated` is called with the same rectangle size very often, usually due to changes elsewhere in the Visual Tree.

Another place where non-determinism abounds is in the `DataContextChanged` event chains.  Again, the `Chart` makes efforts not redistribute a new `DataContext` to components, unless it really did change.

There are also some subtleties tracking `ObservableCollection` with regard to entering the Visual Tree.  Components that start out in the XAML get triggered through the collection's callbacks very early, before the VT is available.  Again, the `Chart` makes an effort to defer these until such time is appropriate.

## Calculating the Chart
Here is where many chart frameworks bite it!  At some point, "series" values must become "chart" values, the "world" to "device" coordinate transformation.  The mistake is made when committing to "device" coordinates for the chart elements.

Why is this a mistake?  Re-read the paragraph about `LayoutUpdated` up there!  Even in the case where the layout *really does* require updating, they are now left with traversing the data of every series, and recomputing *new* device coordinates for every element in the chart.  Maybe not an issue for small data sets, but there's a better way anyway.

## Transform Invariance
Since WPF came out, we've had this awesome thing called a `Transform`.  Of course, anyone who knows about Linear Algebra (e.g. Game Programming) has known about this for a long time.  So the "better way" is to just store the series data in its "natural" form, and adjust the `Transform` as required.

Now we've avoided recalculating the entire chart when it resizes.  When the layout changes size, we just adjust the `Transform` for each component, a very fast operation.  There's even the future opportunity to *animate* it!

### Series
Rendering a series is now exceedingly simple.  Just build up a `PathGeometry` or whatever in *actual values* from the data, and attach to a `Path` and voila!

Well almost.  How do we get the `Transform`, what with multiple series etc.?  This is where the *Axes* come into play.

### Axes
During processing, each *Series* lets its axes "see" the values it's processing.  Eventually the axes "see" every value from every series.  What do they do with this?  Why they use it to provide back to series, so they can *calculate the* `Transform`s for their `Path`s etc.

## Rendering Components
The process for rendering falls into two general categories:
* a *full* render
* a *transforms* render

### Full Render
This executes all aspects of the layout process.
* axes are reset
* layout
* render series
* render/transform axes
* transform series

Each `ChartComponent` maintains a `Dirty` flag, which it uses to bypass re-calculations during the *render* step.  This can make a *full* render fast, if only one `ChartComponent` of many was changed.

### Transforms Render
This is very fast, consisting of only the *transform* portion.  This render is performed when no data has changed, only the size of the `Chart`s rectangle changed.