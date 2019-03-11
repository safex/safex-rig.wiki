There two options **Microsoft Visual Studio 2015/2017** or [MSYS2](http://www.msys2.org/) both required [libuv](https://github.com/libuv/libuv) build and cmake.

* You can use prebuilt dependencies for your builds https://github.com/xmrig/xmrig-deps/releases.
* If you just want change file icon or description don't need to compile, you can use tools like [Resource Hacker](http://www.angusj.com/resourcehacker/).
* For 32 bit better choice use MSYS2 significantly better performance, anyway 64 bit builds always faster.

### MSYS2 64 bit
Use **mingw64.exe** shell.
Necessary MSYS2 packages:
```
pacman -Sy
pacman -S mingw-w64-x86_64-gcc
pacman -S make
pacman -S mingw-w64-x86_64-cmake
pacman -S mingw-w64-x86_64-pkg-config
```
CMake build:
```
mkdir build
cd build
cmake .. -G "Unix Makefiles" -DXMRIG_DEPS=c:/xmrig-deps/gcc/x64
make
```

### MSYS2 32 bit
Use **mingw32.exe** shell.
Necessary MSYS2 packages:
```
pacman -Sy
pacman -S mingw-w64-i686-gcc
pacman -S make
pacman -S mingw-w64-i686-cmake
pacman -S mingw-w64-i686-pkg-config
```
CMake build:
```
mkdir build
cd build
cmake .. -G "Unix Makefiles" -DXMRIG_DEPS=c:/xmrig-deps/gcc/x86
make
```

### Microsoft Visual Studio 2017
Go to directory with source, then:
```
mkdir build
cd build
cmake .. -G "Visual Studio 15 2017 Win64" -DXMRIG_DEPS=c:\xmrig-deps\msvc2017\x64
```
It will create Visual Studio Solution file **xmrig.sln**. Don't forget change Debug to Release build.

## Additional CMake options

* `-DWITH_LIBCPUID=OFF` Disable libcpuid. Auto configuration of CPU after this will be very limited.
* `-DWITH_AEON=OFF` Disable CryptoNight-Lite algorithm and all derived variants.
* `-DWITH_SUMO=OFF` Disable CryptoNight-Heavy algorithm and all derived variants.
* `-DWITH_CN_PICO=OFF` Disable CryptoNight-Pico algorithm.
* `-DWITH_CN_GPU=OFF` Disable CryptoNight-GPU algorithm.
* `-DWITH_HTTPD=OFF` Disable built in http server and API.
* `-DWITH_DEBUG_LOG=OFF` Disable debug log output.
* `-DWITH_TLS=OFF` Disable SSL/TLS support.
* `-DWITH_ASM=OFF` Disable assembly language support. It will dramatically slowdown `cn/2` based algorithms including `cn/r`.
* `-DWITH_EMBEDDED_CONFIG=ON` Enable internal embedded JSON config [#957](https://github.com/xmrig/xmrig/issues/957#issuecomment-468890667).
* `-DBUILD_STATIC=ON` Add linker flag `-static`.