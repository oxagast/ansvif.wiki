# Note
## If you don't want to compile:
Just download a .deb or .rpm from the release stages and install.
```
dpkg -i ./ansvif_version.deb
```
or:
```
dnf install ./ansvif_version.rpm
```

# Compiling ansvif
___
## To compile ansvif you will need:  
automake autoconf-archive zlib1g-dev libcrypto++ g++ gcc  
  
### From here we can do:  
  
For Linux:  
`$ autoreconf -fmi`  
Now run:  
`$ make check`  
  
OpenBSD:  
This should work on most systems, if it doesn't, it is likely because it can't find the correct g++ version from ports.  _You need the version of g++ from ports to support C++11_.  If it can't automatically find it with the code below, find the version from ports you would like to compile with and change the CXX=yaddayadda to that.  
`$ CXX=$(find / -name 'eg++' 2>/dev/null | grep ports | head -n 1) AUTOCONF_VERSION=2.69 AUTOMAKE_VERSION=1.15 autoreconf -fmi`
Then:  
`$ make check`

For Windows:  
(Go to where you installed MinGW-W64 and _click mingw-64.bat_)  
`g++.exe src/common.cpp src/win/bin2hex.cpp src/win/bin2hex_pc.cpp src/win/popen2.cpp src/win/main.cpp src/win/help.cpp src/match_seg.cpp src/win/sys_string.cpp src/win/sys_string_pc.cpp src/win/man_read.cpp src/randomizer.cpp src/trash.cpp -I./ -I./include -std=c++11 -lstdc++ -lpthread -O2 -o ansvif.exe -static -static-libgcc -static-libstdc++`  
`gcc src/win/printf.c -o printf.exe`  
  
If all goes smoothly, it should compile and you should be good to go.