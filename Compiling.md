## Compiling guide

We generate our build files here with [CMake][cmake], which means we should be able to compile it for pretty much any OS supported by SDL 2. Let us know when you have a Mac, so we can try to get your source to build too.

### Linux
>**Requirements: gcc, cmake, SDL 2.0.3, Lua 5.3**

`cd leansand/build` and run `cmake ..`. This will generate the necessary Makefile(s).

After the Makefile is generated, you can compile the source by executing `make` in the `build` directory.


####Distribution specific dependency installation:

+ **Archlinux**: `sudo pacman -S base-devel cmake sdl2 sdl2_image sdl2_ttf`
+ **Debian based distributions**: `sudo apt-get install build-essential libsdl2-dev libsdl2-image libsdl2-ttf`


### Windows

##### MinGW
>**Requirements**: [SDL 2.0.3 for MinGW][dl_sdl], [Lua 5.3 compiled for MinGW][dl_lua]. The other packages should already be installed.

1. Generate the Makefile

```bash
cd build
cmake -G "MinGW Makefiles" ..
```

...Let us know when you get CMake's generated files to build. All of us Windows folk are getting errors using MinGW.

##### Visual Studio

>**Requirements**: [SDL 2.0.3 for Visual Studio][dl_sdl], [[Lua 5.3 for Visual Studio|Lua 5.3.0 libraries for Visual Studio]]. 

1. Generate the project files (Either for NMake or MSBuild)

**NMake:**

```bash
cd build
cmake -G "NMake Makefiles" ..
```

**MSBuild:**

```bash
cd build
cmake ..
```

2. Run the build command for whichever one you generated project files for.

**NMake:** `nmake`  
**MSBuild:** `msbuild leansand.sln`

3. Make sure that SDL2.dll ends up in your PATH or next to leansand.exe .
4. Bask in glory as the code compiles perfectly

[cmake]: http://cmake.org/
[dl_sdl]: https://libsdl.org/download-2.0.php
[dl_lua]: http://www.lua.org/download.html
