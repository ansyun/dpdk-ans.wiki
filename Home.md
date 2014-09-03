### NETDP overview
NETDP provide a userspace TCP/IP stack for use with DPDK. NETDP is a static library which can be compiled with your App. You can add or delete ether interface, IP address and static routing from NETDP. Your App can forward traffic to NETDP.

    |-------| |----------------------------| 
    |       | | NETDP                      | 
    |       | ||--------------------------|| 
    |       | ||       UDP TCP            || 
    |       | ||--------------------------|| 
    |  APP  | ||     ARP IP  ROUTING      || 
    |       | ||--------------------------|| 
    |       | ||      Ethernet            || 
    |       | |----------------------------| 
    |-------| |----------------------------| 
    |--------------------------------------| 
    |               DPDK                   | 
    |--------------------------------------| 

###  How to compile APP with netdp lib?
  
Please refer to ["compile app with netdp" page](https://github.com/dpdk-net/netdp/wiki/Compile-APP-with-netdp)

###  How to use NETDP in APP?
  
Please refer to ["Use NETDP in APP" page](https://github.com/dpdk-net/netdp/wiki/Use-NETDP-in-your-APP)

###  How to configure ethernet and IP address in APP?
  
Please refer to ["Configure ether and IP address in app" page](https://github.com/dpdk-net/netdp/wiki/Configure-ether-and-IP-address)

###  How to configure routing in APP?
  Please refer to ["Configure static routing in app" page](https://github.com/dpdk-net/netdp/wiki/Configure-routing)

###  Demo
  Please refer to ["Demo" page](https://github.com/dpdk-net/netdp/wiki/Demo)