# Welcome!
Welcome to the yet-another-chart-component wiki!

# NuGet
At some point you can do this:
```
   PM> Install-Package eScapeLLC.UWP.Charts
```

# Goals
* XAML-oriented chart components.
* Entire chart renders into a single `Canvas` using `Path`, `Geometry` etc.
* Minimize reprocessing of series data.
* Efficient resize behavior.
* Independent `DataSource` per series component.
* Axis control.
* Easy to use!

# Example XAML
Let's get started!  Here is a quick example of a chart with a couple series in it:

```
	<yacc:Chart x:Name="cx" Grid.Row="2" Background="Black" Padding="16" HorizontalContentAlignment="Stretch" VerticalContentAlignment="Stretch">
		<yacc:Chart.Components>
			<yacc:CategoryAxis x:Name="xaxis" Side="Bottom" AxisFill="{StaticResource red}" />
			<yacc:ValueAxis x:Name="yaxis" Side="Left" AxisFill="{StaticResource red}"
				GridStroke="{StaticResource gray}" LabelForeground="{StaticResource limegreen}"
				LabelFormatString="F1"
				GridVisibility="{Binding ElementName=cb_yaxis_grid, Path=IsChecked, Converter={StaticResource b2v}}" />
			<yacc:ColumnSeries DataSource="{Binding Data}" ValueMemberPath="X"
				ValueAxisName="yaxis" CategoryAxisName="xaxis"
				Stroke="DarkOrchid" Fill="{StaticResource blue-to-green}" BarOffset=".25" BarWidth=".25" />
			<yacc:ColumnSeries DataSource="{Binding Data}" ValueMemberPath="Y"
				ValueAxisName="yaxis" CategoryAxisName="xaxis"
				Stroke="DarkOrchid" Fill="{StaticResource green-to-blue}" BarOffset=".5" BarWidth=".25" />
			<yacc:LineSeries DataSource="{Binding Data}" ValueMemberPath="Y"
				ValueAxisName="yaxis" CategoryAxisName="xaxis" CategoryAxisOffset=".5"
				Stroke="{StaticResource green}" StrokeThickness="5" StrokeLineJoin="Round" StrokeStartLineCap="Round" StrokeEndLineCap="Round" />
		</yacc:Chart.Components>
	</yacc:Chart>
```

XAML is current as of [this commit](https://github.com/escape-llc/yet-another-chart-component/commit/d89cb6c57254f4fd428f73809f8895d982504202).

This is evolving, but it gives you a great view of what the rendering properties are, and what the VM binding looks like.

## View Model

Hooking in the data is pretty straightforward; here's some C# for you!  First *very primordial* View Model classes:

	public class Observation {
		public double X { get; set; }
		public double Y { get; set; }
		public DateTimeOffset Timestamp { get; set; } = DateTimeOffset.Now;
		public Observation(double xx, double yy) { X = xx; Y = yy; }
	}
	public class ViewModel {
		public ObservableCollection<Observation> Data { get; private set; } = new ObservableCollection<Observation>();
	}

This is yucky!  Just for the sake of example.

And then creation just assigns the `DataContext` to the `Page` and our work here is done!

	var vm = new ViewModel();
	vm.Data.Add(new Observation(0, 0));
	vm.Data.Add(new Observation(1, 10));
	vm.Data.Add(new Observation(2, 5));
	vm.Data.Add(new Observation(3, -10));
	vm.Data.Add(new Observation(4, -5));
	vm.Data.Add(new Observation(5, 0));
	DataContext = vm;

Thanks Data Binding!

## Screen Shot

And this is what we currently get from the above XAML and code:
![yacc demo screen shot](http://escape-technology-llc.com/mobile/wp-content/gallery/main/yacc-chart-demo-2.png)