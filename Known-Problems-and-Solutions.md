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

SECONDO contains a history function (arrow up and down, search for history entries). This function is only available, if SECONDO was complied with readline support. To check if the readline support is available on your system, please execute `export | grep readline`. If `readline` is set to false, change this value in your `.secondorc`, open a new shell and execute:

```shell
cd $SECONDO_BUILD_DIR
cd UserInterfaces
make clean
cd ..
make
```