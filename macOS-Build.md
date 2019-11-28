## macOS
**Recent version of this page https://xmrig.com/docs/miner/macos-build.**

You need [Homebrew](https://brew.sh/) installed.
```
brew install cmake libuv libmicrohttpd openssl hwloc
git clone https://github.com/safex/safex-rig.git
cd safex-rig
mkdir build
cd build
cmake .. -DOPENSSL_ROOT_DIR=/usr/local/opt/openssl
make
```

## Additional CMake options

* `-DUV_LIBRARY=/usr/local/opt/libuv/lib/libuv.a` Use static libuv version.
* https://github.com/safex/safex-rig/blob/master/doc/build/CMAKE_OPTIONS.md