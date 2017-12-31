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

## Rendering
The order of the components is the order of drawing, so the above `Chart` draws the value axis grid lines *over top* of everything.  This also controls how the `MarkerSeries` layers with the `ColumnSeries`; it's that way primarily to demonstrate how the `Path`s stack up.

## Legend and Decorations
Other "decorations" like custom background, are simply their own components, instead of "shoehorning" the properties onto some other XAML element.  The goal is "ala carte" visual composition, using multiple "small" components, where *you* have the ultimate control of the stacking order!

Rather than have a dedicated component for this, we take the opposite approach, and simply expose an `ObservableCollection` containing the legend items, for you to bind, stylize, position, animate, etc. in an `ItemsControl` of your choice!  Indeed the demo chart is actually in a `RelativePanel` with additional UI.

```
<RelativePanel Background="{ThemeResource ApplicationPageBackgroundThemeBrush}">
	<TextBlock x:Name="title" HorizontalAlignment="Stretch" TextAlignment="Center" Padding="4" Text="eScape LLC YACC Demo"
		RelativePanel.AlignLeftWithPanel="True" RelativePanel.AlignTopWithPanel="True" RelativePanel.AlignRightWithPanel="True"/>
	<StackPanel x:Name="toolbar" Orientation="Horizontal" Padding="4"
		RelativePanel.Below="title">
		<CheckBox x:Name="cb_yaxis_grid" Content="Value (Y) axis grid" IsChecked="True"/>
		<Button x:Name="add_item" Margin="2,0" Content="Add Item" Click="add_item_Click"/>
		<Button x:Name="remove_head" Margin="2,0" Content="Remove Head" Click="remove_head_Click"/>
		<Button x:Name="add_and_remove_head" Margin="2,0" Content="Both" Click="add_and_remove_head_Click"/>
	</StackPanel>
	<yacc:Chart x:Name="chart"> ...snip... </yacc:Chart>
	<Border Background="DarkGray" CornerRadius="4" BorderBrush="White" BorderThickness="2" Margin="0,8,8,0" RelativePanel.AlignRightWith="chart" RelativePanel.AlignTopWith="chart">
		<ItemsControl x:Name="legend" Margin="2" Padding="2" ItemsSource="{Binding ElementName=chart,Path=LegendItems}" ItemTemplate="{StaticResource LegendItem}"/>
	</Border>
</RelativePanel>
```

So we took the liberty of making a fancy `Border` around the `ItemsControl` hosting the *Legend*, and positioning it in the `RelativePanel`.

## View Model
Hooking in the data is straightforward; here's some C# for you!  The `DataSource` is biased toward "instance" data, like the properties of a `class` (see below).  This encourages collecting the chart's values into a single instance, rather than having "parallel arrays" of single values, though that is also supported.

A *very primordial* View Model classes:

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
![yacc demo screen shot](http://escape-technology-llc.com/mobile/wp-content/gallery/main/yacc-chart-demo-4.png)