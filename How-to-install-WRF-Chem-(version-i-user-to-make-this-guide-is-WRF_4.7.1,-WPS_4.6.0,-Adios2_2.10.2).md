pre-requirement for WRF installation
yum install libfabric

/etc/profile

export NETCDF=/usr/local
export JASPERLIB=/usr/local/lib
export JASPERINC=/usr/local/include
export HDF5=/usr/local
export PHDF5=/usr/local
export SZ_LIBRARY=/usr/local/lib
export SZ_INCLUDE_DIR=/usr/local/include
export Python_INCLUDE_DIRS=/usr/include/python3.12
export Python_LIBRARIES=/usr/lib64/python3.12


cd adios2
mkdir build
cd build

for WRF CHEM Only
export EM_CORE=1
export NMM_CORE=0
export WRF_CHEM=1
export WRF_KPP=1
export YACC='/usr/bin/yacc -d'
export FLEX_LIB_DIR=/usr/local/lib

untar the wrf_v4.7.1.tar.gz
./configure 
use option 34 & 1
./compile em_real -j 4 >& log.compile




