### 1. Compile DPDK 

*  Download latest DPDK package to your linux PC from [DPDK website](http://dpdk.org)
*  Uncompress the package to your path, for example:/home/mytest/
*  $ make config T=x86_64-native-linuxapp-gcc   
*  $ make install T=x86_64-native-linuxapp-gcc
*  $ export RTE_SDK=/home/mytest/dpdk
*  $ export RTE_TARGET=x86_64-native-linuxapp-gcc

### 2. Compile your app with netdp lib
* Download librte_netdp from [netdb repository](https://github.com/dpdk-net/netdp.git) 
* Copy librte_netdp directory to your working directly, for example: /home/mytest/netdp/librte_netdp/
* $ export RTE_NETDP=/home/mytest/netdp
* Update your app Makefile, add below two lines.
```
CFLAGS += -I $(RTE_NETDP)/librte_netdp/include/
LDLIBS += $(RTE_NETDP)/librte_netdp/librte_netdp.a
```
* make your app