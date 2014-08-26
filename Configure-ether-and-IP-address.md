Your app can add multi ethernet interface based on your ethernet port and also configure IP address on them.

    Example code as below:

    //Include head file
    #include "netdp_enet_config.h"
    #include "netdp_enet.h"

    //Init ethernet table, IP address table and routing table.
    netdp_init();
    //Register a function for NETDP to malloc rte_mbuf from mbuf pool.
    //Register a function for NETDP to send packet to ether queue.
    netdp_register(send_single_packet,  alloc_mbuf);
