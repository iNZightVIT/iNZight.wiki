There are two groups of dependencies you need: __system__ and __R package__ dependencies.


## System

You need these dependencies (at least). The libraries required will depend on the version of Ubuntu you are running.

- GTK+ 2.0
- XOrg Windowing System

It's very scare down here, so if you can [send us details about what you needed](mailto:inzight_support@stat.auckland.ac.nz) that would be great!

__Ubuntu 14.04__, __15.04__, __15.10__
```bash
sudo apt-get install xorg-dev libgtk2.0-dev
```


## R Package Libraries

There are a bunch of these that are necessary, some of which can/must be downloaded from the CRAN repository via `apt-get`. If you didn't install R via `apt-get`, you'll have to install them from source.

- `RGtk2`, `RODBC`, `rgl`, `car`, `plyr`, `reshape2`

Those above are available from the CRAN apt repository, but this will depend on your version of R, version of Ubuntu, etc.


__Ubuntu 15.10__
```bash
sudo apt-get install r-cran-rgtk2 r-cran-rodbc r-cran-rgl r-cran-car r-cran-plyr r-cran-reshape2
```
