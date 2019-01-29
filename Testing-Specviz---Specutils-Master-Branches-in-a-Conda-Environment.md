In order to setup a conda environment that will have specviz running based on master two steps will be needed. This will be useful to test PR's merged the same day (don't need to wait for an overnight build).

## One Time Setup

Run the following commands the first time in order to setup the conda environment and to do the initial install of specviz and specutils from their master branches.

```
$ conda create -n specviz-master python=3.6 pyqt 
$ source activate specviz-master
$ pip install --upgrade git+https://github.com/spacetelescope/specviz 
$ pip install --upgrade git+https://github.com/astropy/specutils 
```

## Upgrade To Master

To upgrade your conda environment to the current master the following can be run:

```
$ source activate specviz-master
$ pip install --upgrade git+https://github.com/spacetelescope/specviz 
$ pip install --upgrade git+https://github.com/astropy/specutils 
```

Now you can run `specviz` and it will be based on GitHub master from specviz and specutils.
