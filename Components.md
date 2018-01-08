The rendering subsystem is broken down into many small interfaces.  Every `ChartComponent` subclass *should* implement (a subset of) the core "require" interfaces:

* `IRequireLayout`: claim space for rendering.
* `IRequireLayoutComplete`: be notified of final size and position.
* One of the following:
   * `IRequireRender`: create `Geometry` for *non-series* components (e.g. *decorations* and *axes*).
   * `IDataSourceRenderer`: hooks into `DataSource` rendering pipeline (DSRP).
* `IRequireAfterAxesFinalized`: be notified when axis-extent transfer for all components is completed.
   * *Must not* be implemented by `IChartAxis` components.
* `IRequireTransforms`: adjust `Path` geometry `Transform`s based on current size.

and the Visual Tree related interface:

* `IRequireEnterLeave`: obtain `Layer`, undo the effects of *enter*

## Visual Tree
Notice that `ChartComponent`s do not directly participate in the Visual Tree!  Recall that `Chart` owns the root of the VT, via a `Canvas` in its control template.  Instead components add the individual drawable elements required, in particular `Path` with associated `Geometry`.

A good example is an *Axis*.  It has several visual elements:

* the axis "bar" (via `Path`)
* the list of labels (via `TextBlock`s)

Because `ChartComponent` gets access to the rendering areas available (its own plus the *common* area), it can place elements wherever necessary, and adjust `Transform`s as required, usually a different `Transform` for each `Path`.
