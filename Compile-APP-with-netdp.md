### 1. Compile DPDK 

*  Download latest DPDK package to your linux PC from [DPDK website](http://dpdk.org)
*  Uncompress the package to your path, for example:/home/mytest/
*  $ make config T=x86_64-native-linuxapp-gcc   
*  $ make install T=x86_64-native-linuxapp-gcc
*  $ export RTE_SDK=/home/mytest/dpdk
*  $ export RTE_TARGET=x86_64-native-linuxapp-gcc

### 2. Compile your fastpath application with netdp lib
* Download librte_netdp from [netdp repository](https://github.com/dpdk-net/netdp.git) 
* Copy netdp directory to your working directory, for example: /home/mytest/
* $ export RTE_ODP=/home/mytest/dpdk-odp
* Update your app Makefile, add below two lines.
```
CFLAGS += -I $(RTE_ODP)/include/
LDLIBS += $(RTE_ODP)/librte_netdp/librte_netdp.a
```
* make your app

### 3. Compile example fathpath appliation(opendp) with netdp lib
* Go to /home/mytestdpdk-odp/opendp/ directory
* make