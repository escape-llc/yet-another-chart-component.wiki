We started out proxying the various individual properties of `Path` etc. but ultimately ended up with `Style` properties for all visual elements.  This makes the surface area of components smaller, and keeps you in control.

## Paths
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

## Text Blocks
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

## Style Control
There are certain calculated values where the `ChartComponent` subclass "overrides" and you cannot style, e.g. the `Width` of a `TextBlock`, and its `Canvas` attached properties.

## Default Styles
There is a `Theme` component for "default" styles; failing to supply a `Style` will cause components to "fall back" to styles defined in the `Theme`.  There is a *default theme* hard-coded into the `generic.xaml` of the package, and you can define your own `Theme` in XAML and apply it to the `Chart.Theme` property via `StaticResource` etc.