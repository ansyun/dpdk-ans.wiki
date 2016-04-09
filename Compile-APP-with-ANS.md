### 1. Compile DPDK 

*  Download latest DPDK package to your linux PC from [DPDK website](http://dpdk.org)
*  Uncompress the package to your path, for example:/home/mytest/
*  $ make config T=x86_64-native-linuxapp-gcc   
*  $ make install T=x86_64-native-linuxapp-gcc
*  $ export RTE_SDK=/home/mytest/dpdk
*  $ export RTE_TARGET=x86_64-native-linuxapp-gcc

### 2. Compile your fastpath application with ANS lib
* Download librte_netdp from [netdp repository](https://github.com/opendp/dpdk-ans.git) 
* Copy ANS directory to your working directory, for example: /home/mytest/
* $ export RTE_ANS=/home/mytest/dpdk-ans
* Update your app Makefile, add below two lines.
```
CFLAGS += -I $(RTE_ANS)/include/
LDLIBS += $(RTE_ANS)/librte_netdp/librte_netdp.a
```
* make your app

### 3. Compile example fathpath appliation(opendp) with ANS lib
* Go to /home/mytest/dpdk-odp/ANS/ directory
* make