## An operation in SECONDO is slow. How can I investigate this?

You can use a profiler like [callgrind](https://valgrind.org/docs/manual/cl-manual.html) to investigate the problem.

In one shell, execute ```watch "callgrind_control -e -b"```

In another shell execute ```./SecondoTTYBDB --profile```

You will now see in the first shell the current stack trace of SECONDO while it is running. Execute the slow operation and have a look at the stack trace, and you see in which operations the CPU time is spent. 

After you have finished your operation and you have quit SECONDO, a file named `callgrind.out.<pid>` is written into the current directory. The file is containing the stack trace of the This file can be analyzed by executing `callgrind_annotate <filename>`. 

## ld: [...] building for macOS-arm64 but attempting to link with file built for macOS-x86_64

It seems you are using a Mac with a ARM-based CPU. Your SECONDO-SDK was build on an Intel CPU. Please delete your old SECONDO-SDK (e.g., `rm ~/secondo-sdk`) and reinstall the latest SECONDO-SDK. Please also re-install your BerkeleyDB installation.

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

## Compile error 'syntax error, unexpected string, expecting =' in *.y files

This error indicates, that you are using an outdated version of Bison. Please ensure that you have updated your [project dependencies](https://secondo-database.github.io/content_install.html). At least Bison 3.0.4 is required to build the project.

## Compile error ''register' storage class specifier is deprecated and incompatible with C++17'

This error indicates, that you are using an outdated version of Flex. Please ensure that you have updated your [project dependencies](https://secondo-database.github.io/content_install.html). At least Flex 2.6.4 is required to build the project.

## Compile error 'undefined reference to `TempRelation::BasicType\[abi:cxx11\]()'

A part of the project was built with an older C++ standard, another part with the C++17 standard (`-std=c++17`). The liker is unable to link these files. Please update your SECONDO to the most recent version and run:

```bash
make clean
make
```

## Compile error 'fatal error: libxml/xmlreader.h: No such file or directory'

The _GNOME XML library_ was not found on the system. Please install the library and the needed development files on the system. On Debian/Ubuntu based systems, this can be done by executing `apt-get install libxml2-dev`.

## How to run checkpd in git as a pre-commit check
Commits on GitHub are tested asynchronously by `checkpd` and a _GitHub Action_. Due to the asynchronous execution, it may take some time before an error is reported. To execute `checkpd` locally before a commit is made, use the included _pre-commit check_. This check can be enabled by executing the command  `cp -av CM-Scripts/pre-commit .git/hooks/pre-commit` from the root directory of your git repository. 


## How to speed up the compilation process?
You can use `ccache` to cache compilation units (even `make clean / make -j $(nproc)` is quite fast afterward. Simply add the following lines to your `.secondorc` file:

```
export SECONDO_CC="ccache gcc"
export SECONDO_CPP="ccache g++"
```

The cache can be checked by running `ccache -s`.