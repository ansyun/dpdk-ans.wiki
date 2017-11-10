### 1. Compile DPDK 

*  Download latest DPDK package to your linux PC from [DPDK website](http://dpdk.org)
*  Uncompress the package to your path, for example:/home/mytest/
*  $ make config T=x86_64-native-linuxapp-gcc   
*  $ make install T=x86_64-native-linuxapp-gcc
*  $ export RTE_SDK=/home/mytest/dpdk
*  $ export RTE_TARGET=x86_64-native-linuxapp-gcc

### 2. Compile ans
* $ git clone https://github.com/ansyun/dpdk-ans.git
* $ export RTE_ANS=/home/mytest/dpdk-ans
* $ ./install_deps.sh
* $ cd ans
* $ make