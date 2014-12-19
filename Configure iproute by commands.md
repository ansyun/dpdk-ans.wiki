### 1. Start netdpcmd
netdpcmd shall be run after opendp startup. If opendp is restarted, netdpcmd shall be restarted too.
```
netdp_cmd$ sudo ./build/netdpcmd
netdp> help
ip addr add IFADDR dev STRING
ip addr del IFADDR dev STRING
ip addr show
ip route add DESTIP via NEXTHOP
ip route del DESTIP
ip route show
help
quit
netdp>
```
### 2. Add IP address
```
netdp> ip addr add 3.3.3.3/24 dev eth3
Add IP address successfully
netdp>
```
### 3. Delete IP address
```
netdp> ip addr del 3.3.3.3/24 dev eth3
Del IP address successfully
netdp>
```
### 4. Show IP address
```
netdp> ip addr show

eth3    HWaddr 00:0c:29:17:4d:d8
        inet addr:6.2.2.2/24
        inet addr:3.2.2.2/24
        inet addr:3.3.3.3/24
netdp>
```
### 5. Add routing 
```
netdp> ip route add 7.7.7.0/24 via 3.3.3.33
Add routing successfully
netdp>
```
### 6. Delete routing 
```
netdp> ip route del 7.7.7.0/24
Del routing successfully
netdp>
```
### 7. Show routing 
```
netdp> ip route show

NETDP IP routing table
Destination      Gateway          Netmask          Flags   Iface
3.2.2.0          *                255.255.255.0    U C     eth3
3.3.3.0          *                255.255.255.0    U C     eth3
3.3.3.33         *                255.255.255.255  U H L   eth3
6.2.2.0          *                255.255.255.0    U C     eth3
7.7.7.0          3.3.3.33         255.255.255.0    U G     eth3
netdp>
```
### 7. Show ARP
```
netdp> ip arp show

NETDP ARP table
Address          HWtype    HWaddress           Iface
2.2.2.7          ether     00:0C:29:17:4D:CE   eth3
3.2.2.7          ether     00:0C:29:17:4D:CE   eth3
netdp>
```