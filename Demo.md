### Test ENV

    |----------|                |----------|   
    |          |                |          |   
    |tst_netdp |                |          |   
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

### Startup DPDK application--tst_netdp
```
$ sudo ./tstnetdp -c 0x1 -n 1 -- -p 0x1 --config="(0,0,0)"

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
Initializing port 0 ... Creating queues: nb_rxq=1 nb_txq=1...  Address:00:0C:29:17:4D:D8, Allocated mbuf pool on socket 0
LPM: Adding route 0x01010100 / 24 (0)
LPM: Adding route IPV6 / 48 (0)
txq=0,0,0 
add eth3 device
add IP on device
arprequest start 
Initializing rx queues on lcore 0 ... rxq=0,0,0 

**eth3 HWaddr 30:00:0c:29:17:4d**
		**inet addr:2.2.2.2**
**add static route **

Destination		Gateway		Netmask			Flags		Iface
2.2.2.0		*		255.255.255.0		U C 		0
2.2.2.3		*		255.255.255.255		U H L 		0
3.3.3.0		2.2.2.3		255.255.255.0		U G 		0

Checking link statusdone
Port 0 Link Up - speed 1000 Mbps - full-duplex
L3FWD: entering main loop on lcore 0
L3FWD:  -- lcoreid=0 portid=0 rxqueueid=0
```
