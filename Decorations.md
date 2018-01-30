**Decorations** are basically everything that's not presenting a series or an axis.

## Internal Decorations
Internal chart "decorations" like custom data area background, value labels, etc., are their own components within the `yacc:Chart.Components` collection.  The goal is "ala carte" visual composition, using multiple "small" components, where *you* have control of the stacking order.

Want a semi-transparent "haze" over your data series?  Simply put the "background" last, so it renders on top!

## External Decorations
Other chart "elements" which may appear either within the `Chart` bounding box, or outside it, are handled differently.

### Title
There is no chart title *property*; we rely on *you* to provide a presentation, if desired.  Series have a `Title` property; these are exposed via the `Legend` class and the `LegendItems` collection.

### Legend
Rather than make the *legend* a component, we took the opposite approach, and expose it as *data*: an `ObservableCollection` containing the legend items, for you to bind, stylize, position, animate, etc. in an `ItemsControl` of your choice!  Indeed, the demo chart is actually in a `RelativePanel` with additional UI, as shown below:

```
<RelativePanel Background="{ThemeResource ApplicationPageBackgroundThemeBrush}">
	<CommandBar x:Name="toolbar"
		RelativePanel.AlignTopWithPanel="True">
		<CommandBar.PrimaryCommands>
			<AppBarToggleButton IsChecked="True" x:Name="cb_legend" Label="Toggle" Content="Legend"/>
			<AppBarToggleButton IsChecked="True" x:Name="cb_grid" Label="Toggle" Content="Grid"/>
			<AppBarToggleButton IsChecked="True" x:Name="cb_band" Label="Toggle" Content="Band"/>
			<AppBarButton x:Name="add_head" Content="+[0]" Label="Add Head" Click="Add_head_Click"/>
			<AppBarButton x:Name="add_tail" Content="+ [N]" Label="Add End" Click="Add_item_Click"/>
			<AppBarButton x:Name="remove_head" Content="-[0]" Label="Delete Head" Click="Remove_head_Click"/>
			<AppBarButton x:Name="remove_tail" Content="-[N]" Label="Delete End" Click="Remove_tail_Click"/>
			<AppBarButton x:Name="add_and_remove_head" Content="-[0]+[N]" Label="Scroll" Click="Add_and_remove_head_Click"/>
		</CommandBar.PrimaryCommands>
	</CommandBar>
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
