Your app can add static route in netdp tcp/ip stack.

    Example code as below:

    //Include head file
    #include "netdp_ip_config.h"

    //Add static route: To network 3.3.3.0/24 via 2.2.2.3.
     netdp_ip_add_route(0x00030303, 1, 0x03020202, 0x00ffffff, NETDP_IP_RTF_GATEWAY);

    //Show all static route.
    netdp_ip_route_show_all();

    //Delete static route: network 3.3.3.0/24.
    netdp_ip_del_route(0x00030303, 0x00ffffff, NETDP_IP_RTF_GATEWAY)
