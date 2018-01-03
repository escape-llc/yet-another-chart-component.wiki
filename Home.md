Welcome to the yet-another-chart-component wiki!

# NuGet
From *Package Manager Console*:

```
   PM> Install-Package eScapeLLC.UWP.Charts
```
[Package page on nuget.org](https://www.nuget.org/packages/eScapeLLC.UWP.Charts/)

## Note
This documentation wiki is tied to the **current commit**, and not the **current package version**!  There will be periods where these are out-of-sync.

# Goals
* XAML-oriented chart components.
* Entire chart renders into a single `Canvas` using `Path`, `Geometry` etc.
* Minimal reprocessing of series data.
* Efficient resize behavior via transforms.
* Independent data sources and series components.
* "A la carte" visuals composition.
* Simple to use!

# Example XAML
Let's get started!  Here is the chart from the sample application, with a data source and some series in it:

```
<yacc:Chart x:Name="chart" Background="Black" Padding="32" HorizontalContentAlignment="Stretch" VerticalContentAlignment="Stretch"
	RelativePanel.Below="toolbar" RelativePanel.AlignBottomWithPanel="True" RelativePanel.AlignLeftWithPanel="True" RelativePanel.AlignRightWithPanel="True">
	<yacc:Chart.DataSources>
		<yacc:DataSource x:Name="data" Items="{Binding Data}"/>
	</yacc:Chart.DataSources>
	<yacc:Chart.Components>
		<yacc:Background Fill="{StaticResource series-background}"/>
		<yacc:CategoryAxis x:Name="xaxis" Side="Bottom" AxisFill="{StaticResource red}"
			LabelForeground="{StaticResource limegreen}" />
		<yacc:ColumnSeries DataSourceName="data" ValuePath="Value1" CategoryLabelPath="Label" Title="Value 1 Bar"
			ValueAxisName="yaxis" CategoryAxisName="xaxis"
			Stroke="DarkOrchid" Fill="{StaticResource blue-to-green}" BarOffset=".25" BarWidth=".25" />
		<yacc:MarkerSeries DataSourceName="data" ValuePath="Value1" Title="Value 1 Marker"
			ValueAxisName="yaxis" CategoryAxisName="xaxis" CategoryAxisOffset=".5"
			Stroke="{StaticResource red}" Fill="{StaticResource blue}">
			<yacc:MarkerSeries.MarkerTemplate>
				<DataTemplate>
					<!-- Center and RadiusY are calculated based on current size -->
					<EllipseGeometry RadiusX=".1" RadiusY=".1" />
				</DataTemplate>
			</yacc:MarkerSeries.MarkerTemplate>
		</yacc:MarkerSeries>
		<yacc:ColumnSeries DataSourceName="data" ValuePath="Value2" Title="Value 2 Bar"
			ValueAxisName="yaxis" CategoryAxisName="xaxis"
			Stroke="DarkOrchid" Fill="{StaticResource green-to-blue}" BarOffset=".5" BarWidth=".25" />
		<yacc:LineSeries DataSourceName="data" ValuePath="Value2" Title="Value 2 Line"
			ValueAxisName="yaxis" CategoryAxisName="xaxis" CategoryAxisOffset=".5"
			Stroke="{StaticResource green}" StrokeThickness="5"
			StrokeLineJoin="Round" StrokeStartLineCap="Round" StrokeEndLineCap="Round" />
		<yacc:ValueAxis x:Name="yaxis" Side="Left" AxisFill="{StaticResource red}"
			GridStroke="{StaticResource gray}" LabelForeground="{StaticResource limegreen}"
			LabelFormatString="F1"
			GridVisibility="{Binding ElementName=cb_yaxis_grid, Path=IsChecked, Converter={StaticResource b2v}}" />
	</yacc:Chart.Components>
</yacc:Chart>
```

XAML is current as of latest commit.

## XAML
That seems quite verbose just to "make a chart", but the amount of flexibility provided makes up for it!

One thing to notice is liberal use of `x:Name` attributes to "name" things.  This is used as a simple way to "connect" components to each other, e.g. series and axes, series and data sources.  These properties end in `Name`.

Connecting to data source values is via the "member path" binding syntax; these properties end in `Path`.

## Data
You likely have the data in one or more collections, ideally an `IList` or other `IEnumerable`.  These go into the `yacc:Chart.DataSources` collection.  Each `yacc:DataSource` element refers to a collection via *data binding*.

## Rendering
The visual elements making up a chart go into the `yacc:Chart.Components` collection.  A *visual element* is very loosely defined: background, axes, grid lines, and series are the ones currently available, but other "decorations" are coming.

The order of the components is the order of drawing (standard for XAML visual trees), so the above `Chart` draws the value axis grid lines *over top* of everything.  This also controls how the `MarkerSeries` layers with the `ColumnSeries`; it's that way primarily to demonstrate how the `Path`s stack up.

## View Model
Hooking in the data is straightforward; see below for some C#!  The `DataSource` is biased toward "instance" data, like the properties of a `class` (see below).  This encourages collecting the chart's values into a single instance, rather than having "parallel arrays" of single values, though that is also supported.

A *very primordial* View Model classes (from the demo application):

```
public class Observation {
	public String Label { get; private set; }
	public double Value1 { get; private set; }
	public double Value2 { get; private set; }
	public DateTimeOffset Timestamp { get; set; } = DateTimeOffset.Now;
	public Observation(String label, double v1, double v2) { Label = label; Value1 = v1; Value2 = v2; }
}
public class ViewModel {
	readonly Random rnd = new Random();
	public int GroupCounter { get; set; }
	public ObservableCollection<Observation> Data { get; private set; } = new ObservableCollection<Observation>();
	public void AddItem() {
		GroupCounter++;
		var obs = new Observation($"Group {GroupCounter}", 10*rnd.NextDouble() - 5, 10*rnd.NextDouble() - 4);
		Data.Add(obs);
	}
	public void RemoveHead() {
		Data.RemoveAt(0);
	}
	public void AddAndRemoveHead() {
		RemoveHead();
		AddItem();
	}
}
```
This is yucky (I know)!  Just for the sake of example.

And then creation just assigns the `DataContext` to the `Page` and our work here is done!

```
var vm = new ViewModel();
vm.Data.Add(new Observation("Group 1", -0.5, 0.02));
vm.Data.Add(new Observation("Group 2", 3, 10));
vm.Data.Add(new Observation("Group 3", 2, 5));
vm.Data.Add(new Observation("Group 4", 3, -10));
vm.Data.Add(new Observation("Group 5", 4, -5));
vm.Data.Add(new Observation("Group 6", -5.25, 0.04));
DataContext = vm;
```

Thanks Data Binding!

Notice we are not using a "scaled" X-axis, but rather a "category" X-axis, which is a series of discrete "cells" within which the series are positioned in a "relative" fashion; each "cell" internally ranges from [0..1] and is the unit for `CategoryAxisOffset` et al.

## Screen Shot

And this is what we currently get from the above XAML and code:
![yacc demo screen shot](http://escape-technology-llc.com/mobile/wp-content/gallery/main/yacc-chart-demo-5.png)