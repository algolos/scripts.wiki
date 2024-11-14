# Unusal method to get files from host
```bash
python3 -m http.server 6443
```
#Interfaces
### Add and delete virtual ip to exist interface eth0
```bash
ip add r 10.116.48.200/24 dev eth0

ip addr del 10.116.48.200/24 dev eth0
```
### Create namespace linked to root namespace via bridge
```bash
# Включите IP-форвардинг
sysctl -w net.ipv4.ip_forward=1
# Создание сетевого пространства имен
ip netns add net1
# Создание пары виртуальных интерфейсов
ip link add veth0 type veth peer name veth1
# Привязка интерфейса к пространству имен
ip link set veth1 netns net1
# Включение и настройка интерфейса в пространстве имен net1
ip netns exec net1 ip addr add 192.168.2.101/24 dev veth1
ip netns exec net1 ip link set dev veth1 up
# Включение интерфейса
ip link set dev veth0 up
# Создание и включение интерфейса типа bridge
ip link add br0 type bridge
ip link set dev br0 up
# Подключение к br0 интерфейса root и 
ip link set enp0s25 master br0
ip link set veth0 master br0
# Добавление ip адреса для br0
ip addr add 192.168.2.1/24 dev br0

# Пинг из пространства имен net1 в основное пространство имен
sudo ip netns exec net1 ping 192.168.2.1

# Пинг из основного пространства имен в net1
ping 192.168.2.101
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
# Openssl
### Check open ports
```bash
openssl s_client -connect 10.116.48.2:443
```
# ssh
### Create ssh tunnel
```bash
ssh -L 51821:172.17.0.2:51821 -N -f root@89.120.77.120
```
### Copy public key from windows to linux
```sh
type $HOME\.ssh\id_rsa.pub | ssh user@host "mkdir -p .ssh && tee .ssh/authorized_keys"
```