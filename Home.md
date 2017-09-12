# Welcome!
Welcome to the yet-another-chart-component wiki!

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