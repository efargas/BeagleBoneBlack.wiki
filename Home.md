# Welcome to the BeagleBoneBlack wiki!
### **C/C++ Cross-Compilation for Embedded Linux using Eclipse (Luna), CDT, RSE & Remote Debug on Ubuntu 14.04**
1. First we need to install the development tools **build-essential**. In a terminal with root permissions execute this commands:
    * `sudo apt-get update` 
    * `sudo apt-get install build-essential`

2. Install Cross-compilng Toolchain for arm  **arm-linux-gnueabihf**:
    * `sudo apt-get install libc6-dev-armhf-cross binutils-arm-linux-gnueabihf linux-libc-dev-armhf-cross libstdc++6-armhf-cross libstdc++6-arm64-cross  libstdc++6-armel-cross  libstdc++6-armhf-cross`    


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

3. Move to **/usr/bin** directory `cd /usr/bin` and search for gcc compiler `ls arm*`. At this point we will make a symbolic link to the compilers. This will be usefulf for future gcc upgrades or keeping multiple versions of the compilers:   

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
        ubuntu@ubuntu:/usr/bin$ sudo ln -s arm-linux-gnueabihf-gcc-4.7 arm-linux-gnueabihf-gcc  
        [sudo] password for ubuntu: 
        ubuntu@ubuntu:/usr/bin$ sudo ln -s arm-linux-gnueabihf-g++-4.7 arm-linux-gnueabihf-g++  
        ubuntu@ubuntu:/usr/bin$ ll arm*
        -rwxr-xr-x 1 root root   10456 feb 19  2014 arm2hpdl*
        lrwxrwxrwx 1 root root      27 feb 26 01:46 arm-linux-gnueabihf-g++ -> arm-linux-gnueabihf-g++-4.7*
        ubuntu@ubuntu:/usr/bin$ sudo ln -s arm-linux-gnueabihf-gcc-4.7 arm-linux-gnueabihf-gcc
        -
        -
        -
        ubuntu@ubuntu:/usr/bin$  

4. Now go to [Eclipse.org](http://www.eclipse.org/downloads) and download **Eclipse IDE for C/C++ Developers Linux 64 Bit edition.**

    ![eclipse_down](https://raw.githubusercontent.com/efargas/BeagleBoneBlack/master/Images/1.png)  
    ![eclipse_down](https://cloud.githubusercontent.com/assets/9705611/6379568/92aabbf8-bd33-11e4-99f6-bf19eedb3241.png)
Once it has downloaded proceed to extract and install them with the following commands:
  * Navigate to your download folder or whenever you had downloaded eclipse: `cd /home/ubuntu/Downloads`  
  * Extract de **eclipse.tar.gz**: `tar -xvf eclipse-cpp-luna-SR1a-linux-gtk-x86_64.tar.gz`
  * Once finished move it to root directory `mv eclipse ..` and _cd_ it `cd ../eclipse`
  * Try to run it: `./eclipse &`
    ![jdk_error](https://cloud.githubusercontent.com/assets/9705611/6380194/26e80948-bd38-11e4-845e-a3f664fdef5e.png)
  * If you get this popup you haven't have installed Java Virtual Machine, so we proceed to install it. Go to [Java Oracle](http://java.oracle.com) and download the latest Java SE Development Kit 8u31.
    ![javajvm](https://cloud.githubusercontent.com/assets/9705611/6380549/bb441468-bd3a-11e4-9890-f934c71a9bf3.png)
  * Just select **Java Platform (JDK) 8u31,** next accept the agreement and download for linux 64 bits. ![javadown](https://cloud.githubusercontent.com/assets/9705611/6380900/81e8f302-bd3d-11e4-9f9f-b732e449fb74.png)
![agree](https://cloud.githubusercontent.com/assets/9705611/6381003/4c2d12b0-bd3e-11e4-81a4-0e55763eacda.png)
  * Move to **Download** directory `cd ~/Downloads` and extract the downloaded file `tar zxvf jdk-8u31-linux-x64.tar.gz`.
  Make a new directory `sudo mkdir /usr/java` and move in the extracted folder `sudo mv jdk1.8.0_31/ /usr/java`.
  Locate java executable in this path `cd /usr/java/jdk1.8.0_31/jre/bin` and check version with `./java -version`
  * Now we need to set the environment variables to tell the system where to look for the java's executable:  
  Create a file `sudo nano /etc/profile.d/oraclejdk.sh` with the following content (adapt the paths to reflect the path where you stored your JDK):

    ``` 
    export J2SDKDIR=/usr/java/jdk1.8.0_31
    export J2REDIR=/usr/java/jdk1.8.0_31/jre
    export PATH=$PATH:/usr/java/jdk1.8.0_31/bin:/usr/java/jdk1.8.0_31/db/bin:/usr/java/jdk1.8.0_31/jre/bin
    export JAVA_HOME=/usr/java/jdk1.8.0_31
    export DERBY_HOME=/usr/java/jdk1.8.0_31/db
     ```        
  * Make it executable `chmod +x  /etc/profile.d/oraclejdk.sh`  
  Done! Those paths will only be recognized after you logout or restart, so if you want to use them right away run `source /etc/profile.d/oraclejdk.sh`.  
  To verify that the environment are set correctly run `java -version`

     ```
    ubuntu@ubuntu:/etc/profile.d$ java -version
    java version "1.8.0_31"
    Java(TM) SE Runtime Environment (build 1.8.0_31-b13)
    Java HotSpot(TM) 64-Bit Server VM (build 25.31-b07, mixed mode)
     ```
  * If all is correct go to eclipse's folder `cd ~/eclipse` ans run it again `./eclipse &`, the program will launch and prompt for a place to store your Workspace folder, set it and OK and Welcome screen will appear.  
    Create a new C++ project: `File/New/C++ Project `  
    Give it a name `testARM`, choose `Hello World C++ Project` and `Cross GCC` Toolchain.  
    ![projectt](https://cloud.githubusercontent.com/assets/9705611/6383858/74492cc2-bd55-11e4-945e-8094b411efb7.png)  
  * Till Next until Configuration of Cross GCC path and prefix.  
  On Cross compiler prefix input put: `arm-linux-gnueabihf-`  
  On Cros compiler path input put: `/usr/bin` and click on Finish to create the project.
    ![project](https://cloud.githubusercontent.com/assets/9705611/6383746/4e3dfbb2-bd54-11e4-97f2-ca9243c08138.png)  
  * Now click on Run to compile and see if there are warnings or errors on Problems tab under the code.
    ![exampleprograma](https://cloud.githubusercontent.com/assets/9705611/6384311/227bcc50-bd5b-11e4-9675-fb43e8b8ff79.png)  
  No way to run the progrma becouse its targeted to run arm arch device.

5. The next goal will be install the Remote Site Explorer (RSE) tool, so go to:  `Help/Install New Software`.  
  * On Work with dropdown list select: `Luna - http://download.eclipse.org/releases/luna`  
  On Find input type: `remote` and will filter and show packages in the list below, select from **General Purpose Tools** -> **Remote Site Explorer User Action** and click Next, Next, Accept the agreements and Finnish.  
     ![rse](https://cloud.githubusercontent.com/assets/9705611/6384495/9bb4f824-bd5d-11e4-80e0-0b5631235bc4.png)  
  * You will be propmt to setart Eclipse once finished install RSE, Restart it.  
  Now go to `Window/Show View/Other` and open `Remote Systems` folder, check `Remote Systems` and press OK.  
     ![rse2](https://cloud.githubusercontent.com/assets/9705611/6384610/32e113f8-bd5f-11e4-8ce8-db39ce20022b.png)  
  * Attach the Remote System tab on the left panel, right click on the blank area and choose `New/Connection`  
  Select Linux from the list and Next.  
  On Parent profile appears own machine name: `ubuntu-virtual-machine`  
  On Host name put the IP Address of Beaglebone: `192.168.7.2`  
  On Connection name: `BeagleBone Black` and Next.  
    ![res3](https://cloud.githubusercontent.com/assets/9705611/6384714/7ed98942-bd60-11e4-802c-6f33d81a5ae8.png)  
  * Select from the left checkboxes the one that says `ssh.files` and Next.  
  Check aigain from the left the one that says `prcesses.shell.linux` and Next.  
  And now check `ssh.shells` Next and finally must be selected by default `ssh.terminals`, Finish.  
  
    ![connection](https://cloud.githubusercontent.com/assets/9705611/6384802/f1f8fb50-bd61-11e4-8d07-2933fb37423f.png)  
  
  * Select BeagleBone Black connection from the left panel, right click and **Connect**.  
    ![connect](https://cloud.githubusercontent.com/assets/9705611/6397589/0e2d6764-bde6-11e4-8ace-d87b8814a418.png)  
  
  * Now enter your BB credentials and Accept everything, and Done, you can now see your folders and files from sftp folder tree on the left side.  
  You can easily drag and drop files and folders from local to BeableBone.  
    ![connected](https://cloud.githubusercontent.com/assets/9705611/6397634/60404080-bde6-11e4-97e7-f4cf40370798.png)  
  
  * If right clink on Ssh Terminals under BeagleBone Black Connection and click on launch terminal, a terminal tab will be opened. Now you can do anything without leave Eclipse IDE.  
    ![terminal2](https://cloud.githubusercontent.com/assets/9705611/6397876/20df6efa-bde8-11e4-9c0a-f8a7e1b005ef.png)  
  
  * Next Step open a linux terminal in your host machine and generate rsa ssh-key, we need id to deploy and run binaries directly to the beaglebone, no need to manually copy files. 
  Type in a terminal `ssh-keygen`.  

     ```
    ubuntu@ubuntu:~$ ssh-keygen
    Generating public/private rsa key pair.
    Enter file in which to save the key (/home/ubuntu/.ssh/id_rsa): 
    Enter passphrase (empty for no passphrase): 
    Enter same passphrase again: 
    Your identification has been saved in /home/ubuntu/.ssh/id_rsa.
    Your public key has been saved in /home/ubuntu/.ssh/id_rsa.pub.
    The key fingerprint is:
    64:5d:3a:ae:db:4c:5c:ed:6c:d6:db:98:9f:25:d1:ef ubuntu@ubuntu
    The key's randomart image is:
    +--[ RSA 2048]----+
    |            .    |
    |         . o     |
    |        o +      |
    |       o . . . . |
    |        S . . o .|
    |         o . o o.|
    |        . o   * +|
    |         =   o ==|
    |        . o   o+E|
    +-----------------+
     ```  
  * Type `ssh-copy-id ubuntu@192.168.7.2`  

     ```
    ubuntu@ubuntu-virtual-machine:~$ ssh-copy-id ubuntu@192.168.7.2
    /usr/bin/ssh-copy-id: INFO: attempting to log in with the new key(s), to filter out any that are already installed
    /usr/bin/ssh-copy-id: INFO: 1 key(s) remain to be installed -- if you are prompted now it is to install the new keys
    ubuntu@192.168.7.2's password: 

    Number of key(s) added: 1

    Now try logging into the machine, with:   "ssh 'ubuntu@192.168.7.2'"
    and check to make sure that only the key(s) you wanted were added.
     ```  

  * Next `ssh-add` and `ssh ubuntu@192.168.7.2` , no need to login due the added key.
  And now we will be able to connect, try `uname -a` to see if you have login succesfully.   
     ```
    ubuntu@ubuntu:~$ ssh-add
    Identity added: /home/ubuntu/.ssh/id_rsa (/home/ubuntu/.ssh/id_rsa)
    ubuntu@ubuntu:~$ ssh ubuntu@192.168.7.2
    Welcome to Ubuntu 14.04.1 LTS (GNU/Linux 3.8.13-bone56 armv7l)

     * Documentation:  https://help.ubuntu.com/
    Last login: Thu Feb 26 18:46:17 2015 from 192.168.7.1
    ubuntu@arm:~$ uname -a
    Linux arm 3.8.13-bone56 #1 SMP Thu Jun 5 03:28:17 UTC 2014 armv7l armv7l armv7l GNU/Linux
    ubuntu@arm:~$ exit
    logout
    Connection to 192.168.7.2 closed.
    ubuntu@ubuntu:~$ 
     ```  
  
  * Now move to Eclipse Again and open a terminal to the BeagleBone and make a direcory where we will deploy the binaries `mkdir ~/Test`.  
  Open project **Properties**, under **C/C++ Build** choose **Settings** -> on the other side click on **Build Steps** tab and look for **Post-build steps Command** and write: `scp testARM ubuntu@192.168.7.2:/home/ubuntu/Test`.  
  
    ![deploy](https://cloud.githubusercontent.com/assets/9705611/6399344/0d353722-bdf2-11e4-9c30-6a8ae452a804.png)  
  
  * Click **OK** and will return to main screen, lets see if it works, click on **Build** and see if `ls ~/Test` on the terminal show the uploaded binary and run it.  
  
     ```
    ubuntu@arm:~$ mkdir ~/Test
    ubuntu@arm:~$ ls ~/Test
    ubuntu@arm:~$  //After Build//
    ubuntu@arm:~$ ls ~/Test
     testaARM
    ubuntu@arm:~$ cd Test/
    ubuntu@arm:~/Test$ ./testaARM 
    !!!Hello World!!!
    ubuntu@arm:~/Test$ 
     ```  
  
6. Time to setup a Remote Debuger.
  * First to install on beaglebone **gdbserver**: `sudo apt-get update && sudo apt-get install gdbserver`.  
  On host machine install **gdb-multiarch**: `sudo apt-get update && sudo apt-get install gdb-multiarch`.  
  When finish go to your eclipse project directory and create a file called **.gdbinit**: `nano .gdbinit` and write on it `set architecture arm` and save file.  
  
  * Now enter on **Debug Configurations** on Eclipse an double click on **C/C++ Remote Aplication**.  
  In **Debugger** tab **GDB debugger** put the path to **gdb-multiarch**: `/usr/bin/gdb-multiarch`.  
  And in **GDB command file** the path to the **.gdbinit** file: `/home/ubuntu/workspace/testaARM/.gdbinit`.  
    ![debug](https://cloud.githubusercontent.com/assets/9705611/6400614/63b37e1c-bdfa-11e4-881e-125fc4044928.png)  
  On **GDB server settings** tab can configure the port of gdbserver.  


