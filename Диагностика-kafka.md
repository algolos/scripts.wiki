Причины:
1. Zookeeper
2. DNS
3. Сеть
Решение
Zookeeper
1. По очереди перезапустить zookeeper на каждом узле дожидаясь, поднятие перехода пода в состояние ready.

DNS
1. Получить ip адреса подов zookeeper
```
sudo kubectl get po -n default -o wide | grep "zookeeper"
```
2. Запустить под diagnostic-terminal с утилитами диагностики и проверить прямой и обратный ресолв подов zookeeper
```
sudo kubectl run -it --rm diagnostic-terminal -n default --image=<ip nexus>:5000/diagnostic-terminal:0.0.1 -- /usr/bin/bash

nslookup default-kafka-cluster-zookeeper-0.default-kafka-cluster-zookeeper-nodes.default.svc
nslookup default-kafka-cluster-zookeeper-1.default-kafka-cluster-zookeeper-nodes.default.svc
nslookup default-kafka-cluster-zookeeper-2.default-kafka-cluster-zookeeper-nodes.default.svc

# использовать ip адреса с шага 1
nslookup 10.244.1.28 
nslookup 10.244.2.28
nslookup 10.244.3.28
```
3. В случае проблем на 2 шаге проверить логи coredns сервиса в kube-system namespace на наличие ошибок
```
sudo kubectl logs --timestamps=true -f -n kube-system -l k8s-app=kube-dns
```
1. Проверить верно ли настроены файлы /etc/resolv.conf на каждом узле.
2. Выполнить перезапуск coredns
```
sudo kubectl rollout restart deploy -n kube-system coredns
```


Сеть
 1. Получить ip адреса подов zookeeper
```
sudo kubectl get po -n default -o wide | grep "zookeeper"
```
2. Запустить под diagnostic-terminal с утилитами диагностики и проверить доступность портов для подов zookeeper
```
sudo kubectl run -it --rm diagnostic-terminal -n default--image=<ip nexus>:5000/diagnostic-terminal:0.0.1 -- /usr/bin/bash

# использовать ip адреса с шага 1
nmap 10.244.1.28 -p 2181,3888 
nmap 10.244.2.28 -p 2181,3888 
nmap 10.244.3.28 -p 2181,3888 
```
3. Проверить логи подов weave или другого cni плагина на наличие ошибок

4. При наличии ошибок Выполнить перезапуск сетевого плагина
```
sudo kubectl rollout restart ds -n kube-system weave-net

```
1. Выполнить проверку на доступность udp и tcp портов  cni plugin-а для каждого узла кластера (описание портов для каждой версии описано в документации).
```
sudo nerdctl run -it  --rm --net host --entrypoint=/usr/bin/bash <ip nexus>:5000/diagnostic-terminal:0.0.1
# проверка tcp порта
nmap <ip адрес узла кластера> -p 6783
# проверка udp порта
nmap <ip адрес узла кластера> -sU -p 8472
```