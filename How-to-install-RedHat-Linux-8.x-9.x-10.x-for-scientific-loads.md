
Steps to Download RedHat Enterprise Linux 10

1. Create a Red Hat Account: If you don't have one, visit the Red Hat website and sign up for a free personal account.

2. Log in to the Red Hat Portal: Access the Red Hat Customer Portal or the [Red Hat Developer Portal](https://developers.redhat.com/).

3. Navigate to Downloads: Find the download section for RHEL 10.

4. Select the ISO: Choose the correct ISO image for your system's architecture (e.g., x86-64).

5. Download: Initiate the download process.

Steps to install RedHat Enterprise Linux 10 on Hyper-V System (Microsoft Virtualization Server)

1. Open Hyper-V Manager
2. Select New on action parto of the window
3. Virtual Machine

<img width="900" height="416" alt="image" src="https://github.com/user-attachments/assets/66e76221-70b8-475e-b5f2-bb0bbb32dbd8" />

4. New Virtual Machine Wizard

<img width="520" height="360" alt="image" src="https://github.com/user-attachments/assets/b819691f-059e-4ce7-a5d4-784883488db9" />

* Specify Virtual Machine Name 
* Specify Generation (prefer Generation 2)
* Assign Startup Memory (if your host system has enough memory, assign 8192MB, otherwise 4096MB)
* Configure Networking (Select a virtual switch with internet connectivity) 
* Create a new virtual disk: Choose a name for the virtual disk name and the size. 200GB for Linux is enough.
* Select the Installation Option to install the OS now from the appropriate image
* Review your selections and click finish

5. Before boot the new virtual machine, check the setting to uncheck "Enable Secure Boot" in Security Section and click ok

<img width="500" height="156" alt="image" src="https://github.com/user-attachments/assets/f3d9bb7f-22b1-49ee-b99b-fe132b19475e" />

6. Start the Virtual Machine and connect to virtual Console

7. On boot screen of Linux image select "Install RedHat Enterprise Linux 10.0"
<img width="500" height="165" alt="image" src="https://github.com/user-attachments/assets/9977ce25-d78a-4629-8c74-281701540c7c" />

8. In installation process select English (United States)

9. In installation summary, you have to configure:
* Installation Destination, otherwise automatic partitioning is selected.
* Configure root account password
* Create a new user as the default user
* In Software Selection, select the Server with GUI and add some additional software for selected environment (File and Storage Server, Windows File Server, Legacy Unix Compatibility, Develpment Tools, Graphical Administration Tools, Scientific Support, System Tools)
* Click Begin Installation.

After the installation is finished and the system reboot, you can continue to configure the system by using ssh client to connect remotely using a lighter environment than the GUI. Otherwise, you can use the GUI.
So, you can use [Putty](https://www.chiark.greenend.org.uk/~sgtatham/putty/latest.html) to connect to the vm using the IP of the guest system.

1) register the system with your RedHat Developer Subscription, as root user or using sudo type: 

`sudo subscription-manager register --username <username> --password <password> `

2) update the system 

`sudo yum update -y`

3) enable codeready repo for extra scientific libs
```
sudo subscription-manager repos --enable codeready-builder-for-rhel-10-$(arch)-rpms

sudo yum update -y

```

4) install extra repo from fedora project EPEL RELEASE Repo
```
sudo yum install https://dl.fedoraproject.org/pub/epel/epel-release-latest-10.noarch.rpm

sudo yum update -y
```
5) install extra libs for scientific requirements

```
sudo yum install realmd oddjob-mkhomedir oddjob samba-winbind-clients samba-winbind samba-common-tools samba-winbind-krb5-locator samba firewall-config gnome-tweak-tool cifs-utils \
autofs antlr-tool libdap libdap-devel bison flex gsl gsl-devel blosc blosc-devel gcc-c++ cmake sqlite sqlite-devel libtiff libtiff-devel curl curl-devel fftw fftw-devel libuuid-devel \
libuuid libxml2 libxml2-devel jasper expat expat-devel libpng libpng-devel pango pango-devel flex-devel libfabric numpy libfl-static openmpi openmpi-devel
```
add this lines in your account ` .bash_profile `  file or in ` /etc/profile` for the system

```
export LD_LIBRARY_PATH=/usr/local/lib:/usr/local/lib64/:/usr/lib64/:/usr/lib/:/usr/lib64/openmpi/lib/
export PATH=$PATH:/usr/lib64/openmpi/bin:/usr/bin/:/etc/fcm/bin:/usr/local/bin:/etc/rose/bin
export CC=mpicc
export CXX=mpicxx
export FC=mpif90
export F77=mpif77
export CFLAGS='-O2 -fPIC'
export LDFLAGS='-L/usr/lib64/openmpi/lib -L/usr/local/lib -L/usr/lib64 -L/usr/lib'
export CPPFLAGS='-I/usr/include -I/usr/local/include -I/usr/include/openmpi-x86_64'
export HDF5_PLUGIN_PATH=/usr/local
export FFLAGS="-w -fallow-argument-mismatch"
export DIR_DCW=/etc/dcw-gmt
export PSM3_HAL=loopback
export PSM3_DEVICES='self,shm'
source /usr/local/cdoCompletion.bash
```


6) Install the scientific Libraries that you need:

* [szip](https://docs.hdfgroup.org/archive/support/doc_resource/SZIP/index.html)
```
./configure --prefix=/usr/local

make

sudo make install
```

* [zlib](https://zlib.net/)

```
./configure --prefix=/usr/local

make

sudo make install
```

* [HDF5 Group](https://www.hdfgroup.org/download-hdf5/source-code/)
```
./configure --prefix=/usr/local --enable-parallel --enable-hl --enable-fortran --with-zlib=/usr/local --with-szlib=/usr/local

make

sudo make install
```

* [pnetcdf](https://parallel-netcdf.github.io/)
```
./configure --prefix=/usr/local

make

sudo make install
```


* [NetCDF-C](https://github.com/Unidata/netcdf-c/releases/tag/v4.9.3)

```
./configure --prefix=/usr/local/ --enable-hdf5 --enable-pnetcdf --enable-curl

make

sudo make install
```

* [NetCDF-Fortran](https://github.com/Unidata/netcdf-fortran/releases)
```
./configure --prefix=/usr/local

make

sudo make install
```

* [NetCDF-CXX](https://github.com/Unidata/netcdf-cxx4/releases/)
```
./configure --prefix=/usr/local

make

sudo make install
```

* [jasper](https://github.com/jasper-software/jasper/releases)

```
mkdir build1

cd build1

cmake -H="path_to_source" -B="path_to_build" -DALLOW_IN_SOURCE_BUILD=TRUE -DCMAKE_INSTALL_PREFIX="path_to_install"

cmake -H="../" -B="./" -DALLOW_IN_SOURCE_BUILD=TRUE -DCMAKE_INSTALL_PREFIX="/usr/local"

make

sudo make install
```


* [libaec](https://github.com/MathisRosenhauer/libaec/releases)
```
mkdir build

cd build

cmake ../ -DCMAKE_INSTALL_PREFIX=/usr/local

make

sudo make install
```

* [libpng](https://sourceforge.net/projects/libpng/files/)
```
./configure --prefix=/usr/local 

make
make install
```


* [PROJ9](https://proj.org/en/stable/download.html)
```
mkdir build

cd build

cmake ../ -DCMAKE_INSTALL_PREFIX=/usr/local

make
sudo make install
```

* [udunits](https://downloads.unidata.ucar.edu/udunits/)
```
./configure --prefix=/usr/local
make
sudo make install

* [eccodes](https://confluence.ecmwf.int/display/ECC/ecCodes+installation)
```
mkdir build

cd build

cmake ../ -DCMAKE_INSTALL_PREFIX=/usr/local

make
sudo make install
```

* [Magics](https://confluence.ecmwf.int/display/MAGP)
```
mkdir build

cd build

cmake ../ -DCMAKE_INSTALL_PREFIX=/usr/local

make

make install
```


* [fcm](https://metomi.github.io/fcm/doc/installation/)

untar gz file and the just copy the content of the untar folder to the path you like (in my case in /et/fcm)
beware to copy just the file in the untar folder (just the contents from `./fcm2013.xx.xx/*`, not the untared folder `./fcm2013.xx.xx`

* [cdo](https://code.mpimet.mpg.de/projects/cdo/files)
```
./configure --prefix=/usr/local --with-szlib=/usr/local --with-hdf5=/usr/local --with-netcdf=/usr/local --with-udunits2=/usr/local  --with-eccodes=/usr/local --with-proj=/usr/local --with-curl=/usr  --with-magics=/usr/local --with-libxml2=/usr --with-fftw3 --with-util-linux-uuid

make

sudo make install
```

* [nco](https://nco.sourceforge.net/#Source)
```
./configure --prefix=/usr/local

make

sudo make install
```


