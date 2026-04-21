# 🌪️ How to Install WRF-Chem

> **Versions used in this guide:** WRF `4.7.1` · WPS `4.6.0` · ADIOS2 `2.10.2`

---

## 📦 Step 1 — Pre-requirements

Install the required system library:

```bash
yum install libfabric
```

Edit `/etc/profile` or `~/.bash_profile` and add the following environment variables:

```bash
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

---

## ⚙️ Step 2 — Install ADIOS2 (if necessary)

```bash
cd adios2
mkdir build
cd build
cmake ../ -DADIOS2_BUILD_EXAMPLES=ON -DCMAKE_PREFIX_PATH=/usr/local
```

---

## 🧪 Step 3 — WRF-Chem environment variables

If you plan to install **WRF-Chem**, add these additional lines to `/etc/profile` or `~/.bash_profile`:

```bash
export ADIOS2=/usr/local
export EM_CORE=1
export NMM_CORE=0
export WRF_CHEM=1
export WRF_KPP=1
export YACC='/usr/bin/yacc -d'
export FLEX_LIB_DIR=/usr/lib64
```

---

## 🔨 Step 4 — Compile WRF

Download **WRF** and untar the archive:

```bash
tar -xzf wrf_v4.7.1.tar.gz
```

> ⚠️ **Bug fix for version 4.7.1 only**
>
> There is a source code bug that must be fixed before compilation. Edit the file:
>
> ```bash
> vi /path/to/WRF/folder/chem/KPP/compile_wkc
> ```
>
> On **line 121**, change:
>
> ```
> $WKC_HOME/util/wkc/tuv_kpp FIRST ../../inc/
> ```
>
> to:
>
> ```
> $WKC_HOME/util/wkc/tuv_kpp FIRST ../../../../inc/
> ```

Configure and compile:

```bash
./configure        # choose option 34, then 1
./compile em_real -j 4 >& log.compile
```

Check `log.compile` for any errors. If the build completed successfully, proceed to install WPS.

---

## 🗺️ Step 5 — Compile WPS

Download **WPS**. Before compiling, edit `/etc/profile` or `~/.bash_profile` and add:

```bash
export FLEX_LIB_DIR=/usr/lib64
export WRF_DIR=/path/to/wrf/code/WRFV4.7.1
```

Then configure and compile:

```bash
./configure --build-grib2-libs
./compile >& log.compile
```

---

✅ **Happy WRF simulations!** 🎉