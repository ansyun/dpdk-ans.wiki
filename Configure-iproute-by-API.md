### 1. Configure ether interface and IP address

Your app can add multi ethernet interface based on your ethernet port and also configure IP address on them.

Example code as below:
```
   //Include head file
   #include "netdp_enet_config.h"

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
```
### 2. Configure routing
Your app can add static route in netdp tcp/ip stack.

   Example code as below:
```
   //Include head file
   #include "netdp_ip_config.h"

   //Add static route: To network 3.3.3.0/24 via 2.2.2.3.
   netdp_ip_add_route(0x00030303, 1, 0x03020202, 0x00ffffff, NETDP_IP_RTF_GATEWAY);

   //Show all static route.
   netdp_ip_route_show_all();

   //Delete static route: network 3.3.3.0/24.
   netdp_ip_del_route(0x00030303, 0x00ffffff, NETDP_IP_RTF_GATEWAY)
```


