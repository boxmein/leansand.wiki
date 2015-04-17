This project should be:

## Well-documented

The wiki should include descriptions to any new features or elements, as well as guides to using the APIs or navigating code. The code should have Doxygen comments which describe API behaviour clearly, as well as any gotchas.

## Core / Scripts

The project should split in two main components: a small yet solid core in C which defines some base APIs, and a Lua backend that implements elements, HTTP APIs and save formats. The core should load all Lua scripts marked in some way (eg in a scripts folder) and behave accordingly.

## Extensible

This project should use the core/script split to be as extensible and configurable as possible. Possible future features could include the ability to support [Powder Toy](http://powdertoy.co.uk) saves, online / social features, logins, saving, and so on.

[ TODO ]