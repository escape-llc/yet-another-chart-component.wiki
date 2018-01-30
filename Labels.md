As should be no surprise, value labels are *a separate component* you configure into the `yacc:Components` collection, at the desired stacking position.

# Value Source
Labels have a *source* which is a `DataSeries` or other `ChartComponent` that provides item values, like `HorizontalRule`.

A value source *may* be tracking multiple values, like a `StackedColumnSeries` or a `CandlestickSeries`.  Instead of making up specialized names for each value (indeed the `StackedColumnSeries` may have an arbitrary number of values), they are simply numbered, and each one is called a **Channel**.  The default channel is zero; additional channels increment from there.

The label component can attach to any channel supported by a data source, using the `ValueChannel` property.

# Label Positioning
Positioning a label is a two-step process, which occurs in *two different coordinate systems*!  This may seem confusing, but makes sense when you see the results.

* Placement: offset occurs in *world* coordinates, because it "naturally" matches the data you are labeling.
* Label: offset occurs in *device* coordinates, because it "naturally" matches the XAML coordinates of the label's `TextBlock`.

Positioning also uses a concept called the *half dimension*, which is simply the width and height divided in half.  The units used are the same as their respective step.

## Placement
The first step is *placement*, which occurs in *world coordinates*, the same as your data values.

For unhinted series, there is no placement step; the placement coordinate is at the *data y-axis value*, and only Label step is applied.

For hinted series, the placement is the "center point" of a geometry, typically a `Rect`.  The coordinates extend in the unit direction along both axes, and is scaled by the rectangle's half-dimension, such that:

* (0,0) is the center point.
* (0,1) is the "starting" point (along y-axis).
* (0,-1) is the "ending" point (along y-axis).

The reason for "starting" and "ending" is related to the next placement data, the *direction* of the geometry.  For example, a column that represents a negative value points "down", otherwise it points "up".

## Label
The second step is *label*, which occurs in XAML *device coordinates*, the same as the label's `TextBlock`.

The `LabelOffset` is used to move the `TextBlock` to its final position, after accounting for the *placement* step, if used.

Label placement starts from the "center point" of the `TextBlock`, and extends in unit direction along both axes, and is scaled by the *actual size* of the `TextBlock`, such that:

* (0,0) is the center point.
* (0,1) shifts the label "up" (visually down but up in y-axis coordinates) by its half-height.
* (0,-1) shifts the label "down" by its half-height.