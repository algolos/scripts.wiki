# Unusal method to get files from host
```bash
python3 -m http.server 6443
```

# Add and delete virtual ip to exist interface eth0
```bash
ip add r 10.116.48.200/24 dev eth0

ip addr del 10.116.48.200/24 dev eth0
```
# tcpdump
### Get logs for wireshark
```
sudo tcpdump -i eth0 -s 65535 -w tcpdump-48-2.pcap
```
### Get packages of 2181 and 2888 ports from any interfaces
```
sudo tcpdump -i any port 2181 or -i any port 2888
```
# netstat
### Get info about listening proces and port
```bash
netstat -a
```
# Get default interface
```bash
ip route show to 0.0.0.0/0
```