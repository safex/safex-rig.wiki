## Ubuntu 16.04+
**Recent version of this page https://xmrig.com/docs/miner/ubuntu-build.**

```bash
sudo apt-get install git build-essential cmake libuv1-dev libssl-dev libhwloc-dev
git clone https://github.com/safex/safex-rig.git
cd safex-rig && mkdir build && cd build
cmake ..
make
```

## Additional CMake options

* `-DUV_LIBRARY=/usr/lib/x86_64-linux-gnu/libuv.a` Use static libuv version.
* https://github.com/safex/safex-rig/wiki/Windows-Build#additional-cmake-options