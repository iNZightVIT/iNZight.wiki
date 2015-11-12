Loading data into iNZight is currently a bit of a "hit and miss" game. We need to change that.

### iNZight Data Packages

Currently, we have no way of updating the data set. Users either have to
1. download the latest `data.zip` folder from the website, unzip it and move it somewhere they can find, or
2. download iNZightVIT again from the website.

However, R packages allow you to include data. So, instead of having a "data" folder, we could just include the main data sets in the main `iNZight` package, accessible via `data()`. This would then be updated with the program itself simply by running the update script. Additionally, it would make the data packages available to users who have installed iNZight via R manually.

Additional data sets, such as for time series, survey, and FutureLearn, could simply have their own packages: `iNZightData-TS`, `iNZightData-Survey`, and `iNZightData-FutureLearn`. That way, we can simply list the available data packages in a GUI:
```{r}
pkgs <- row.names(installed.packages())
pkgs[grep("iNZightData-", pkgs)]
```
(I haven't tested that code, so expect it not to work).

Ideally, the `installed.packages` command would be replaces by `available.packages`, and point at the [repository](http://docker.stat.auckland.ac.nz/R)---but you'll need to figure out the arguments for it.

### Data Load/Save .rda

As far as I am aware, iNZight doesn't let you load `.rda` files. But this would be the most efficient method, and would overcome issues like factor reordering. This would ideally fit under "Load" and "Save" (as opposed to "Import" and "Export").

- File
  - Load Data:
    - Browse (for `.rda`)
    - Select Folder (Default, Time Series, Survey, Future Learn), ...
  - Save Data
    - as `.rda`

  - Import Data:
    - Other file types (csv, tab, xls, ..., see below)
  - Export Data:
     - User specified (csv, ...)


### Import Data Module

This needs rewriting to make it smarter and more flexible.

__Smarter__: when user selects a file, check the extension, and display the guess (i.e., the file `cas.csv` will be read as a CSV file). Maybe even attempt to read the first few lines and display them in a `gtable`.

__Flexible__: provide controls for stuff like delimiter (`,`, `;`, `.`, ...), encoding, localisation, data types(??). These could again be applied to the first few lines of the file and displayed (like Excel, I think).

### More Formats

Importing from as many formats as possible: Excel (on mac, linux, ...), SPSS, SAS, ...