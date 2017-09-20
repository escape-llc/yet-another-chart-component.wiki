Welcome to the yet-another-chart-component wiki!

# NuGet
At some point you can do this:
```
   PM> Install-Package eScapeLLC.UWP.Charts
```

# Goals
* XAML-oriented chart components.
* Entire chart renders into a single `Canvas` using `Path`, `Geometry` etc.
* Minimal reprocessing of series data.
* Efficient resize behavior via transforms.
* Independent data sources and series components.
* "A la carte" visuals composition.
* Easy to use!

# Example XAML
Let's get started!  Here is a quick example of a chart with a data source and a some series in it:

```
<yacc:Chart x:Name="cx" Grid.Row="2" Background="Black" Padding="32" HorizontalContentAlignment="Stretch" VerticalContentAlignment="Stretch">
	<yacc:Chart.DataSources>
		<yacc:DataSource x:Name="data" Items="{Binding Data}"/>
	</yacc:Chart.DataSources>
	<yacc:Chart.Components>
		<yacc:CategoryAxis x:Name="xaxis" Side="Bottom" AxisFill="{StaticResource red}"
			LabelForeground="{StaticResource limegreen}" />
		<yacc:ColumnSeries DataSourceName="data" ValuePath="Value1" CategoryLabelPath="Label"
			ValueAxisName="yaxis" CategoryAxisName="xaxis"
			Stroke="DarkOrchid" Fill="{StaticResource blue-to-green}" BarOffset=".25" BarWidth=".25" />
		<yacc:MarkerSeries DataSourceName="data" ValuePath="Value1"
			ValueAxisName="yaxis" CategoryAxisName="xaxis" CategoryAxisOffset=".5"
			Stroke="{StaticResource red}" Fill="{StaticResource blue}">
			<yacc:MarkerSeries.Marker>
				<EllipseGeometry Center="0,0" RadiusX=".1" RadiusY=".1" />
			</yacc:MarkerSeries.Marker>
		</yacc:MarkerSeries>
		<yacc:ColumnSeries DataSourceName="data" ValuePath="Value2"
			ValueAxisName="yaxis" CategoryAxisName="xaxis"
			Stroke="DarkOrchid" Fill="{StaticResource green-to-blue}" BarOffset=".5" BarWidth=".25" />
		<yacc:LineSeries DataSourceName="data" ValuePath="Value2"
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

This is evolving, but it gives you a great view of what the rendering properties are, and what the VM binding looks like.

One thing to notice is liberal use of `x:Name` attributes to "name" things.  This is used as a simple way to "connect" components to each other, e.g. series and axes, series and data sources.  These properties end in `Name`.

Connecting to data source values is via the "member path" binding syntax; these properties end in `Path`.

## Rendering
The order of the components is the order of drawing, so the above `Chart` draws the value axis grid lines *over top* of everything.  This also controls how the `MarkerSeries` layers with the `ColumnSeries`; it's that way primarily to demonstrate how the `Path`s layer up.

## View Model

Hooking in the data is pretty straightforward; here's some C# for you!  First *very primordial* View Model classes:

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

## Screen Shot

And this is what we currently get from the above XAML and code:
![yacc demo screen shot](http://escape-technology-llc.com/mobile/wp-content/gallery/main/yacc-chart-demo-3.png)