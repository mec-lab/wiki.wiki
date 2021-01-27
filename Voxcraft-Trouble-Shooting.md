# 1 
If you are facing errors like this during cmake:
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

# 2 
If you are on Deep Green and see a message when trying `spack load ...` such as 

```
==> Error: `spack module loads -m tcl` has moved. Use these commands instead:

	$ spack module tcl loads --input-only gcc@7.3.0
```

you might miss the command:

```
$ . $SPACK_ROOT/share/spack/setup-env.sh
```