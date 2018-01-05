## Internal Decorations
Internal chart "decorations" like custom data area background, are their own components within the `yacc:Chart.Components` collection.  The goal is "ala carte" visual composition, using multiple "small" components, where *you* have control of the stacking order.

Want a semi-transparent "haze" over your data series?  Simply put the "background" last, so it renders on top!

## External Decorations
Other chart "elements" which may appear either within the `Chart` bounding box, or outside it, are handled differently.

### Title
There is no chart title *property*; we rely on *you* to provide a presentation, if desired.  Series have a `Title` property; these are exposed via the `Legend` class and the `LegendItems` collection.

### Legend
Rather than make the *legend* a component, we took the opposite approach, and expose it as *data*: an `ObservableCollection` containing the legend items, for you to bind, stylize, position, animate, etc. in an `ItemsControl` of your choice!  Indeed, the demo chart is actually in a `RelativePanel` with additional UI, as shown below:

```
<RelativePanel Background="{ThemeResource ApplicationPageBackgroundThemeBrush}">
	<TextBlock x:Name="title" HorizontalAlignment="Stretch" TextAlignment="Center" Padding="4" Text="eScape LLC YACC Demo"
		RelativePanel.AlignLeftWithPanel="True" RelativePanel.AlignTopWithPanel="True" RelativePanel.AlignRightWithPanel="True"/>
	<StackPanel x:Name="toolbar" Orientation="Horizontal" Padding="4"
		RelativePanel.Below="title">
		<CheckBox x:Name="cb_yaxis_grid" Style="{StaticResource cbStyle}" Content="Value (Y) axis grid" IsChecked="True"/>
		<CheckBox x:Name="cb_rule_value1" Style="{StaticResource cbStyle}" Content="Value1 Avg" IsChecked="True"/>
		<CheckBox x:Name="cb_rule_value2" Style="{StaticResource cbStyle}" Content="Value2 Avg" IsChecked="True"/>
		<CheckBox x:Name="cb_legend" Style="{StaticResource cbStyle}" Content="Legend" IsChecked="True"/>
		<Button x:Name="add_head" Style="{StaticResource btnStyle}" Content="+ Head" Click="add_head_Click"/>
		<Button x:Name="add_tail" Style="{StaticResource btnStyle}" Content="+ Tail" Click="add_item_Click"/>
		<Button x:Name="remove_head" Style="{StaticResource btnStyle}" Content="- Head" Click="remove_head_Click"/>
		<Button x:Name="remove_tail" Style="{StaticResource btnStyle}" Content="- Tail" Click="remove_tail_Click"/>
		<Button x:Name="add_and_remove_head" Style="{StaticResource btnStyle}" Content="- Head, + Tail" Click="add_and_remove_head_Click"/>
	</StackPanel>
	<yacc:Chart x:Name="chart"> ...snip... </yacc:Chart>
	<TextBlock x:Name="title" Style="{StaticResource Title}" Text="YACC Demonstration Chart"
		RelativePanel.AlignTopWith="chart" RelativePanel.AlignHorizontalCenterWithPanel="True"/>
	<Image Source="ms-appx:/Assets/Square44x44Logo.scale-100.png" Style="{StaticResource Logo}"
		RelativePanel.LeftOf="title" RelativePanel.AlignVerticalCenterWith="title" />
	<Border Style="{StaticResource Legend}"
		Visibility="{Binding ElementName=cb_legend,Path=IsChecked}"
		RelativePanel.AlignRightWith="chart" RelativePanel.AlignTopWith="chart">
		<ItemsControl x:Name="legend" Margin="2" Padding="2"
			ItemsSource="{Binding ElementName=chart,Path=LegendItems}"
			ItemTemplate="{StaticResource LegendItem}"/>
	</Border>
</RelativePanel>
```

`Style`s omitted to protect the innocent.

We took the liberty of putting a fancy `Border` around the `ItemsControl` hosting the *Legend*, and positioning everything in the `RelativePanel`.  An `ElementName` binding for `ItemsSource` and an `ItemTemplate` complete the hook-up.

Note the XAML ordering; this is important so the *legend* appears on top!  Or, if you are a fan of `Canvas.ZIndex` go right ahead and use that.

## Data Template
As of current commit, the `Legend` implementation is very simple, as this `DataTemplate` demonstrates:

```
<DataTemplate x:Key="LegendItem">
	<Grid Padding="2">
		<Grid.ColumnDefinitions>
			<ColumnDefinition Width="Auto"/>
			<ColumnDefinition Width="*"/>
		</Grid.ColumnDefinitions>
		<Rectangle Fill="{Binding Fill}" Stroke="{Binding Stroke}" Width="24" />
		<TextBlock Grid.Column="1" Margin="4,0,0,0" Foreground="White" FontSize="10" Text="{Binding Title}"/>
	</Grid>
</DataTemplate>
```

This is simply a color "swatch" and the series title (supplied via XAML).
