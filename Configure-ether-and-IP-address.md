Your app can add multi ethernet interface based on your ethernet port and also configure IP address on them.

    Example code as below:

    //Include head file
    #include "netdp_enet_config.h"
    #include "netdp_enet.h"

    uint8_t *ifname = "eth3";

    //Add a ethernet interface based on portid.
    netdp_enet_add_intf(portid,  ifname, &ports_eth_addr[portid]);

    //Add IP address 2.2.2.2/24 on eth3 interface.
    netdp_enet_intf_add_ipaddr((caddr_t)ifname, 0x02020202, 0x00ffffff);

    // Could use this function to show all ethernet interface and IP address.
    netdp_enet_intf_show();

    //Delete IP address 2.2.2.2/24 on eth3 interface.
    netdp_enet_intf_del_ipaddr((caddr_t)ifname, 0x02020202, 0x00ffffff);

    //Delete a ethernet interface based on portid.
    netdp_enet_del_intf(portid);
