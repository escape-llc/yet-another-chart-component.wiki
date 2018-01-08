This page discusses rendering in general, and also how it pertains to **YACC**.

This has lots to do with the so-called *Visual Tree* (or VT), which is different from the *Component Tree*, which is structurally represented in the XAML.  These are different due to `DataTemplate`, `ContentPresenter` and the like.  This topic assumes you know (a little) about this; use Search Engines to find out more!

## Chatty Framework
The .NET Framework likes to call certain methods like `LayoutUpdated` very frequently, so internally the `Chart` implementation goes to great lengths to debounce this, and call additional methods only when absolutely necessary.  In particular, `LayoutUpdated` is called with the same rectangle size very often, usually due to changes elsewhere in the Visual Tree.

Another place where non-determinism abounds is in the `DataContextChanged` event chains.  Again, the `Chart` makes efforts not redistribute a new `DataContext` to components, unless it really did change.

There are also some subtleties tracking `ObservableCollection` with regard to entering the Visual Tree.  Components that start out in the XAML get triggered through the collection's callbacks very early, before the VT is available.  Again, the `Chart` makes an effort to defer these until such time is appropriate.

## Coordinates
Here is where many chart frameworks bite it!  At some point, "series" values must become "chart" values, the "world" to "device" coordinate transformation.  The mistake is made when committing to "device" coordinates for the chart elements.

Why is this a mistake?  Re-read the paragraph about `LayoutUpdated` up there!  Even in the case where the layout *really does* require updating, every visual element requires recomputing *new* device coordinates for the new size.  Maybe not an issue for small data sets, but there's a better way anyway.

## Transform Invariance
Since WPF came out, we've had this awesome thing called a `Transform`.  Of course, anyone who knows about Linear Algebra (e.g. Game Programming with DirectX or OpenGL) has known about this for a long time.  So the "better way" is to just store the series data in its "natural" form, and adjust the `Transform` as required.

Now we've avoided recalculating the entire chart when it resizes.  When the layout changes size, we just adjust the `Transform` for each component, a very fast operation.  There's even the future opportunity to *animate* it!

### Series
Rendering a series is now exceedingly simple.  Just build up a `PathGeometry` or whatever in *actual values* from the data, and attach to a `Path` and voila!

Well almost.  How do we get the `Transform`, what with multiple series etc.?  This is where the *Axes* come into play.

### Axes
During the *data source processing pipeline*, each `Series` tracks its `Minimum` and `Maximum` values on all axes.  At a strategic point, all `Series` (and other components') limits are passed to the *Axes*, which end up with the "global" limits for all components.  Come `Transform` time, they provide this back to each component, so they can calculate the `Transform`s for their `Path`s etc.

## Components
The rendering subsystem is broken down into many small interfaces.  Every `ChartComponent` subclass *should* implement (a subset of) the core "require" interfaces:

* `IRequireLayout`: claim space for rendering.
* `IRequireLayoutComplete`: be notified of final size and position.
* One of the following:
   * `IRequireRender`: create `Geometry` for *non-series* components (e.g. *decorations*).
   * `IDataSourceRenderer`: hooks into `DataSource` rendering pipeline.
* `IRequireAfterAxesFinalized`: be notified when axis-limit transfer for all components is completed.
* `IRequireTransforms`: adjust `Path` geometry `Transform`s based on current size.

and the Visual Tree related interface:

* `IRequireEnterLeave`: obtain `Layer`, undo the effects of *enter*

### Visual Tree
Notice that `ChartComponent`s do not directly participate in the Visual Tree!  Recall that `Chart` owns the root of the VT, via a `Canvas` in its control template.  Instead components add the individual drawable elements required, in particular `Path` with associated `Geometry`.

A good example is an *Axis*.  It has several visual elements:

* the axis "bar" (via `Path`)
* the list of labels (via `TextBlock`s)

Because `ChartComponent` gets access to the rendering areas available (its own plus the *common* area), it can place elements wherever necessary, and adjust `Transform`s as required, usually a different `Transform` for each `Path`.

## Rendering Components
The process for rendering falls into these general categories:
* a *full* render
* a *transforms* render
* a *component* render

### Layers
A component's access to the Visual Tree is controlled via a `Layer`.  Rather than add visual elements ad hoc, they are managed through this proxy.

### Full Render
This executes all aspects of the layout process.
* axes are reset (to `NaN`)
* layout
   * components can "claim" space on the chart's `Rect`
* layout-complete
   * called after all layout is finalized
* data source rendering pipeline (see that page for details)
* render and transfer axis limits
   * non-axis components first,
   * then axis components
* all-axes-finalized
  * called after all components transfer axis limits
  * the place to calculate based on axis `Minimum`, `Maximum` and `Range`
* transform all components

Each `ChartComponent` maintains a `Dirty` flag, which it uses to bypass re-calculations during the *render* step.  This can make a *full* render fast, if only one `ChartComponent` of many was changed.

### Transforms Render
This is very fast, consisting of only the *transform* portion.  This render is performed when no data has changed, only the size of the `Chart`s rectangle changed.

### Component Render
A `ChartComponent` *may* provide "dynamic" values that are not part of the *DSRP* (like `HorizontalRule`), and how the chart is updated when this happens is optimized, i.e. "unnecessary" parts of the rendering logic are skipped.

### Contexts
Rather than allow `ChartComponent`s to arbitrarily access Visual Tree etc. this process is carefully controlled via *Context* interfaces.  Each method of the rendering "pipeline" has a corresponding `interface` intended to provide only the necessary access.