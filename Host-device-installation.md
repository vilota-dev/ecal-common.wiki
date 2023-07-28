# Install Curl
```
sudo apt install curl
```    
# Install g++ and cmake
```
sudo apt install build-essential
sudo apt install cmake
```
# Install CapnProto

### for cpp
```
curl -O https://capnproto.org/capnproto-c++-0.10.3.tar.gz
tar zxf capnproto-c++-0.10.3.tar.gz
cd capnproto-c++-0.10.3
./configure
make -j6 #check
sudo make install
```
### for python
```    
pip3 install pycapnp
```
# Install eCAL

### alternatively can download the deb directly from PPA on https://launchpad.net/~ecal/+archive/ubuntu/ecal-5.11/+packages

### for cpp
```
sudo add-apt-repository ppa:ecal/ecal-5.11
sudo apt-get update
sudo apt-get install ecal

sudo apt install libprotobuf-dev libprotoc-dev protobuf-compiler
```
### for python
```
sudo apt install python3 python3-pip
sudo apt install python3-ecal5
```
# Install OpenCV
```
sudo apt install libopencv-dev
sudo apt install libeigen3-dev
```
# Build ecal-common CPP API
```
git clone https://github.com/vilota-dev/ecal-common.git
git -C ecal-common submodule update --init --recursive
cd ecal-common/cpp
cmake -S. -Bbuild
cmake --build build -j4
```
# Install ecal-common python dependencies
Go to ecal-common/python
```
pip3 install -r requirements.txt
```
Go to ecal-common/open3d-script
```
pip3 install -r requirements.txt
```


