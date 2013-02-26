In the future, StochHMM source code will be available in a Tar-compressed archive.  However, currently it is only available by cloning the git repository.   StochHMM is located at Github and Google Code.   The git repositories are updated in tandem.  However, only Github contains the development branch of the project.

---Preliminary Instructions---

# Compiling StochHMM using Unix Command-Line (Linux, Mac OS X)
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

```
$ cd StochHMM
$ make
```

This uses the makefile to compile StochHMM binary and static library.  

*The StochHMM make file uses g++ to compile the executable and library.  If you are using something other than g++, change line 159 of the makefile to the appropriate compiler.*

[Next: Running StochHMM](Running-StochHMM)