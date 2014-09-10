###  1. Init NETDP TCP/IP stack

After init EAL, shall add below code to init NETDP tcp/ip stack and register a hook for NETDP to malloc rte_mbuf, a hook for NETDP to send packets to port queue.
    Example code as below:

    //Include head file
    #include "netdp_init.h"

    /* init RTE timer library, NETDP need to use timer, so master shall init timer */
    rte_timer_subsystem_init();

    //Init ethernet table, IP address table, routing table, and a ARP table.
    netdp_init();
    //Register a function for NETDP to malloc rte_mbuf from mbuf pool.
    //Register a function for NETDP to send packet to port queue.
    netdp_register(send_single_packet,  alloc_mbuf);

    // example for malloc a rte_mbuf from mbuf pool
    void alloc_mbuf(uint8_t lcore_id, struct rte_mbuf **m)
    {
        int socketid = 0;
        if (numa_on)
           socketid = rte_lcore_to_socket_id(lcore_id);
        else 
           socketid = 0;
        // Allocate a work queue entry
        if(NULL == pktmbuf_pool[socketid] )
        { 
           printf("alloc_mbuf: Pool is null  %d \r\n", socketid);
           *m = NULL;
	   return;
        }
        *m = rte_pktmbuf_alloc(pktmbuf_pool[socketid]);
        return ;
    }
    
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
### 2. Init NETDP ring

Shall add below code to init NETDP ring. NETDP ring is used to receive/send config message from NETDPCMD

```
#include "netdp_ring.h"
netdp_ring_init();
```
### 3. Create ether interface in NETDP
When init port in your APP, shall create corresponding ether interface in NETDP based on the port. Please refer to below code.
```
/* initialize all ports */
for (portid = 0; portid < nb_ports; portid++)
{
	nb_rx_queue = get_port_n_rx_queues(portid);
	n_tx_queue = nb_lcores;
	if (n_tx_queue > MAX_TX_QUEUE_PER_PORT)
		n_tx_queue = MAX_TX_QUEUE_PER_PORT;
	ret = rte_eth_dev_configure(portid, nb_rx_queue,(uint16_t)n_tx_queue, &port_conf);
	if (ret < 0)
	   rte_exit(EXIT_FAILURE, "Cannot configure device: err=%d, port=%d\n",ret, portid);
	rte_eth_macaddr_get(portid, &ports_eth_addr[portid]);
	.
	.
	.
	 /* add by netdp_team ---start */
	uint8_t ifname[16];
	snprintf(ifname, sizeof(ifname), "eth%d", portid);  
	netdp_intf_add(portid,  ifname, &ports_eth_addr[portid]);
	/* add by netdp_team ---end */
	
}

```
### 4. Call NETDP API to handle ring message
Shall call netdp_ring_handle() API to receive message from ring, and then handle it.
```
while (1) {
      cur_tsc = rte_rdtsc();
      /* add by netdp_team ---start */
      netdp_ring_handle();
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

