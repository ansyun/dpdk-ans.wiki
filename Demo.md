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

