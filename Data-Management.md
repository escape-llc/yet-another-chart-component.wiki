Just a few sections about organizing data for optimal use with **YACC**.

# Collections
For light use without heavy update frequency, it's perfectly fine to use `ObservableCollection` and build your data up that way.  The `DataSource` automatically taps the events and makes the chart recalculate on every change to the collection.

If you plan on doing very frequent updates to the chart data, like a "rolling window" of a fixed size, you will most definitely **not** want to use anything beyond generic `List` or `IEnumerable`.  Now you correctly note that this collection type *does not* generate any change events, so how does the chart get the update signal?

This is solved with a dependency property on `DataSource` called `ExternalRefresh` that you can fire from inside your *view model* or convenient place.  When this DP changes, `DataSource` sees it and triggers an update, just like it was from `ObservableCollection`, but with more control!

For example, you can make any number of modifications to your `List` before making the signal, so this is more efficient on the chart, in particular, it optimizes *path recycling*:

* the `Delete` does nothing, because we're not an `ObservableCollection`
* the `Add` does nothing, because we're not an `ObservableCollection`
* the `ExternalRefresh` value changes
   * causes a _full render_
   * all paths get recycled, because the element count has not changed since last refresh

Contrast this with the same operations on an `ObservableCollection`, which will:

* the `Delete` immediately generates a delete notification
   * causes a _full render_
   * which will "drop" one path, because there's one fewer element than previous refresh
* the `Add` immediately generates an add notification
   * which causes another _full render_
   * which will "pick up" a new path, because there's one more element than previous refresh

In this code, a timer event regularly "scrolls out" the beginning item, and "scrolls in" a new, random item.  Also note that `AddTail` increments `GroupCounter` it's important *that the value changes* between "signals" or the DP machinery will suppress it.

	protected async void TimerCallback(object ox) {
		await Dispatcher.RunAsync(CoreDispatcherPriority.Normal, ()=> {
			RemoveHead();
			AddTail();
			// Since we're not using ObservableCollection, we MUST trigger a refresh when we're done changing the list
			Changed(nameof(GroupCounter));
		});
	}

And in the XAML we bind the `GroupCounter` in our VM to the `DataSource.ExternalRefresh` DP.

	<yacc:Chart.DataSources>
		<yacc:DataSource x:Name="data" Items="{Binding Data}" ExternalRefresh="{Binding GroupCounter}"/>
	</yacc:Chart.DataSources>

# Data
A few quick sections about organizing data for the chart.

## View Model
By all means use a **View Model** to hold everything in!  The examples in the Demo Application use this technique throughout.

> The demo application now uses classes from our *core package* `eScapeLLC.UWP.Core` on [nuget.org](https://www.nuget.org/profiles/escape-technology-llc) to make building it easier.

	public class ObservationsVM : CoreViewModel {
		readonly Random rnd = new Random();
		public int GroupCounter { get; private set; }
		public double Value1Average { get; private set; }
		public double Value2Average { get; private set; }
		public ObservableCollection<Observation> Data { get; private set; }
		public ObservationsVM(CoreDispatcher dx, IEnumerable<Observation> initial): base(dx) {
			Data = new ObservableCollection<Observation>(initial);
			GroupCounter = Data.Count;
			Recalculate();
		}
		**snip methods that do stuff and call `Recalculate`**
		/// <summary>
		/// Recalculate and trigger INPC.
		/// </summary>
		void Recalculate() {
			if (Data.Count > 0) {
				Value1Average = Data.Average((ob) => ob.Value1);
				Value2Average = Data.Average((ob) => ob.Value2);
			} else {
				Value1Average = 0;
				Value2Average = 0;
			}
			Changed(nameof(Value1Average));
			Changed(nameof(Value2Average));
		}
	}

The main feature is a property representing the `ObservableCollection` or other `IEnumerable` to bind to a `DataSeries` in the chart.  There should be one such property for each data source required.

## Series Data
The `DataSource` machinery is biased toward keeping as much data as possible in a **data holder class** or DAO, for example:

	public class Observation {
		public String Label { get; private set; }
		public double Value1 { get; private set; }
		public double Value2 { get; private set; }
		public DateTimeOffset Timestamp { get; set; } = DateTimeOffset.Now;
		public Observation(String label, double v1, double v2) { Label = label; Value1 = v1; Value2 = v2; }
	}

This also makes it easier to keep the data "lined up" on the category (X) axis and axis labels.

## Values
The infrastructure currently only deals with `double` values; other (integral) data types are coerced to `double`:

* `long`
* `int`, etc.
* `double?` etc. (nullable double, int, short)
* `DateTime` (via the `Ticks` property)

For `Nullable` types, the `null` value is used to produce `double.NaN` (see below).

## Missing Data
You can create "holes" in the chart by using `double.NaN` as the value, and no geometry will render for that data point.

## Calculated Data
If you need series-level calculated values, it's best if you can integrate that into your DAO and bind to it from the chart.

If you need summary-level calculated values, like an *average*, these are best kept in the *view model* and bound to a corresponding *chart decoration* like a `HorizontalRule`.  See the `Recalculate` method above for an example.