## CentOS 7

Thanks [Maxim-Mazurok](https://github.com/safex/safex-rig/issues/326) for these instructions

```bash
sudo yum install -y epel-release
sudo yum install -y git make cmake gcc gcc-c++ libstdc++-static libuv-static hwloc-devel openssl-devel
git clone https://github.com/safex/safex-rig.git
cd safex-rig && mkdir build && cd build
cmake .. -DUV_LIBRARY=/usr/lib64/libuv.a
make
```

## Additional CMake options

* https://github.com/safex/safex-rig/wiki/Windows-Build#additional-cmake-options