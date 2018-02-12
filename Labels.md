As should be no surprise, value labels are *a separate component* you configure into the `yacc:Components` collection, at the desired stacking position.  Also notice that there's only **one** label component; it can label anything!

# Value Source
Labels have a *source* (via the `SourceName` property) which is a `ChartComponent` that provides item values (see below).

## Channels
A source *may* be tracking multiple values, like a `StackedColumnSeries` or a `CandlestickSeries`.  Instead of making up specialized names for each value (indeed the `StackedColumnSeries` may have an arbitrary number of values), they are simply numbered, and each one is called a **Channel** (think: Data Acquisition).  The default channel is zero; additional channels increment from there.

The label component can attach to any channel supported by its source, using the `ValueChannel` property.

## Interfaces
The core of the label infrastructure starts with the source-implemented `IProvideSeriesItemValues` and `ISeriesItem` interfaces.  This provides a "uniform" view of a component's data.  Any `ChartComponent` *may* implement this, so any component that tracks a value can be labelled.

Different components extend their `ISeriesItem` via additional interfaces that describe "slices" of features:

* `ISeriesItemValue` tracks a single value/channel, e.g. `ColumnSeries`, `HorizontalRule`.
* `ISeriesItemValues` tracks multiple values, e.g. `StackedColumnSeries`, `HorizontalBand`.
* `IProvidePlacement` has geometry information for enhanced placement.

# Label Positioning
Positioning a label is a two-step process, which occurs in *two different coordinate systems*!  This may seem confusing, but makes sense when you see the results.

* Placement: offset occurs in *world* coordinates, because it "naturally" matches the data you are labeling.
* Label: offset occurs in *device* coordinates, because it "naturally" matches the XAML coordinates of the label's `TextBlock`.

> _Important_: the y-axis of these two systems go in __opposite directions__!

Positioning also uses a concept called the *half dimension*, which is simply the width and height divided in half.  The units used are the same as their respective step.  This is also "natural" because when centered, exactly **half** the width and height are on either side of the center point!

This choice of basis makes an NDC for uniform positioning adjustments around a center point that are transform-invariant.

## Placement Step
The first step is *placement*, which occurs in *world coordinates*, the same as your data values.  This step locates a point on the series geometry for placing the label (in the second step below).

For *unhinted* series, there is no placement step, e.g. `MarkerSeries`; the placement coordinate is at the *data value*, and only the Label step is applied.

For *hinted* series, the placement is the "center point" of a geometry, typically a `Rect`.  The coordinates extend in the unit direction along both axes, and is scaled by the rectangle's half-dimension, such that:

* (0,0) is the center point.
* (0,1) is the "ending" point (along y-axis).
* (0,-1) is the "starting" point (along y-axis).

The reason for "starting" and "ending" is related to the next placement data, the *direction* of the geometry.  For example, a column that represents a negative value starts at *zero* and ends at *a negative number* i.e. it points "down", otherwise it points "up".

This accounting for the direction allows the placement offset to be the same, and still produce the desired results: mirrored y-axis placement.  For example, a label "outside" a rectangle, remains so on either side of the y-axis zero line.  A simple non-mirrored offset would place the "upper" labels outside, but the "lower" labels *inside*!

## Label Step
The second step is *label*, which occurs in XAML *device coordinates*, the same as the label's `TextBlock`.  The starting point for this step, is the *world coordinate* that results from the Position step (if used), otherwise is the *data value* coordinate.

The placement world coordinates are translated into XAML device coordinates, and this becomes the *center point* for the `TextBlock`.  The `LabelOffset` is used to move the `TextBlock` to its final position.

The default values of `PlacementOffset` and `LabelOffset` create a label placement where the `TextBlock` is directly centered over the *placement* coordinates, which typically ends up in the "center" of the series geometry.

Label placement starts from the "center point" of the `TextBlock`, and extends in unit direction along both axes, and is scaled by (half-dimension of) the *actual size* of the `TextBlock`, such that:

* (0,0) is the center point.
* (0,1) shifts the label "up" (visually __down__ but up in y-axis coordinates) by its half-height.
* (0,-1) shifts the label "down" (visually __up__) by its half-height.

The label step also takes account of the geometry's direction, so the label moves in a matching direction of the position.