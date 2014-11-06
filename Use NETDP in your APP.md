###  1. Init NETDP TCP/IP stack

After init EAL, shall add below code to init NETDP tcp/ip stack and register a hook for NETDP to malloc rte_mbuf, a hook for NETDP to send packets to port queue.
    Example code as below:

    //Include head file
    #include "netdp_init.h"

    /* init RTE timer library, NETDP need to use timer, so master shall init timer */
    rte_timer_subsystem_init();

    /* Init ethernet table, IP address table, routing table, and a ARP table.
     * Set max sock connetion, udp connection, sock application user.
     * Set mbuf pool to netdp.
    */
    init_conf.max_sock_conn = 4096;
    init_conf.max_udp_conn = 2048;
    init_conf.max_sock_app = 10;
    netdp_initialize(odp_user_conf.socket_nb, odp_user_conf.lcore_nb, odp_pktmbuf_pool, &init_conf);

    //Register a function for NETDP to send packet to port queue.
    netdp_register(send_single_packet);

    // example for sending packet to port queue. 
    static inline int send_single_packet(struct rte_mbuf *m, uint8_t port) 
    {
        uint32_t lcore_id;
        uint16_t len;
        struct lcore_conf *qconf;
        lcore_id = rte_lcore_id();
        qconf = &lcore_conf[lcore_id];
        len = qconf->tx_mbufs[port].len;
        conf->tx_mbufs[port].m_table[len] = m;
        len++;

        /* enough pkts to be sent */
        if (unlikely(len == MAX_PKT_BURST)) {
	    send_burst(qconf, MAX_PKT_BURST, port);
	    len = 0;
        }
        qconf->tx_mbufs[port].len = len;
        return 0;
    }
### 2. Register sock application user

Shall add below code to register application user name to netdp. Then this application user could establish socket via netdp.

```
netdp_app_register("dpdk_udp");
```
### 3. Create ether interface in NETDP
When init port in your APP, shall create corresponding ether interface in NETDP based on the port. Please refer to below code.
```
    uint8_t ifname[16];
    int portid;
    struct ether_addr eth_addr;

    for(portid= 0; portid < nb_ports; portid++)
    {
        /* skip ports that are not enabled */
        if ((odp_user_conf.port_mask & (1 << portid)) == 0) 
        {
            printf("\nSkipping disabled port %d\n", portid);
            continue;
        }
    
        memset(ifname, 0, sizeof(ifname));

        sprintf(ifname, "eth%d", portid);

        printf("add %s device\r\n", ifname);
        rte_eth_macaddr_get(portid, &eth_addr);

        netdp_intf_add(portid,  ifname, &eth_addr);

        int ip_addr = 0x02020202;
        ip_addr += portid;

        printf("add IP %x on device %s \n", ip_addr, ifname);
        netdp_intf_add_ipaddr((caddr_t)ifname, ip_addr, 0x00ffffff);  
    }


```
### 4. Call NETDP API to handle message
Shall handle it.
```
while (1) {
      cur_tsc = rte_rdtsc();
      /* add by netdp_team ---start */
      netdp_message_handle(lcore_id);;
      /* add by netdp_team ---end */
      .
      .
      .

```
### 5. Call rte_timer_manage to run timer callback function
Shall call rte_timer_manage() to check if any timer is timeout, and then run callback function. ARP timer callback function shall be run here.
```
while (1) {
	/*
	 * Call the timer handler on each core: as we don't
	 * need a very precise timer, so only call
	 * rte_timer_manage() every ~10ms (at 2Ghz). In a real
	 * application, this will enhance performances as
	 * reading the HPET timer is not efficient.
	 */

	 timer_cur_tsc = rte_rdtsc();
	 timer_diff_tsc = timer_cur_tsc - timer_prev_tsc;
	 if (timer_diff_tsc > TIMER_RESOLUTION_CYCLES) {
	     rte_timer_manage();
	     timer_prev_tsc = timer_cur_tsc;
	}
      .
      .
      .       
```

### 6. Call NETDP API to handle ethernet packets
Shall call netdp_packet_handle() API to handle the packets after receive packets from queue.
```
/* add by netdp_team ---start */
netdp_packet_handle(pkts_burst[j], portid);
/* add by netdp_team ---end */

```

