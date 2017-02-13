# Compiling ansvif
___
## To compile ansvif you will need:  
automake autoconf-archive zlib1g-dev libcrypto++ g++ gcc  
  
### From here we can do:  
  
For Linux:  
`$ aclocal && autoconf && automake -a && ./configure && make`  
Now run:  
`make check`  
  
For Windows:  
(Go to where you installed MinGW-W64 and click mingw-64.bat)  
`g++.exe src/common.cpp src/win/bin2hex.cpp src/win/bin2hex_pc.cpp src/win/popen2.cpp src/win/main.cpp src/win/help.cpp src/match_seg.cpp src/win/sys_string.cpp src/win/sys_string_pc.cpp src/win/man_read.cpp src/randomizer.cpp src/trash.cpp -I./ -I./include -std=c++11 -lstdc++ -lpthread -O2 -o ansvif.exe -static -static-libgcc -static-libstdc++`  
`gcc src/win/printf.c -o printf.exe`  
  
If all goes smoothly, it should compile and you should be good to go.  I've had problems compiling for OpenBSD with recent ansvif versions.  If you would like to fix this, feel free, but I haven't had the time!