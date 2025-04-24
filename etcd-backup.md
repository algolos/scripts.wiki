
Все приведенные ниже команды выполняются от имени администратора
**Подготовка узлов**
1. Скопируйте и распакуйте архив etcd-v3.5.17-linux-amd64.tar.gz на все master-узлы, где размещен etcd.
```bash
# команда для определения узлов с etcd (master-узлов)
kubectl get po -n kube-system -l component=etcd -o wide
# распаковать архив
tar -xvf etcd-v3.5.17-linux-amd64.tar.gz
```
2. Скопируйте etcdctl и etcdutl в /usr/bin/ на всех master узлах.
```bash
cd ./etcd-v3.5.17-linux-amd64
mv etcd* /usr/bin/
```

**Снятие backup**
1. Сделать backup etcd следующей командой на любом из master-узлов.
```
etcdctl \
  --cert=/etc/kubernetes/pki/etcd/server.crt \
  --key=/etc/kubernetes/pki/etcd/server.key \
  --cacert=/etc/kubernetes/pki/etcd/ca.crt \
  --endpoints=https://127.0.0.1:2379  snapshot save etcd_backup.db
```


**Восстановление**
1. Переместить файл etcd_backup.db на каждый узел.
2. Проверить на каждом узле параметр --initial-cluster в файле  /etc/kubernetes/manifests/etcd.yaml. Он должен содержать описание данные всех узлов etcd. Если не все узлы кластера указаны, то нужно дополнить недостающие.
```
--initial-cluster={ HOSTNAME 1 мастера }=https://{ ip address 1 мастера }:2380{ HOSTNAME 2 мастера }=https://{ ip address 2 мастера }:2380,{ HOSTNAME 3 мастера }=https://{ ip address 3 мастера }:2380 
```
Пример:
```bash
apiVersion: v1
kind: Pod
metadata:
  annotations:
    kubeadm.kubernetes.io/etcd.advertise-client-urls: https://10.116.48.21:2379
  creationTimestamp: null
  labels:
    component: etcd
    tier: control-plane
  name: etcd
  namespace: kube-system
spec:
  containers:
  - command:
    - etcd
    - --advertise-client-urls=https://10.116.48.21:2379
    - --auto-compaction-mode=revision
    - --auto-compaction-retention=10m
    - --cert-file=/etc/kubernetes/pki/etcd/server.crt
    - --client-cert-auth=true
    - --data-dir=/var/lib/etcd
    - --election-timeout=2000
    - --experimental-initial-corrupt-check=true
    - --experimental-watch-progress-notify-interval=5s
    - --heartbeat-interval=250
    - --initial-advertise-peer-urls=https://10.116.48.21:2380
    - --initial-cluster=edo-cluster-astra-1=https://10.116.48.21:2380,edo-cluster-astra-2=https://10.116.48.22:2380,edo-cluster-astra-3=https://10.116.48.23:2380
    - --key-file=/etc/kubernetes/pki/etcd/server.key
    ...
```
3. Убедиться, что поды kube-controller-manager, kube-scheduler, etcd, kube-proxy и kube-apiserver находятся в состоянии Running
Примечание. Возможна кратковременная недоступность кластера.
```bash
kubectl get po -n kube-system -l 'component in (kube-controller-manager,kube-scheduler,etcd,kube-apiserver)' -w
kubectl get po -n kube-system -l k8s-app=kube-proxy -w
```
4. Удалить папку с содержимым etcd на каждом master узле командой
```bash
rm -rf /var/lib/etcd
```

5. Выполняем команду для отката из backup на каждом узле с etcd. Восстановление может занят какое-то время. 
```
ETCDCTL_API=3 etcdutl snapshot restore etcd_backup.db \
--name { HOSTNAME текущего узла } \
--data-dir /var/lib/etcd \
--initial-advertise-peer-urls  https://{ ip address текущего узла }:2380 \
--initial-cluster-token { HOSTNAME 1 мастера } \
--initial-cluster { HOSTNAME 1 мастера }=https://{ ip address 1 мастера }:2380,{ HOSTNAME 2 мастера }=https://{ ip address 2 мастера }:2380,{ HOSTNAME 3 мастера }=https://{ ip address 3 мастера }:2380 
```

Примечание. При выполнении данной команды возможна ошибка:
"Error: data-dir "/var/lib/etcd" not empty or could not be read"
При ее возникновении выполните повторное удаление папки etcd из 4 шага.

Пример:

```bash
# Команда для матер 1
ETCDCTL_API=3 etcdutl snapshot restore etcd_backup.db \
--name edo-cluster-astra-1 \
--data-dir /var/lib/etcd \
--initial-advertise-peer-urls https://10.116.48.21:2380 \
--initial-cluster-token edo-cluster-astra-1 \
--initial-cluster edo-cluster-astra-1=https://10.116.48.21:2380,edo-cluster-astra-2=https://10.116.48.22:2380,edo-cluster-astra-3=https://10.116.48.23:2380 
# Команда для матер 2
ETCDCTL_API=3 etcdutl snapshot restore etcd_backup.db \
--name edo-cluster-astra-2 \
--data-dir /var/lib/etcd \
--initial-advertise-peer-urls https://10.116.48.22:2380 \
--initial-cluster-token edo-cluster-astra-1 \
--initial-cluster edo-cluster-astra-1=https://10.116.48.21:2380,edo-cluster-astra-2=https://10.116.48.22:2380,edo-cluster-astra-3=https://10.116.48.23:2380 
# Команда для матер 3
ETCDCTL_API=3 etcdutl snapshot restore etcd_backup.db \
--name edo-cluster-astra-3 \
--data-dir /var/lib/etcd \
--initial-advertise-peer-urls https://10.116.48.23:2380 \
--initial-cluster-token edo-cluster-astra-1 \
--initial-cluster edo-cluster-astra-1=https://10.116.48.21:2380,edo-cluster-astra-2=https://10.116.48.22:2380,edo-cluster-astra-3=https://10.116.48.23:2380 
```

6. Проверить, что etcd работает корректно, ответ должен содержать все узлы с etcd.
Примечание. Возможна кратковременная недоступность кластера.
```bash
kubectl -n kube-system exec -it etcd-{ HOSTNAME текущего узла } -- etcdctl \
  --cert=/etc/kubernetes/pki/etcd/server.crt \
  --key=/etc/kubernetes/pki/etcd/server.key \
  --cacert=/etc/kubernetes/pki/etcd/ca.crt \
  endpoint status --cluster -w table
```

Пример
```bash
kubectl -n kube-system exec -it etcd-edo-cluster-astra-1 -- etcdctl \
  --cert=/etc/kubernetes/pki/etcd/server.crt \
  --key=/etc/kubernetes/pki/etcd/server.key \
  --cacert=/etc/kubernetes/pki/etcd/ca.crt \
  endpoint status --cluster -w table
```
7. Выполнить restart kubelet на всех master-узлах
```bash
systemctl restart kubelet
```
8. Выполнить рестарт kube-scheduler на каждом узле под очереди. Не запускать рестарт пода на следующем узле, пока под kube-scheduler не вернется в состояние Running.
```bash
# Удаление пода на узле
crictl rmp -f $(crictl ps -a | grep "kube-scheduler"|  awk '{print $9}')
# Проверка состояния пода
kubectl get po -n kube-system -l component=kube-scheduler -w
```
Примечание. Возможны следующие ошибки при выполнении команд удаления, они допустимы.
'removing the pod sandbox "dc2d67b2df585": rpc error: code = Unknown desc = failed to remove container "5f7207fd0f61899058072f2914e31081b4a475355fb2c6f32f04014bac01ecad": failed to set removing state for container "5f7207fd0f61899058072f2914e31081b4a475355fb2c6f32f04014bac01ecad": container is already in removing state'

'removing the pod sandbox "dc2d67b2df585": rpc error: code = Unknown desc = failed to remove container "5f7207fd0f61899058072f2914e31081b4a475355fb2c6f32f04014bac01ecad": failed to set removing state for container "5f7207fd0f61899058072f2914e31081b4a475355fb2c6f32f04014bac01ecad": container is already in removing state'

'getting sandbox status of pod "6": rpc error: code = Unknown desc = an error occurred when try to find sandbox: Multiple IDs found with provided prefix: 6'

Так же допустимы ошибки при проверке состояние пода.
STATUS                               REASON    MESSAGE
Failure                              Expired   too old resource version: 38156 (38423)

9. Выполнить рестарт kube-apiserver на каждом узле под очереди. Не запускать рестарт пода на следующем узле, пока под kube-apiserver не вернется в состояние Running.
```bash
# Удаление пода на узле
crictl rmp -f $(crictl ps -a | grep "kube-apiserver"|  awk '{print $9}')
# Проверка состояния пода
kubectl get po -n kube-system -l component=kube-apiserver -w
```
10. Выполнить рестарт kube-controller-manager на каждом узле под очереди. Не запускать рестарт пода на следующем узле, пока под kube-controller-manager не вернется в состояние Running.
```bash
# Удаление пода на узле
crictl rmp -f $(crictl ps -a | grep "kube-controller-manager"|  awk '{print $9}')
# Проверка состояния пода
kubectl get po -n kube-system -l component=kube-controller-manager -w
```
11. Выполнить рестарт kube-proxy на каждом узле под очереди. Не запускать рестарт пода на следующем узле, пока под kube-proxy не вернется в состояние Running.
```bash
# Удаление пода на узле
crictl rmp -f $(crictl ps -a | grep "kube-proxy"|  awk '{print $9}')
# Проверка состояния пода
kubectl get po -n kube-system -l k8s-app=kube-proxy -w
```
12. Проверить работоспособность комплекса