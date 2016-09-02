Installing iNZight on Mac is a little more complicated due to the dependencies necessary, and the interaction between OS X versions, dependencies versions, and R versions.

There are three main dependencies, which you need first.

1. [XQuartz](install-on-mac#xquartz)
2. [GTK2+](install-on-mac#gtk)
3. [R](install-on-mac#r)


## Install

Once you have these installed, you should be able to install the necessary R packages from R using:
```R
install.packages(c("iNZight", "iNZightPlots", "iNZightMR", "iNZightTS",
                   "iNZightModules", "iNZightTools", "iNZightRegression",
                   "vit"),
                repos = c("http://r.docker.stat.auckland.ac.nz/R",
                          "http://cran.stat.auckland.ac.nz"))  ## or your preferred CRAN mirror
```
If you do not want the VIT module, simply omit it from the function call.

## Running
Running iNZight is now a simple case of loading the library and calling the GUI:
```R
library(iNZight)
iNZight()

## or if you want to use VIT:
library(vit)
iNZightVIT()
```

### Update

To update iNZight, run
```R
update.packages(repos="http://r.docker.stat.auckland.ac.nz/R")
```


## Installing Dependencies

The dependencies are a bit tricky on some machines, especially older ones.



### XQuartz

If you have OS X 10.7 or later, you'll need to install XQuartz. Which version you grab will depend on your version of OS X, but you can [find a list of them all here](http://www.xquartz.org/releases/archive.html). It's probably easiest to grab the latest version released for your OS. 


### GTK

There are two versions of GTK available:

- [2.24.17](https://r.research.att.com/libs/GTK_2.24.17-X11.pkg) for OS X 10.7 or later;
- [2.18.5](https://r.research.att.com/libs/GTK_2.18.5-X11.pkg) for OS X 10.6.

__NOTE__: 2.18.5 only works with R version 2.15.3 or earlier. Last time I tried to install `R >3.0` on snow leopard, I was unable to get it to work with either GTK 2.18 or 2.24. But SL is getting pretty ancient now; your best bet is to [download iNZight](https://www.stat.auckland.ac.nz/~wild/iNZight/getinzight.php?os=Mac).


### R

I've been able to get iNZight running on the [latest version](https://www.r-project.org/) (3.2.2 at the time of writing) of R on OSX 10.11 (El Capitan). The biggest difficulty is getting the R package [`RGtk2`](https://cran.r-project.org/web/packages/RGtk2/index.html) working. Once you've managed that, and this works...
```R
library(RGtk2)
```
...you should be good to [install iNZight](install-on-mac#install).

If you don't have the latest version, you might need to mess around with different R versions. The version packages with the main program that we know everything works on is `R v3.0.2` ([available here](http://cran.stat.auckland.ac.nz/bin/macosx/old/)).