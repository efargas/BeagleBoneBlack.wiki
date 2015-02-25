# Welcome to the BeagleBoneBlack wiki!
### **C/C++ Cross-Compilation for Embedded Linux using Eclipse (Luna), CDT, RSE & Remote Debug on Ubuntu 14.04**
1. we need to install **build-essential**. In a terminal with root permissions execute this commands:
    * `sudo apt-get update` 
    * `sudo apt-get install build-essential`

2. Install Cross-compilng Toolchain for arm  **arm-linux-gnueabihf**:
    * `sudo apt-get install libc6-dev-armhf-cross binutils-arm-linux-gnueabihf linux-libc-dev-armhf-cross libstdc++6-arm libstdc++6-arm64-cross  libstdc++6-armel-cross  libstdc++6-armhf-cross`    


    ```  
    ubuntu@ubuntu:~$ sudo apt-get install gcc-4.7-arm-linux-gnueabihf g++-4.7-arm-linux-gnueabihf  
    Leyendo lista de paquetes... Hecho  
    Creando árbol de dependencias  
    Leyendo la información de estado... Hecho  
    Se instalarán los siguientes paquetes extras:  
        cpp-4.7-arm-linux-gnueabihf gcc-4.7-arm-linux-gnueabihf-base libcloog-ppl1  
        libgcc-4.7-dev-armhf-cross libgmpxx4ldbl libgomp1-armhf-cross libppl-c4  
        libppl13 libstdc++6-4.7-dev-armhf-cross   
    Paquetes sugeridos:  
        gcc-4.7-locales g++-4.7-multilib-arm-linux-gnueabihf gcc-4.7-doc  
        libstdc++6-4.7-dbg-armhf-cross gcc-4.7-multilib-arm-linux-gnueabihf  
        libmudflap0-4.7-dev-armhf-cross libgcc1-dbg-armhf-cross  
        libgomp1-dbg-armhf-cross libitm1-dbg-armhf-cross libquadmath-dbg-armhf-cross  
        libmudflap0-dbg-armhf-cross  
    Se instalarán los siguientes paquetes NUEVOS:  
        cpp-4.7-arm-linux-gnueabihf g++-4.7-arm-linux-gnueabihf  
        gcc-4.7-arm-linux-gnueabihf gcc-4.7-arm-linux-gnueabihf-base libcloog-ppl1 
        libgcc-4.7-dev-armhf-cross libgmpxx4ldbl libgomp1-armhf-cross libppl-c4  
        libppl13 libstdc++6-4.7-dev-armhf-cross  
    0 actualizados, 11 se instalarán, 0 para eliminar y 0 no actualizados.  
    Necesito descargar 15,5 MB de archivos.  
    Se utilizarán 57,6 MB de espacio de disco adicional después de esta operación.  
    ¿Desea continuar? [S/n]
    ```  

3. Move to **/usr/bin** directory `cd /usr/bin` and search for gcc compiler `ls arm*`. At this point we will make a symbolinc to the compiler looking  for easy futures upgrades:  
 

        ubuntu@ubuntu:~$ cd /usr/bin/
        ubuntu@ubuntu:/usr/bin$ ls arm*
        arm2hpdl                            arm-linux-gnueabihf-gcov-4.7
        arm-linux-gnueabihf-addr2line       arm-linux-gnueabihf-gprof
        arm-linux-gnueabihf-ar              arm-linux-gnueabihf-ld
        arm-linux-gnueabihf-as              arm-linux-gnueabihf-ld.bfd
        arm-linux-gnueabihf-c++filt         arm-linux-gnueabihf-ld.gold
        arm-linux-gnueabihf-cpp-4.7         arm-linux-gnueabihf-nm
        arm-linux-gnueabihf-dwp             arm-linux-gnueabihf-objcopy
        arm-linux-gnueabihf-elfedit         arm-linux-gnueabihf-objdump
        arm-linux-gnueabihf-g++-4.7         arm-linux-gnueabihf-ranlib
        arm-linux-gnueabihf-gcc-4.7         arm-linux-gnueabihf-readelf
        arm-linux-gnueabihf-gcc-ar-4.7      arm-linux-gnueabihf-size
        arm-linux-gnueabihf-gcc-nm-4.7      arm-linux-gnueabihf-strings
        arm-linux-gnueabihf-gcc-ranlib-4.7  arm-linux-gnueabihf-strip
        ubuntu@ubuntu:/usr/bin$ sudo ln -s arm-linux-gnueabihf-gcc-4.7 arm-linux-gnueabihf
        [sudo] password for ubuntu: 
        ubuntu@ubuntu:/usr/bin$ ll arm*
        -rwxr-xr-x 1 root root   10456 feb 19  2014 arm2hpdl*
        lrwxrwxrwx 1 root root      27 feb 25 03:39 arm-linux-gnueabihf -> arm-linux-gnueabihf-gcc-4.7*
        -rwxr-xr-x 1 root root   27720 feb 26  2014 arm-linux-gnueabihf-addr2line*
        -rwxr-xr-x 2 root root   60456 feb 26  2014 arm-linux-gnueabihf-ar*
        -rwxr-xr-x 2 root root  633856 feb 26  2014 arm-linux-gnueabihf-as*
        -rwxr-xr-x 1 root root   27200 feb 26  2014 arm-linux-gnueabihf-c++filt*
        -rwxr-xr-x 1 root root  562424 feb 26  2014 arm-linux-gnueabihf-cpp-4.7*
        -rwxr-xr-x 1 root root 2818200 feb 26  2014 arm-linux-gnueabihf-dwp*
        -rwxr-xr-x 1 root root   31504 feb 26  2014 arm-linux-gnueabihf-elfedit*
        -rwxr-xr-x 1 root root  566520 feb 26  2014 arm-linux-gnueabihf-g++-4.7*
        -rwxr-xr-x 1 root root  562424 feb 26  2014 arm-linux-gnueabihf-gcc-4.7*
        -rwxr-xr-x 1 root root   26952 feb 26  2014 arm-linux-gnueabihf-gcc-ar-4.7*
        -rwxr-xr-x 1 root root   26952 feb 26  2014 arm-linux-gnueabihf-gcc-nm-4.7*
        -rwxr-xr-x 1 root root   26952 feb 26  2014 arm-linux-gnueabihf-gcc-ranlib-4.7*
        -rwxr-xr-x 1 root root  215760 feb 26  2014 arm-linux-gnueabihf-gcov-4.7*
        -rwxr-xr-x 1 root root   98536 feb 26  2014 arm-linux-gnueabihf-gprof*
        -rwxr-xr-x 4 root root  525584 feb 26  2014 arm-linux-gnueabihf-ld*
        -rwxr-xr-x 4 root root  525584 feb 26  2014 arm-linux-gnueabihf-ld.bfd*
        -rwxr-xr-x 2 root root 3977952 feb 26  2014 arm-linux-gnueabihf-ld.gold*
        -rwxr-xr-x 2 root root   40728 feb 26  2014 arm-linux-gnueabihf-nm*
        -rwxr-xr-x 2 root root  220144 feb 26  2014 arm-linux-gnueabihf-objcopy*
        -rwxr-xr-x 2 root root  339336 feb 26  2014 arm-linux-gnueabihf-objdump*
        -rwxr-xr-x 2 root root   60456 feb 26  2014 arm-linux-gnueabihf-ranlib*
        -rwxr-xr-x 1 root root  426736 feb 26  2014 arm-linux-gnueabihf-readelf*  
        -rwxr-xr-x 1 root root   27560 feb 26  2014 arm-linux-gnueabihf-size*  
        -rwxr-xr-x 1 root root   27584 feb 26  2014 arm-linux-gnueabihf-strings*  
        -rwxr-xr-x 2 root root  220152 feb 26  2014 arm-linux-gnueabihf-strip*  
        ubuntu@ubuntu:/usr/bin$  







