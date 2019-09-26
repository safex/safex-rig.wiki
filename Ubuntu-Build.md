## Ubuntu 16.04 Xenial Xerus
```bash
sudo apt-get install git build-essential cmake libuv1-dev libmicrohttpd-dev libssl-dev libhwloc-dev
git clone https://github.com/xmrig/xmrig.git
cd xmrig && mkdir build && cd build
cmake ..
make
```

## Additional CMake options

* `-DUV_LIBRARY=/usr/lib/x86_64-linux-gnu/libuv.a` Use static libuv version.
* https://github.com/xmrig/xmrig/wiki/Windows-Build#additional-cmake-options