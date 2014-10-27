### 1.Test ENV

    |----------|                |----------|   
    |          |                |          |   
    |netdptest |                |          |   
    |          |                |          |   
    |   VM1    |                |   VM2    |   
    | (ubuntu) |                | (ubuntu) |   
    |          |                |          |   
    |          |                |          |   
    |eth0  eth3|                |eth0  eth1|   
    |----------|                |----------|   
       |    |                     |     |      
    |--------------------------------------|   
    |                                      |   
    |            Host:window7              |   
    |                                      |   
    |--------------------------------------|   

* Run two VM on window7 PC by VMware player.
* Run DPDK application program(netdptest) on VM1. Bind eth1 device to IGB UIO module.
* Add IP address 2.2.2.5/24 on eth1 interface on VM2.
* When netdptest startup, eth3 interface is added in NETDP IP stack. Refer to [user NETDP in APP] (https://github.com/dpdk-net/netdp/wiki/Use-NETDP-in-your-APP)
* Configure IP address 2.2.2.2/24 on eth3. Refer to [configure iproute by commands](https://github.com/dpdk-net/netdp/wiki/Configure-iproute-by-commands)

### 2. Startup opendp
```
$ sudo ./opendp -c 0x1 -n 1 -- -p 0x1 --config="(0,0,0)"

EAL: Detected lcore 0 as core 0 on socket 0
EAL: Detected lcore 1 as core 0 on socket 0
EAL: Support maximum 64 logical core(s) by configuration.
EAL: Detected 2 lcore(s)
EAL: Setting up memory...
EAL: Ask a virtual area of 0x200000 bytes
EAL: Virtual area found at 0x7f44cda00000 (size = 0x200000)
EAL: Ask a virtual area of 0x800000 bytes
...
EAL: Virtual area found at 0x7f44a8200000 (size = 0x1200000)
EAL: Ask a virtual area of 0x200000 bytes
EAL: Virtual area found at 0x7f44a7e00000 (size = 0x200000)
EAL: Requesting 279 pages of size 2MB from socket 0
EAL: TSC frequency is ~2793692 KHz
EAL: Master core 0 is ready (tid=ce8ce800)
EAL: PCI device 0000:02:01.0 on NUMA socket -1
EAL:   probe driver: 8086:100f rte_em_pmd
EAL:   0000:02:01.0 not managed by UIO driver, skipping
EAL: PCI device 0000:02:06.0 on NUMA socket -1
EAL:   probe driver: 8086:100f rte_em_pmd
EAL:   PCI memory mapped at 0x7f44ce878000
EAL:   PCI memory mapped at 0x7f44ce868000
EAL: PCI device 0000:02:01.0 on NUMA socket -1
EAL:   probe driver: 8086:100f rte_em_pmd
EAL:   0000:02:01.0 not managed by UIO driver, skipping
start to init netdp
register callback
Initializing port 0 ... Creating queues: nb_rxq=1 nb_txq=1...  
Address:00:0C:29:17:4D:D8, Allocated mbuf pool on socket 0
LPM: Adding route 0x01010100 / 24 (0)
LPM: Adding route IPV6 / 48 (0)
txq=0,0,0 
add eth3 device
add IP on device
arprequest start 
Initializing rx queues on lcore 0 ... rxq=0,0,0 

eth3 HWaddr 30:00:0c:29:17:4d
		inet addr:2.2.2.2
add static route

Destination		Gateway		Netmask			Flags		Iface
2.2.2.0		*		255.255.255.0		U C 		0
2.2.2.3		*		255.255.255.255		U H L 		0
3.3.3.0		2.2.2.3		255.255.255.0		U G 		0

Checking link statusdone
Port 0 Link Up - speed 1000 Mbps - full-duplex
L3FWD: entering main loop on lcore 0
L3FWD:  -- lcoreid=0 portid=0 rxqueueid=0   

### 3. Startup opendp application -- dpdk-udp  
```
$ sudo ./build/dpdk_udp
RING: Cannot reserve memory
EAL: Cannot find resource for device
EAL: Cannot find resource for device
socket  value 0x0 , errno 0x0, fd 0
start to bind ip
bind  value 0x0 , errno 0x0,   

### 4. Startup linux udp program -- linux-udp
$ sudo ./build/linux_udp

### 5. log

* linux-udp program receive data from dpdk-udp program, and then print below log.
```
Hello, linux_udp, num:9849 !
Hello, linux_udp, num:9850 !
Hello, linux_udp, num:9851 !
Hello, linux_udp, num:9852 !
Hello, linux_udp, num:9853 !
Hello, linux_udp, num:9854 !
Hello, linux_udp, num:9855 !

* dpdk-udp program receive data from linux-udp program, and then print below log.
```
Recv: Hello, dpdk_udp, num:362 !!
Recv: Hello, dpdk_udp, num:363 !!
Recv: Hello, dpdk_udp, num:364 !!
Recv: Hello, dpdk_udp, num:365 !!
Recv: Hello, dpdk_udp, num:366 !!
Recv: Hello, dpdk_udp, num:367 !!
Recv: Hello, dpdk_udp, num:368 !!
Recv: Hello, dpdk_udp, num:369 !!
Recv: Hello, dpdk_udp, num:370 !!
Recv: Hello, dpdk_udp, num:371 !!

* tcpdump log
```
$ sudo tcpdump  -i any -s 0 -nn udp
tcpdump: verbose output suppressed, use -v or -vv for full protocol decode
listening on any, link-type LINUX_SLL (Linux cooked), capture size 65535 bytes
05:25:04.445744 IP 2.2.2.5.9999 > 2.2.2.2.8888: UDP, length 24
05:25:04.446378 IP 2.2.2.2.8888 > 2.2.2.5.9999: UDP, length 28
05:25:04.451611 IP 2.2.2.5.9999 > 2.2.2.2.8888: UDP, length 24
05:25:04.451820 IP 2.2.2.2.8888 > 2.2.2.5.9999: UDP, length 28
05:25:04.452025 IP 2.2.2.5.9999 > 2.2.2.2.8888: UDP, length 24
05:25:04.452864 IP 2.2.2.2.8888 > 2.2.2.5.9999: UDP, length 28
05:25:04.453050 IP 2.2.2.5.9999 > 2.2.2.2.8888: UDP, length 24
05:25:04.453271 IP 2.2.2.2.8888 > 2.2.2.5.9999: UDP, length 28
05:25:04.453423 IP 2.2.2.5.9999 > 2.2.2.2.8888: UDP, length 24
05:25:04.454058 IP 2.2.2.2.8888 > 2.2.2.5.9999: UDP, length 28
05:25:04.454248 IP 2.2.2.5.9999 > 2.2.2.2.8888: UDP, length 24
05:25:04.454434 IP 2.2.2.2.8888 > 2.2.2.5.9999: UDP, length 28
05:25:04.454600 IP 2.2.2.5.9999 > 2.2.2.2.8888: UDP, length 24
05:25:04.455240 IP 2.2.2.2.8888 > 2.2.2.5.9999: UDP, length 28
05:25:04.455648 IP 2.2.2.5.9999 > 2.2.2.2.8888: UDP, length 24
05:25:04.456010 IP 2.2.2.2.8888 > 2.2.2.5.9999: UDP, length 28
05:25:04.456167 IP 2.2.2.5.9999 > 2.2.2.2.8888: UDP, length 24
05:25:04.456417 IP 2.2.2.2.8888 > 2.2.2.5.9999: UDP, length 28
05:25:04.456567 IP 2.2.2.5.9999 > 2.2.2.2.8888: UDP, length 24
05:25:04.457020 IP 2.2.2.2.8888 > 2.2.2.5.9999: UDP, length 28
05:25:04.457168 IP 2.2.2.5.9999 > 2.2.2.2.8888: UDP, length 25
05:25:04.457392 IP 2.2.2.2.8888 > 2.2.2.5.9999: UDP, length 28
05:25:04.457578 IP 2.2.2.5.9999 > 2.2.2.2.8888: UDP, length 25
05:25:04.458026 IP 2.2.2.2.8888 > 2.2.2.5.9999: UDP, length 28
