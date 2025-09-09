pre-requirement for WRF installation
```
yum install libfabric
```

Edit the `/etc/profile` or the `~/.bash_profile` and insert these lines:

```
export NETCDF=/usr/local
export JASPERLIB=/usr/local/lib
export JASPERINC=/usr/local/include
export HDF5=/usr/local
export PHDF5=/usr/local
export SZ_LIBRARY=/usr/local/lib
export SZ_INCLUDE_DIR=/usr/local/include
export Python_INCLUDE_DIRS=/usr/include/python3.12
export Python_LIBRARIES=/usr/lib64/python3.12
```

Install [ADIOS2](https://adios2.readthedocs.io/en/v2.10.2/tutorials/downloadAndBuild.html) (if necessery) 
```
cd adios2
mkdir build
cd build
cmake ../ -DADIOS2_BUILD_EXAMPLES=ON -DCMAKE_PREFIX_PATH=/usr/local
```

If you plan to install WRF CHEM you also need to add these lines in `/etc/profile` of the `~/.bash_profile` and insert these lines:
```
export ADIOS2=/usr/local
export EM_CORE=1
export NMM_CORE=0
export WRF_CHEM=1
export WRF_KPP=1
export YACC='/usr/bin/yacc -d'
export FLEX_LIB_DIR=/usr/lib64
```

Download [WRF](https://github.com/wrf-model/WRF/releases)
untar the wrf_v4.7.1.tar.gz
For 4.7.1 version only there is a source code bug that you need to fix, otherwise the compilation will not be completed.
Edit the file:

`vi /path/to/WRF/folder/chem/KPP/compile_wkc`

and modify line 121 from 

`      $WKC_HOME/util/wkc/tuv_kpp FIRST ../../inc/`

to

`      $WKC_HOME/util/wkc/tuv_kpp FIRST ../../../../inc/`

Then

`./configure `
use option 34 & 1 

`./compile em_real -j 4 >& log.compile`

Check in `log.compile` if there is any error. If build completed successfully, then proceed to install WPS

Download [WPS](https://github.com/wrf-model/WPS/releases)
compilation needs to use the path o WRF model
so edit `/etc/profile` or the `~/.bash_profile` and insert these lines:

```
export FLEX_LIB_DIR=/usr/lib64
export WRF_DIR=/path/to/wrf/code/WRFV4.7.1
```
`./configure --build-grib2-libs `

`./compile >& log.compile`

Happy wrf simulations!