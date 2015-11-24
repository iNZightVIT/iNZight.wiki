Currently, we have a package called `iNZightModules` which contains the code for the modules in the `Advanced` menu. However, it is a single package and pulls in everything.

We want to instead merge this with iNZight, so that instead all it does is:
- look for installed modules (will need a directory structure of some kind, maybe a `~/.inzight/` folder?),
- populate the menu with those that are installed,
- provide an "Add Module" interface that runs over to the repository and looks for any other modules,
```R
grep("iNZightModule-", available.packages())
```
- let users select new modules and download them.


### iNZightModule-X

For any one module, it'll need to consist of two or three packages (whether there's a better way, I don't know ...).

1. The R package that does all the heavy lifting (e.g., `iNZightMaps`). This __does not__ include any GUI stuff.
2. The GUI package (`iNZightModule-Maps`) that integrates itself with iNZight and provides the user interface between iNZight and the package. __NOTE__ this will probably be migrated to the `iNZightModules` package.
3. _Optional_: a data package, (`iNZightData-Maps`), that contains example data sets for the module. If there aren't many of them, they can probably just be included in the base package itself.


### Priority

This isn't a high priority feature, but would best be worked on in tandem with [[the maps module|Visualising Map Data]].