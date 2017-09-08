* [Ubuntu](https://github.com/xmrig/xmrig/wiki/Ubuntu-Build)
* [Windows](https://github.com/xmrig/xmrig/wiki/Windows-Build)

## OS X
You need XCode and Homebrew installed.
```
brew install cmake libuv
git clone https://github.com/xmrig/xmrig.git
cd xmrig
mkdir build
cd build
cmake .. -DCMAKE_BUILD_TYPE=Release -DUV_LIBRARY=/usr/local/opt/libuv/lib/libuv.a
make
```

## Optional features

* `-DWITH_LIBCPUID=OFF` Disable libcpuid. Auto configuration of CPU after this will be very limited.
* `-DWITH_AEON=OFF` Disable CryptoNight-Lite support.