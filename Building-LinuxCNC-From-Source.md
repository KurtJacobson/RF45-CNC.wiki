## Introduction

These are to steps needed to build a Run In Place **(RIP)** version of LinuxCNC from source.  This is the best way to try out the LinuxCNC development branches as it does not effect your installed version of LinuxCNC.  It is also the only reasonable way to install LinuxCNC if you are planning to make any modifications to the source.

## Building LinuxCNC

### Get the source code
Open a terminal were you would like to build LinuxCNC.  
I use `~/sources`, to keep things neat, but you can put it wherever you like. Then say  

`$ git@github.com:LinuxCNC/linuxcnc.git linuxcnc-dev`  

### Configure
`$ cd linuxcnc-dev`  
`$ cd debian`  
`$ ./configure uspace`  

`uspace` works for machines with vanilla kernels and Preempt-RT, if you are running an RTAI kernel than use `-r` instead.

### Install build dependencies
`$ cd ..`  
`$ dpkg-checkbuilddeps`

Copy/paste any list of build deps then install with  
`$ sudo apt-get install "list of deps"`  

Check deps again  
`$ dpkg-checkbuilddeps`  

### Configure
`$ cd src`  
`$ ./autogen.sh`  
`$ ./configure`  

### Make
`$ make -j4`  

Allow access to hardware  
`$ sudo make setuid`  

## Running LinuxCNC
### Setup the RIP environment
You need to run this each time you open a new terminal.  
`$ . ../scripts/rip-environment`  


### Launch LinuxCNC   
`$ linuxcnc`  

LinuxCNC will print the version that is running, check that it is what you expected.