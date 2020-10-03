## E_SMI_BDB sysErrCode=12 Cannot allocate memory

```
--------------------------- 
  Secondo-SMI Error Stack   
--------------------------- 
E_SMI_BDB sysErrCode=12 Cannot allocate memory -> [bdbFile.cpp:1622]
```

This error is most likely caused by a too small memory error for lock objects (more information can be found [here](https://docs.oracle.com/cd/E17275_01/html/programmer_reference/lock_am_conv.html) and [here](https://docs.oracle.com/database/bdb181/html/bdb-sql/lockingnotes.html)). To solve this problem, two known solutions do exist:

* Disable the transactions in Secondo. This can be done by setting `RTFlags += SMI:NoTransactions` in your SecondoConfig.ini
* Increase the memory area for locks. This is controlled by the following settings in the SecondoConfig.ini
```
[BerkeleyDB]

MaxLockers=100
MaxLocks=5000
MaxLockObjects=5000
```

In most cases the values for `MaxLocks` and `MaxLockObjects` needs to be increased.


## Readline Support (History) is not available

SECONDO contains a history function (arrow up and down, search for history entries). This function is only available if SECONDO was complied with readline support. To check if the readline support is available on your system, please execute `export | grep readline`. If `readline` is set to false, change this value in your `.secondorc`, open a new shell and execute:

```shell
cd $SECONDO_BUILD_DIR
cd UserInterfaces
make clean
cd ..
make
```

## Compile error 'syntax error, unexpected string, expecting =' in *.y files

This error indicates, that you are using an outdated version of Bison. Please ensure that you have updated your [project dependencies](http://dna.fernuni-hagen.de/Secondo.html/content_install.html). At least Bison 3.0.4 is required to build the project.

## Compile error ''register' storage class specifier is deprecated and incompatible with C++17'

This error indicates, that you are using an outdated version of Flex. Please ensure that you have updated your [project dependencies](http://dna.fernuni-hagen.de/Secondo.html/content_install.html). At least Flex 2.6.4 is required to build the project.

## Compile error 'undefined reference to `TempRelation::BasicType\[abi:cxx11\]()'

A part of the project was built with an older C++ standard, another part with the C++17 standard (`-std=c++17`). The liker is unable to link these files. Please update your SECONDO to the most recent version and run:

```bash
make clean
make
```

## Compile warning '*.dep: No such file or directory'

This message was shown when the dependency files could not be loaded by `make`. This happens when the code is complied for the first time or a `make clean` was performed. This warning can be ignored and is also fixed in the current development version.