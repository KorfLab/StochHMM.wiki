Currently, StochHMM source code is available by cloning the git repository.   StochHMM is located at Github and Google Code.   The git repositories are updated in tandem.  StochHMM source code is also available in a Tar-gzipped archive. 

## Downloading from Google Code


## Compiling StochHMM using GNU make(Linux, Mac OS X, Windows)
##1. Clone the StochHMM git repository
Change to a directory were you would like to clone the StochHMM repository.   It will create a folder called StochHMM in your current directory

###Cloning from Github
```
$ git clone git://github.com/KorfLab/StochHMM.git
```

###Cloning from Google Code
```
$ git clone https://lottpaul@code.google.com/p/stochhmm/ 
```

##2. Compiling StochHMM
StochHMM uses the GNU automake tools to generate the make file
```
$ cd StochHMM
$ ./configure
$ make
```
This uses the makefile to compile StochHMM binary and static library.  

The StochHMM executable will be compiled in the projects root directory. On Linux and Mac OS X systems, the executable will be ```stochhmm```.  On Windows systems, the executable will be ```stochhmm.exe```.  The library libstochhmm.a will be located in the src/ directory.

StochHMM has been compiled and tested on Ubuntu 12.04, Mac OS X, and Windows 


[Next: Running StochHMM](Running-StochHMM)