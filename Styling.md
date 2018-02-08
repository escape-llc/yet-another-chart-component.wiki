We started out proxying the various individual properties of `Path` etc. but ultimately ended up with `Style` properties for all visual elements.  This makes the surface area of components smaller, and keeps you in control.

# Paths
The primary styleable element in a `Chart` is a `Path`.  Every `DataSeries` has the `PathStyle` property for you to control.

Some examples from the demo chart:

	<Style x:Key="Column_v1" TargetType="Path">
		<Setter Property="Stroke" Value="DarkOrchid"/>
		<Setter Property="StrokeThickness" Value="1"/>
		<Setter Property="Fill" Value="{StaticResource blue-to-green}"/>
	</Style>
	<Style x:Key="Column_v2" TargetType="Path">
		<Setter Property="Stroke" Value="DarkOrchid"/>
		<Setter Property="StrokeThickness" Value="1"/>
		<Setter Property="Fill" Value="{StaticResource green-to-blue}"/>
	</Style>
	<Style x:Key="Marker_v1" TargetType="Path">
		<Setter Property="Stroke" Value="Red"/>
		<Setter Property="StrokeThickness" Value="1"/>
		<Setter Property="Fill" Value="Blue"/>
	</Style>
	<Style x:Key="Line_v2" TargetType="Path">
		<Setter Property="Stroke" Value="Green"/>
		<Setter Property="StrokeThickness" Value="5"/>
		<Setter Property="StrokeLineJoin" Value="Round"/>
		<Setter Property="StrokeStartLineCap" Value="Round"/>
		<Setter Property="StrokeEndLineCap" Value="Round"/>
	</Style>

# Text Blocks
The next element that can be adjusted is `TextBlock` which is used for elements, like *axis tick* and *value* labels.

Again examples from the demo chart:

	<Style x:Key="ValueAxisLabel" TargetType="TextBlock">
		<Setter Property="Foreground" Value="White"/>
		<Setter Property="FontStyle" Value="Italic"/>
		<Setter Property="FontSize" Value="12"/>
		<Setter Property="TextAlignment" Value="Right"/>
		<Setter Property="VerticalAlignment" Value="Center"/>
		<Setter Property="HorizontalAlignment" Value="Right"/>
	</Style>
	<Style x:Key="CategoryAxisLabel" TargetType="TextBlock">
		<Setter Property="Foreground" Value="LimeGreen"/>
		<Setter Property="FontWeight" Value="Bold"/>
		<Setter Property="FontSize" Value="12"/>
		<Setter Property="TextAlignment" Value="Center"/>
		<Setter Property="VerticalAlignment" Value="Center"/>
		<Setter Property="HorizontalAlignment" Value="Center"/>
	</Style>

# Style Control
There are certain calculated values where the `ChartComponent` subclass "overrides" and you cannot style, e.g. the `Width` of a `TextBlock`, and its `Canvas` attached properties.

# Rotated Category Axis Labels
A common requirement is to rotate the category axis labels, so they can fit without clipping or interfering with adjacent labels.

As you may imagine, in YACC this is accomplished with the `Style` you supply to the axis `LabelStyle` property.  There are only a couple things to remember, but first, here's the `Style` for a rotated label:

	<Style x:Key="LabelRotated" BasedOn="{StaticResource CategoryAxisLabel}" TargetType="TextBlock">
		<Setter Property="Width" Value="Auto"/>
		<Setter Property="RenderTransformOrigin" Value=".5,.5"/>
		<Setter Property="RenderTransform">
			<Setter.Value>
				<TransformGroup>
					<RotateTransform Angle="-90" CenterX="0" CenterY="0"/>
					<TranslateTransform X="0" Y="32"/>
				</TransformGroup>
			</Setter.Value>
		</Setter>
	</Style>

* To "trigger" the correct positioning, you _must_ have a `Setter` for the `Width` property to `Auto`.
   * This must be in the "immediate" `Style`, not one it is `BasedOn`.
   * This changes the positioning to centered in the "cell", for ease of rotating the label.
   * This also disables any forced `Width` that would otherwise be done.
* You must also set the `RenderTransformOrigin` to (.5,.5) so it rotates around the "center" of the `TextBlock`.
* A `TransformGroup` is necessary, because after the label rotates, part of it will be "sticking out" into the chart data area.
   * The `TranslateTransform` compensates for this artifact, and it _must_ be _after_ the `RotateTransform`.
   * It is _after_ so it can operate on the _rotated_ text.
   * Adjust the `Y` offset until you achieve desirable layout.

To ensure the axis is overall tall enough to contain the labels, use the axis `MinHeight` property.

# Default Styles
There is a `Theme` component for "default" styles; failing to supply a `Style` will cause components to "fall back" to styles defined in the `Theme`.  There is a *default theme* hard-coded into the `generic.xaml` of the package, and you can define your own `Theme` in XAML and apply it to the `Chart.Theme` property via `StaticResource` etc.