The Time Series module in iNZight is getting fairly outdated. It needs a really firm upgrade.

### Important consideration & decision

Will the iNZight Time Series retain animation (for learning) capabilities, or would these be better of separated into an online ("interactive") javascript-controlled application. That way the animation wouldn't need to be fixed up for slow devices (most of them now...) and instead the package could be rewritten more purely for analysis...


### Date formats

The first issue is the extremely limited number of methods for coding date formats. iNZightTS only recognises:
  - 2014M01, 1987M10, ...
  - 2014Q01, 2001Q03, ...
which doesn't cover anything even remotely standard.

We want to be able to read in _any_ standard type of date (and maybe even non-standard), even if some require user input to get it right. For example, `2014-04-01` would be the most standard way. But maybe someone has been given data in the form `01042014` to mean "the first of April, 2014". We just provide a simple (standard) method of specifying the format, `%d%M%Y`.


### User Interaction Work Flow

I wasn't sure what to call this section, but there you go. Essentially, __what does the user see when they open the module?__

This would be idea:
1. Click __Advanced__ > __Time Series__
2. A window pops up, asking the user to select a time variable. Of course, iNZight has already scanned the columns to see if any are time variables, and the first one it thinks is right is selected.
3. Under that, a description of the data is given:
  "Quarterly data, starting in Quarter 2 of 2002." (or something to that effect).
4. If iNZight can't figure it out, it just asks!
  - What's the frequency of observations? Quarter? Ok!
  - What _quarter_ does the time series start in? The 2nd? Sweet!
  - And what year did data collection start? 2010? Alright, let's do this!

  Of course, "daily" should be an option, in which case we need to know is it a 5 day week? 7? A few standard ones like that, and then a completely general one (I have data starting from 35 with a period of 13 starting in period 7). 
5. OK - user is finished dealing with time information. Moving on!


### The interface

Some work has gone into making the time series module sit inside the main iNZight window (just like Add to Plot does). It shouldn't need too much work.


### The plots (i.e., `iNZightTS`)

This package needs a massive working over. The plots should go into the main iNZight window (to reduce the number of windows flying around), _but need to have the correct shape_: wide and short. Also, the plots are ugly. Especially if you look on a Mac. So, from scratch, please. Again, this could be as simple as:
```R
plot.inzts <- function(...) {
  ## ...
  ## code doing fancy things
  ## ...

  if (multiple.series) 
    iNZightPlot(times, values, colby = groups, lines = TRUE, lines.by = TRUE, ...)
  else 
    iNZightPlot(time, value, lines = TRUE, ...)
}
```
where `...` is all the other items (like labels, colours, etc.).

The animation sucks. For the basic animate plot, _it just needs to add segments one line at a time_!! For the more complicated plots, there might not be much that can be done to make this work nicely (the problem is on Linux and Macs that use devices which don't support fast double buffering).

More options? Like, forecasting algorithms, etc.