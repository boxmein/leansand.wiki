
[Dropbox link to 353 KB .zip][link]

This archive contains Lua 5.3.0 built by the following MSVC compiler: Microsoft (R) C/C++ Optimizing Compiler Version 18.00.21005.1 for x86

[link]: https://dl.dropboxusercontent.com/u/22100200/bin/lua-5.3.0-msvc-build.zip

What to do
----------

1. Put everything named ".lib" into your Visual Studio VC/lib directory. Mine was
   `C:\Program Files (x86)\Microsoft Visual Studio 12.0\VC\lib` (and maybe the `x86`
   subdirectory just in case).

2. Make a copy of the `lua5.3.0.dll` into the `VC/bin` directory. Mine is 
   `C:\Program Files (x86)\Microsoft Visual Studio 12.0\VC\bin` . This is for future
   use - maybe you'll lose the DLL sometime in the future... 

3. Move the `lua5.3.0.dll` next to the `leansand` executable. 

Build it yourself
-----------------

The following guide was used: 
http://blog.spreendigital.de/2015/01/16/how-to-compile-lua-5-3-0-for-windows/

If it doesn't exist anymore, this is what to run: 
( the > character demonstrates a command prompt, do not type it)

```bash
> cd C:\lua-5.3.0
> vcvars32
> cl /MD /O2 /c /DLUA_BUILD_AS_DLL *.c
> ren lua.obj lua.o
> ren luac.obj luac.o
> link /DLL /IMPLIB:lua5.3.0.lib /OUT:lua5.3.0.dll *.obj
> link /OUT:lua.exe lua.o lua5.3.0.lib
> lib /OUT:lua5.3.0-static.lib *.obj
> link /OUT:luac.exe luac.o lua5.3.0-static.lib
```
