## Compiling guide

### Linux
>**Requirements: gcc, cmake, SDL2**

`cd leansand/build` and run `cmake ..`. This will generate the necessary Makefile(s).

After the Makefile is generated, you can compile the source by executing `make` in the `build` directory.


####Distribution specific dependency installation:

+ **Archlinux**: `sudo pacman -S base-devel cmake sdl2 sdl2_image sdl2_ttf`
+ **Debian based distributions**: `sudo apt-get install build-essential libsdl2-dev libsdl2-image libsdl2-ttf`


### Windows

##### MinGW
>**Requirements**: [SDL2 for MinGW](https://libsdl.org/download-2.0.php) (Extract into MinGW lib/ and include/ directories, and place SDL2.dll into your PATH )