# Welcome to the BeagleBoneBlack wiki!
### **C/C++ Cross-Compilation for Embedded Linux using Eclipse (Luna), CDT, RSE & Remote Debug on Ubuntu 14.04**
1. we need to install **build-essential**. In a terminal with root permissions execute this commands:
    * `sudo apt-get update` 
    * `sudo apt-get install build-essential`

2. Install Cross-compilng Toolchain for arm  **arm-linux-gnueabihf**:
    * `sudo apt-get install libc6-dev-armhf-cross binutils-arm-linux-gnueabihf linux-libc-dev-armhf-cross libstdc++6-arm libstdc++6-arm64-cross  libstdc++6-armel-cross  libstdc++6-armhf-cross`  

        ```
        ubuntu@ubuntu-virtual-machine:~$ sudo apt-get install gcc-4.7-arm-linux-gnueabihf g++-4.7-arm-linux-gnueabihf  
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







