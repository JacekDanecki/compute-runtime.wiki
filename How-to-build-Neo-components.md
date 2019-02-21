## Create docker container
```
docker run -it --device /dev/dri:/dev/dri docker.io/ubuntu:16.04
```

## Update system and install dependencies in docker container
```
apt-get update -y
apt-get install -y cmake g++ git pkg-config flex bison libz-dev python
```

## Build and install gmmlib
```
cd /root
git clone https://github.com/intel/gmmlib.git
cd gmmlib
mkdir build
cd build
cmake -DCMAKE_BUILD_TYPE=Release ..
make -j `nproc` package
dpkg -i intel-gmmlib_7.0.0_amd64-gmmlib.deb intel-gmmlib_7.0.0_amd64-gmmlib-devel.deb
```

## Build and install IGC
```
cd /root
git clone -b release_70 https://github.com/llvm-mirror/llvm llvm_source
git clone -b release_70 https://github.com/llvm-mirror/clang llvm_source/tools/clang
git clone -b ocl-open-70 https://github.com/intel/opencl-clang llvm_source/projects/opencl-clang
git clone -b llvm_release_70 https://github.com/KhronosGroup/SPIRV-LLVM-Translator llvm_source/projects/llvm-spirv
git clone https://github.com/intel/llvm-patches llvm_patches
git clone https://github.com/intel/intel-graphics-compiler igc
cd igc
git checkout b0409b893508e55d9548a1d6658788e7cd9963bd
cd ..
git clone https://github.com/KhronosGroup/OpenCL-Headers opencl_headers
cd opencl_headers
git checkout f039db6
ln -s ./opencl22/CL ./opencl_headers
cd ..
mkdir build
cd build

git config --global user.email "you@example.com"
git config --global user.name "Your Name"

cmake ../igc/IGC
make -j `nproc` package

dpkg -i intel-0.1.0-Linux-igc-core.deb intel-0.1.0-Linux-igc-opencl-devel.deb intel-0.1.0-Linux-igc-opencl.deb
ldconfig

```

## Build and install Neo

```
cd /root
git clone https://github.com/intel/compute-runtime neo
mkdir build-neo
cd build-neo
cmake -DCMAKE_BUILD_TYPE=Release ../neo
make -j`nproc` package

dpkg -i  intel-opencl_19.08.0_amd64-opencl.deb
```

## Check all packages are installed correctly

```
dpkg -l intel*
Desired=Unknown/Install/Remove/Purge/Hold
| Status=Not/Inst/Conf-files/Unpacked/halF-conf/Half-inst/trig-aWait/Trig-pend
|/ Err?=(none)/Reinst-required (Status,Err: uppercase=bad)
||/ Name                                      Version                   Architecture              Description
+++-=========================================-=========================-=========================-=======================================================================================
ii  intel-gmmlib                              7.0.0                     amd64                     Intel(R) Graphics Memory Management Library Package
ii  intel-gmmlib-devel                        7.0.0                     amd64                     Intel(R) Graphics Memory Management Library Package
ii  intel-igc-core                            0.1.0                     amd64                     Intel(R) Graphics Compiler for OpenCL(TM)
ii  intel-igc-opencl                          0.1.0                     amd64                     Intel(R) Graphics Compiler for OpenCL(TM)
ii  intel-igc-opencl-devel                    0.1.0                     amd64                     Intel(R) Graphics Compiler for OpenCL(TM)
ii  intel-opencl                              19.08.0                   amd64                     Intel OpenCL GPU driver
```
## Install clinfo to check Neo is installed correctly

```
apt-get install clinfo
clinfo
```
