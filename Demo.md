### 1.Test ENV

    |----------|                |----------|   
    |          |                |          |   
    |netdptest |                |          |   
    |          |                |          |   
    |   VM1    |                |   VM2    |   
    | (ubuntu) |                | (ubuntu) |   
    |          |                |          |   
    |          |                |          |   
    |eth0  eth1|                |eth0  eth1|   
    |----------|                |----------|   
       |    |                     |     |      
    |--------------------------------------|   
    |                                      |   
    |            Host:window7              |   
    |                                      |   
    |--------------------------------------|   

* Run two VM on window7 PC by VMware player.
* Run DPDK application program(tst_netdp) on VM1. Bind eth1 device to IGB UIO module.
* Add IP address 2.2.2.20/24 on eth1 interface on VM2.
* Add eth3 interface in DPDK NETDP IP stack, and add IP address 2.2.2.2/24 on eth3 in NETDP IP stack interface by tst_netdp.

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
EAL: Virtual area found at 0x7f44cd000000 (size = 0x800000)
EAL: Ask a virtual area of 0x200000 bytes
EAL: Virtual area found at 0x7f44ccc00000 (size = 0x200000)
EAL: Ask a virtual area of 0x10800000 bytes
EAL: Virtual area found at 0x7f44bc200000 (size = 0x10800000)
EAL: Ask a virtual area of 0x200000 bytes
EAL: Virtual area found at 0x7f44bbe00000 (size = 0x200000)
EAL: Ask a virtual area of 0x1c00000 bytes
EAL: Virtual area found at 0x7f44ba000000 (size = 0x1c00000)
EAL: Ask a virtual area of 0x400000 bytes
EAL: Virtual area found at 0x7f44b9a00000 (size = 0x400000)
EAL: Ask a virtual area of 0x3400000 bytes
EAL: Virtual area found at 0x7f44b6400000 (size = 0x3400000)
EAL: Ask a virtual area of 0x400000 bytes
EAL: Virtual area found at 0x7f44b5e00000 (size = 0x400000)
EAL: Ask a virtual area of 0x800000 bytes
EAL: Virtual area found at 0x7f44b5400000 (size = 0x800000)
EAL: Ask a virtual area of 0x1e00000 bytes
EAL: Virtual area found at 0x7f44b3400000 (size = 0x1e00000)
EAL: Ask a virtual area of 0x4400000 bytes
EAL: Virtual area found at 0x7f44aee00000 (size = 0x4400000)
EAL: Ask a virtual area of 0x1e00000 bytes
EAL: Virtual area found at 0x7f44ace00000 (size = 0x1e00000)
EAL: Ask a virtual area of 0x200000 bytes
EAL: Virtual area found at 0x7f44aca00000 (size = 0x200000)
EAL: Ask a virtual area of 0x800000 bytes
EAL: Virtual area found at 0x7f44ac000000 (size = 0x800000)
EAL: Ask a virtual area of 0x200000 bytes
EAL: Virtual area found at 0x7f44abc00000 (size = 0x200000)
EAL: Ask a virtual area of 0x200000 bytes
EAL: Virtual area found at 0x7f44ab800000 (size = 0x200000)
EAL: Ask a virtual area of 0x400000 bytes
EAL: Virtual area found at 0x7f44ab200000 (size = 0x400000)
EAL: Ask a virtual area of 0x400000 bytes
EAL: Virtual area found at 0x7f44aac00000 (size = 0x400000)
EAL: Ask a virtual area of 0x400000 bytes
EAL: Virtual area found at 0x7f44aa600000 (size = 0x400000)
EAL: Ask a virtual area of 0x400000 bytes
EAL: Virtual area found at 0x7f44aa000000 (size = 0x400000)
EAL: Ask a virtual area of 0x200000 bytes
EAL: Virtual area found at 0x7f44a9c00000 (size = 0x200000)
EAL: Ask a virtual area of 0x400000 bytes
EAL: Virtual area found at 0x7f44a9600000 (size = 0x400000)
EAL: Ask a virtual area of 0x1200000 bytes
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
### 3. Testing
* ping 2.2.2.2 from VM2
```
$ ping 2.2.2.2
PING 2.2.2.2 (2.2.2.2) 56(84) bytes of data.
64 bytes from 2.2.2.2: icmp_req=1 ttl=64 time=2.04 ms
64 bytes from 2.2.2.2: icmp_req=2 ttl=64 time=2.70 ms
64 bytes from 2.2.2.2: icmp_req=3 ttl=64 time=2.56 ms
64 bytes from 2.2.2.2: icmp_req=4 ttl=64 time=2.58 ms
64 bytes from 2.2.2.2: icmp_req=5 ttl=64 time=2.50 ms
64 bytes from 2.2.2.2: icmp_req=6 ttl=64 time=2.54 ms
64 bytes from 2.2.2.2: icmp_req=7 ttl=64 time=2.62 ms
64 bytes from 2.2.2.2: icmp_req=8 ttl=64 time=2.56 ms
64 bytes from 2.2.2.2: icmp_req=9 ttl=64 time=2.67 ms
64 bytes from 2.2.2.2: icmp_req=10 ttl=64 time=2.66 ms
64 bytes from 2.2.2.2: icmp_req=11 ttl=64 time=0.538 ms
64 bytes from 2.2.2.2: icmp_req=12 ttl=64 time=1.03 ms
64 bytes from 2.2.2.2: icmp_req=13 ttl=64 time=0.357 ms
64 bytes from 2.2.2.2: icmp_req=14 ttl=64 time=0.252 ms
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
05:08:22.886891 IP 2.2.2.20 > 2.2.2.2: ICMP echo request, id 2347, seq 122, length 64
05:08:22.887648 IP 2.2.2.2 > 2.2.2.20: ICMP echo reply, id 2347, seq 122, length 64
05:08:23.889378 IP 2.2.2.20 > 2.2.2.2: ICMP echo request, id 2347, seq 123, length 64
05:08:23.890012 IP 2.2.2.2 > 2.2.2.20: ICMP echo reply, id 2347, seq 123, length 64
05:08:24.889371 IP 2.2.2.20 > 2.2.2.2: ICMP echo request, id 2347, seq 124, length 64
05:08:24.891902 IP 2.2.2.2 > 2.2.2.20: ICMP echo reply, id 2347, seq 124, length 64
05:08:25.891892 IP 2.2.2.20 > 2.2.2.2: ICMP echo request, id 2347, seq 125, length 64
05:08:25.894334 IP 2.2.2.2 > 2.2.2.20: ICMP echo reply, id 2347, seq 125, length 64
05:08:26.894359 IP 2.2.2.20 > 2.2.2.2: ICMP echo request, id 2347, seq 126, length 64
05:08:26.896951 IP 2.2.2.2 > 2.2.2.20: ICMP echo reply, id 2347, seq 126, length 64
```
