### 1. UDP sockets example
Please refer to below code to establish UDP socket. 

Note:
- Before create socket, shall call netdpsock_init() to init socket lib and register application user to opendp.
One user name is only for one process.
- Function netdpsock_recvfrom() is different from traditional socket recvfrom(). It could receive all sockets packets. If no packets are in socket queues, it is blocking.
- Zero copy packets between opendp and application.

```
int main(void)
{
    int ret;
    int i ;
    int fd, recvfd = 0;
    char send_data[2048];
    struct timeval start, end;
    struct sockaddr_in addr_in;  
    struct sockaddr_in remote_addr;  

    int interval;

    ret = netdpsock_init(NETDP_APP_NAME0);
    if(ret != 0)
        printf("init sock ring failed \n");

    
    fd = netdpsock_socket(AF_INET, SOCK_DGRAM, 0);	
    if(fd < 0)
    {
        printf("create socket failed \n");
        return -1;
    }

    memset(&addr_in, 0, sizeof(addr_in));      
    addr_in.sin_family = AF_INET;  
    addr_in.sin_port   = htons(8888);  
    addr_in.sin_addr.s_addr = htonl(0x02020202); 

    ret =  netdpsock_bind(fd, (struct sockaddr *)&addr_in, sizeof(addr_in) );
    if(ret != 0)
    {
        printf("bind socket failed \n");
        netdpsock_close(fd);
        return -1;
    }

    memset(&remote_addr, 0, sizeof(remote_addr));      
    remote_addr.sin_family = AF_INET;  
    remote_addr.sin_port   = htons(9999);  
    remote_addr.sin_addr.s_addr = htonl(0x02020205); 

    char recv_buf[2038];
    int recv_len; 
    while(i < 100000)
    {

        sprintf(send_data, "Hello, linux_udp, num:%d !", i);

        netdpsock_sendto(fd, send_data, strlen(send_data), 0, &remote_addr,  sizeof(remote_addr));

        recv_len = netdpsock_recvfrom(&recvfd, recv_buf, 2048, 0, NULL, NULL);

        printf("Recv: %s \n", recv_buf);
        
        i++;
    }

    netdpsock_close(fd);
    return 0;
}
```

