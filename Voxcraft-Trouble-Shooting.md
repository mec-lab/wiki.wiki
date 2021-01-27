1. If you are facing errors like this during cmake:
```
CMake Error at 3rdparty/thrust/thrust/cmake/thrust-config.cmake:492 (find_package):
  Could not find a package configuration file provided by "CUB" with any of
  the following names:
    CUBConfig.cmake
    cub-config.cmake
```
you probably need to run this command again, with `--recursive`:
```
git submodule update --init --recursive
```