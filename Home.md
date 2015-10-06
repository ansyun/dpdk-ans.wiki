### NETDP overview
NETDP provide a userspace TCP/IP stack for use with DPDK. NETDP is a static library which can be compiled with your App. You can add or delete ether interface, IP address and static routing from NETDP. Your App can forward traffic to NETDP.
     
    |--------------------------------------| 
    |            APPLICATION               | 
    |--------------------------------------| 
    |       | |NETDP                       | 
    |       | ||--------------------------||
    |       | ||       SOCKET             || 
    |       | ||--------------------------|| 
    |       | ||       UDP TCP ICMP       || 
    |       | ||--------------------------|| 
    |  ODP  | ||     ARP IP ROUTING       || 
    |       | ||--------------------------|| 
    |       | ||      Ethernet            || 
    |       | |----------------------------| 
    |-------| |----------------------------| 
    |--------------------------------------| 
    |               DPDK                   | 
    |--------------------------------------| 

###  How to compile APP with netdp lib?
  
Please refer to ["Compile app with netdp" page](https://github.com/dpdk-net/netdp/wiki/Compile-APP-with-netdp)

###  How to use NETDP in APP?
  
Please refer to ["Use NETDP in APP" page](https://github.com/dpdk-net/netdp/wiki/Use-NETDP-in-your-APP)

###  How to configure IP and routing by API?
  
Please refer to ["Configure IP and routing by API" page](https://github.com/dpdk-net/netdp/wiki/Configure-iproute-by-API)

###  How to configure IP and routing by commands?
  Please refer to ["Configure IP and routing by commands" page](https://github.com/dpdk-net/netdp/wiki/Configure-iproute-by-commands)

###  How to establish UDP socket with epoll?
  Please refer to ["UDP socket" page](https://github.com/opendp/dpdk-odp/wiki/UDP-socket)

###  How to establish TCP socket with epoll?
  Please refer to ["TCP socket" page](https://github.com/opendp/dpdk-odp/wiki/TCP-socket)

###  Demo
  * [IP forwarding Demo](https://github.com/opendp/dpdk-odp/wiki/Demo::IP-forwarding)
  * [UDP socket Demo](https://github.com/opendp/dpdk-odp/wiki/Demo::UDP-socket)