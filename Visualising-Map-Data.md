The Maps module is already fairly well developed and contained in the [`iNZightMaps`](https://github.com/iNZightVIT/iNZightMaps) package. However, it doesn't quite fit the "theme" of iNZight and is written using `ggplot2`, and so pulls in a lot of new packages, one of which requires R > 3.1 to run, which is why the module isn't in the currently released version of iNZight.


### Investigate simpler, faster alternatives

__Are there any better packages for plotting data onto maps? Are there any faster ways of downloading maps?__

An ideal situation would be:
```R
plot.inzmap <- function(...) {
  ## ...
  ## code code code code code
  ## ...

  iNZightPlot(lon, lat, data = mapdata, background = MAP_IMAGE)
}
```

If this was to happen, `MAP_IMAGE` could be saved for a range of (lat,lon) values and therefore only need downloading _once_, which would make it far more responsive. Everything else would just *work*---adding colour, changing labels, sizing by, colouring by, grouping by ... 

This might just be a wrapper within `iNZightMaps`, or it might need to define some new methods (building off `iNZightPlots`).


### Sort out the GUI

This is pretty much _done_, but will need to represent any changes made above.

We also need a way of "modularising" it, so that it can be download __as an addon__, rather than coming with the main iNZight bundle. Further, this process would be continued on for other modules (potentially all of them) so users only download what they absolutely need, and nothing else. Maps will inevitably require a lot of packages, some being quite large, so only requiring them if a user wants that package would be great. [[More on this here|Modules]].


### Other ideas

- more than just "coordinates": country, region, city etc
- factor data on maps: "bar chart" at each country/city etc
- numerical data (one obs per area): sized dots, shaded region, etc
- how would you present multiple numerical observations at each country/region/city/point?