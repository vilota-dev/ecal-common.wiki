# Install CapnProto

***

### for cpp

    curl -O https://capnproto.org/capnproto-c++-0.10.3.tar.gz
    tar zxf capnproto-c++-0.10.3.tar.gz
    cd capnproto-c++-0.10.3
    ./configure
    make -j6 check
    sudo make install

    or

    git clone https://github.com/capnproto/capnproto.git capnproto
    cd capnproto/c++
    git checkout ${CAPNPROTO_COMMIT}
    git submodule update --init --recursive
    autoreconf -i
    ./configure
    make -j4 # check # skip check for now
    sudo make install


for python
    pip3 install pycapnp