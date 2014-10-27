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
* Add IP address 2.2.2.20/24 on eth1 interface on VM2.
* When netdptest startup, eth3 interface is added in NETDP IP stack. Refer to [user NETDP in APP] (https://github.com/dpdk-net/netdp/wiki/Use-NETDP-in-your-APP)
* Configure IP address 2.2.2.2/24 on eth3. Refer to [configure iproute by commands](https://github.com/dpdk-net/netdp/wiki/Configure-iproute-by-commands)

### 2. Startup DPDK application--netdptest
```
$ sudo ./netdptest -c 0x1 -n 1 -- -p 0x1 --config="(0,0,0)"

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
```
### 3. Test case 1 --Normal traffic forwarding
* ping 2.2.2.2 from VM2
```
$ ping 2.2.2.2
PING 2.2.2.2 (2.2.2.2) 56(84) bytes of data.
64 bytes from 2.2.2.2: icmp_req=1 ttl=64 time=2.04 ms
64 bytes from 2.2.2.2: icmp_req=2 ttl=64 time=2.70 ms
64 bytes from 2.2.2.2: icmp_req=3 ttl=64 time=2.56 ms
64 bytes from 2.2.2.2: icmp_req=4 ttl=64 time=2.58 ms
```
* tcpdump icmp packets on VM2
```
$ sudo tcpdump  -i eth1 -s 0 icmp -nn
tcpdump: verbose output suppressed, use -v or -vv for full protocol decode
listening on eth0, link-type EN10MB (Ethernet), capture size 65535 bytes
05:08:19.879388 IP 2.2.2.20 > 2.2.2.2: ICMP echo request, id 2347, seq 119, length 64
05:08:19.879954 IP 2.2.2.2 > 2.2.2.20: ICMP echo reply, id 2347, seq 119, length 64
05:08:20.881881 IP 2.2.2.20 > 2.2.2.2: ICMP echo request, id 2347, seq 120, length 64
05:08:20.884285 IP 2.2.2.2 > 2.2.2.20: ICMP echo reply, id 2347, seq 120, length 64
05:08:21.884403 IP 2.2.2.20 > 2.2.2.2: ICMP echo request, id 2347, seq 121, length 64
05:08:21.886879 IP 2.2.2.2 > 2.2.2.20: ICMP echo reply, id 2347, seq 121, length 64
```
### 4. Test case 2 --IP fragment and IP reassemble
```
$ ping 2.2.2.2 -s 5500
PING 2.2.2.2 (2.2.2.2) 5500(5528) bytes of data.
5508 bytes from 2.2.2.2: icmp_req=1 ttl=64 time=0.877 ms
5508 bytes from 2.2.2.2: icmp_req=2 ttl=64 time=2.07 ms
5508 bytes from 2.2.2.2: icmp_req=3 ttl=64 time=2.83 ms
5508 bytes from 2.2.2.2: icmp_req=4 ttl=64 time=2.67 ms
5508 bytes from 2.2.2.2: icmp_req=5 ttl=64 time=2.63 ms
5508 bytes from 2.2.2.2: icmp_req=6 ttl=64 time=2.58 ms
5508 bytes from 2.2.2.2: icmp_req=7 ttl=64 time=2.76 ms
5508 bytes from 2.2.2.2: icmp_req=8 ttl=64 time=2.65 ms
5508 bytes from 2.2.2.2: icmp_req=9 ttl=64 time=2.62 ms
5508 bytes from 2.2.2.2: icmp_req=10 ttl=64 time=2.63 ms
5508 bytes from 2.2.2.2: icmp_req=11 ttl=64 time=28.9 ms
5508 bytes from 2.2.2.2: icmp_req=12 ttl=64 time=0.701 ms

$ sudo tcpdump  -i eth0 -s 0 -nn icmp
tcpdump: verbose output suppressed, use -v or -vv for full protocol decode
listening on eth0, link-type EN10MB (Ethernet), capture size 65535 bytes
05:38:59.183791 IP 2.2.2.33 > 2.2.2.2: ICMP echo request, id 13207, seq 248, length 1480
05:38:59.183859 IP 2.2.2.33 > 2.2.2.2: icmp
05:38:59.183884 IP 2.2.2.33 > 2.2.2.2: icmp
05:38:59.183907 IP 2.2.2.33 > 2.2.2.2: icmp
05:38:59.185239 IP 2.2.2.2 > 2.2.2.33: ICMP echo reply, id 13207, seq 248, length 1480
05:38:59.185253 IP 2.2.2.2 > 2.2.2.33: icmp
05:38:59.185255 IP 2.2.2.2 > 2.2.2.33: icmp
05:38:59.185257 IP 2.2.2.2 > 2.2.2.33: icmp
05:39:00.186303 IP 2.2.2.33 > 2.2.2.2: ICMP echo request, id 13207, seq 249, length 1480
05:39:00.186375 IP 2.2.2.33 > 2.2.2.2: icmp
05:39:00.186401 IP 2.2.2.33 > 2.2.2.2: icmp
05:39:00.186425 IP 2.2.2.33 > 2.2.2.2: icmp
05:39:00.186544 IP 2.2.2.2 > 2.2.2.33: ICMP echo reply, id 13207, seq 249, length 1480
05:39:00.186553 IP 2.2.2.2 > 2.2.2.33: icmp
05:39:00.186555 IP 2.2.2.2 > 2.2.2.33: icmp
05:39:00.186556 IP 2.2.2.2 > 2.2.2.33: icmp

```
