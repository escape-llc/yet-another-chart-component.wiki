At first this wasn't going to exist, but now it does!

## Why Bother?
This seems like extra work, I know!  However, the benefits are worth the extra organization.

Consider the sample chart on the wiki's Home page.  It's building 3 different series from the same "row" of data.  In earlier version, this caused 3 traversals of the data set, one per series.  With data sources, we get only one.  Now you may correctly note: we have not really reduced the *total* number of operations.  That's true, but that's not where the benefits lie.

## Friends With Benefits
Let's go down the list:

* Dirty tracking: moving the `Dirty` tracking up to the data source now keeps all 3 series "clean" after one pass.
* Axis limits: instead of updating axes on each observation, this bookkeeping is deferred until *after* all observations were seen by all series, and performed once.
* Modifications: any change to the (presumably) `ObservableCollection` is now observed by only one party, which organizes the refresh for all 3 series.
* Orchestration: it's now possible to coordinate/synchronize the changes to multiple series, via animation etc.
* Parallelization: since we can't assume `IEnumerable` is thread-safe across multiple series, the consolidation now opens up the possibility to run all data sources in parallel!