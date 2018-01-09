We started out proxying the various individual properties of `Path` etc. but ultimately ended up with `Style` properties for all visual elements.  The makes the surface area of components smaller, and keeps you in control.

## Paths
The primary styleable element in a `Chart` is a `Path`.  Every `DataSeries` has the `PathStyle` property for you to control.

## Text Blocks
The next element that can be adjusted is `TextBlock` which is used primarily for axis elements, like *tick labels*.

## Style Control
There are certain calculated values where the `ChartComponent` subclass "overrides" and you cannot style, e.g. the `Width` of a `TextBlock`, and its `Canvas` attached properties.

## Default Styles
There is currently little support for "default" styles; failing to supply a `Style` may cause an apparent "failure" to draw, but the drawing is actually *invisible*.