## Fedora 25 or 26
```bash
sudo dnf install -y git cmake gcc gcc-c++ libuv-static libstdc++-static libmicrohttpd-devel
git clone https://github.com/safex/safex-rig.git
cd safex-rig
mkdir build
cd build
cmake .. -DCMAKE_BUILD_TYPE=Release -DUV_LIBRARY=/usr/lib64/libuv.a
make
```

## Additional CMake options

* https://github.com/safex/safex-rig/wiki/Windows-Build#additional-cmake-options