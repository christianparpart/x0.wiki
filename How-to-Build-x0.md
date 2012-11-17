Description here

### Install git and clone repository
    apt-get install git && git clone git://github.com/trapni/x0.git

### Installs required dependencies
    sudo apt-get install make cmake gcc g++ libcppunit-dev libgnutls28-dev libgcrypt11-dev \
    libmysqlclient-dev libev-dev zlib1g-dev libbz2-dev llvm-3.0-dev pkg-config \
    libpcre3-dev libfcgi-dev libev-dev librrd-dev

### For Ubuntu 12.04 LTS, patch CMakeLists.txt
    sed -i -e 's/\(LLVM_SUPPORTED_VERSION \)"3.1"/\1"3.0"/' CMakeLists.txt

### Now run cmake to bootstrap build (Ubuntu 12.04 LTS)
    cmake -DCMAKE_BUILD_TYPE=debug -DCMAKE_INSTALL_PREFIX=/opt/x0 -DLLVM_CONFIG_EXECUTABLE=/usr/bin/llvm-config-3.0

### Now run cmake to bootstrap build (others)
    cmake -DCMAKE_BUILD_TYPE=debug -DCMAKE_INSTALL_PREFIX=/opt/x0 -DLLVM_CONFIG_EXECUTABLE=/usr/bin/llvm-config-3.1

### Ensure installation target prefix
    sudo mkdir /opt/x0 && sudo chown ${USER} /opt/x0

### Now compiling should just work
    make && sudo make install