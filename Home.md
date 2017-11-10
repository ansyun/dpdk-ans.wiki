### ANS overview
ANS(accelerated network stack)provide a userspace TCP/IP stack for use with DPDK. ANS is a static library which can be compiled with your App. You can add or delete ether interface, IP address and static routing from ANS. Your App can forward traffic to ANS.
     
    |------------------------------| 
    |         APPLICATION          | 
    |------------------------------| 
    | |--------------------------| | 
    | | ANS                      | | 
    | |--------------------------| | 
    | |       SOCKET             | | 
    | |--------------------------| | 
    | |       UDP TCP ICMP       | | 
    | |--------------------------| | 
    | |     ARP IP ROUTING       | | 
    | |--------------------------| | 
    | |      Ethernet            | | 
    | |--------------------------| | 
    |------------------------------| 
    |            DPDK              | 
    |------------------------------| 

###  How to ANS?
  
Please refer to ["Compile ANS" page](https://github.com/ansyun/dpdk-ans/wiki/Compile-ANS)

###  How to use ANS?
  
Please refer to ["Use ANS" page](https://github.com/ansyun/dpdk-ans/wiki/Use-ANS)

###  How to configure IP and routing by API?
  
Please refer to ["Configure IP and routing by API" page](https://github.com/ansyun/dpdk-ans/wiki/Configure-iproute-by-API)

###  How to configure IP and routing by commands?
  Please refer to ["Configure IP and routing by commands" page](https://github.com/ansyun/dpdk-ans/wiki/Configure-iproute-by-commands)

###  How to establish UDP socket with epoll?
  Please refer to ["UDP socket" page](https://github.com/ansyun/dpdk-ans/wiki/UDP-socket)

###  How to establish TCP socket with epoll?
  Please refer to ["TCP socket" page](https://github.com/ansyun/dpdk-ans/wiki/TCP-socket)

###  Demo
  * [IP forwarding Demo](https://github.com/ansyun/dpdk-ans/wiki/Demo::IP-forwarding)
  * [UDP socket Demo](https://github.com/ansyun/dpdk-ans/wiki/Demo::UDP-socket)