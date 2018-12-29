### Dependencies needed:

dotnet core sdk 2.1 or 2.1

libgbm-dev 

libglfw3-dev 

libgles2-mesa-dev 

libsdl2-dev


### Bass Lib:

The build process produces libbass.so and libbass_fx.so

Those need to be copied to /usr/lib


### Libgbm Symlink:

`ln -s /usr/lib/libgbm.so.1 /usr/lib/libgbm.so`