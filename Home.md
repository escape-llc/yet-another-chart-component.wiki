# Welcome!
Welcome to the yet-another-chart-component wiki!

# NuGet
At some point you can do this:
```
   PM> Install-Package eScapeLLC.UWP.Charts
```

# Goals
* XAML-oriented chart components.
* Entire chart renders into a single `Canvas` with `Path`, `Geometry` etc..
* Independent `DataSource` per series component.
* Axis control.
* Easy to use!

# Example XAML
Let's get started!  Here is a quick example of a chart with a couple series in it:

	<charts:Chart x:Name="cx" Grid.Row="2" Background="Beige" Padding="16" HorizontalContentAlignment="Stretch" VerticalContentAlignment="Stretch">
		<charts:Chart.Components>
			<charts:CategoryAxis x:Name="xaxis" AxisFill="{StaticResource black}" />
			<charts:ValueAxis x:Name="yaxis" Side="Left" AxisFill="{StaticResource red}" GridStroke="{StaticResource gray}" LabelForeground="{StaticResource limegreen}" LabelFormatString="F1"
				GridVisibility="{Binding ElementName=cb_yaxis_grid,Path=IsChecked,Converter={StaticResource b2v}}" />
			<charts:ColumnSeries DataSource="{Binding Data}" ValueMemberPath="X" ValueAxisName="yaxis" CategoryAxisName="xaxis" Brush="{StaticResource blue-to-green}" />
			<charts:LineSeries DataSource="{Binding Data}" ValueMemberPath="Y" ValueAxisName="yaxis" CategoryAxisName="xaxis"
				Brush="{StaticResource green}" StrokeThickness="5" StrokeLineJoin="Round" StrokeStartLineCap="Round" StrokeEndLineCap="Round" />
		</charts:Chart.Components>
	</charts:Chart>

XAML is current as of [this commit](https://github.com/escape-llc/yet-another-chart-component/commit/37f0883218e78f210693ce5a175aafed416ee383).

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
![yacc demo screen shot](http://escape-technology-llc.com/mobile/wp-content/gallery/main/yacc-chart-demo.png)