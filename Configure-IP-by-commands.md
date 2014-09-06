### 1. start netdpcmd
netdpcmd shall be run after your APP.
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
### 2. add IP address
```
netdp> ip addr add 3.3.3.3/24 dev eth3
Add IP address successfully
netdp>
```
### 3. delete IP address
```
netdp> ip addr del 3.3.3.3/24 dev eth3
Del IP address successfully
netdp>
```
### 4. show IP address
```
netdp> ip addr show

eth3    HWaddr 00:0c:29:17:4d:d8
        inet addr:6.2.2.2/24
        inet addr:3.2.2.2/24
        inet addr:3.3.3.3/24
netdp>
```
