## CentOS 7

Thanks [Maxim-Mazurok](https://github.com/xmrig/xmrig/issues/326) for these instructions

```bash
sudo yum install -y epel-release
sudo yum install -y git make cmake gcc gcc-c++ libstdc++-static libuv-static hwloc-devel openssl-devel
git clone https://github.com/xmrig/xmrig.git
cd xmrig && mkdir build && cd build
cmake .. -DCMAKE_BUILD_TYPE=Release -DUV_LIBRARY=/usr/lib64/libuv.a
make
```

## Additional CMake options

* https://github.com/xmrig/xmrig/wiki/Windows-Build#additional-cmake-options