###  1. Init NETDP TCP/IP stack

After init EAL, shall add below code to init NETDP tcp/ip stack and register a hook for NETDP to malloc rte_mbuf, a hook for NETDP to send packets to ethernet queue.
    Example code as below:

    //Include head file
    #include "netdp_init.h"

    //Init ethernet table, IP address table and routing table.
    netdp_init();
    //Register a function for NETDP to malloc rte_mbuf from mbuf pool.
    //Register a function for NETDP to send packet to ether queue.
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
           printf("arprequest: pool is null  %d \r\n", socketid);
           *m = NULL;
	   return;
        }
        *m = rte_pktmbuf_alloc(pktmbuf_pool[socketid]);
        return ;
    }
    
    // example for sending packet to ether queue. 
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
