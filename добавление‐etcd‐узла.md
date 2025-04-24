на первой ноде выполянем 

kubectl get pods -n kube-system   - узнаем название нашего etcd пода  (в моем случае etcd-u48sb251)


команда для просмотра всех участников нашего etcd

crictl exec -it fee5e0fc5618f etcdctl --endpoints=https://127.0.0.1:2379 member list --cacert=/etc/kubernetes/pki/etcd/ca.crt --cert=/etc/kubernetes/pki/etcd/server.crt --key=/etc/kubernetes/pki/etcd/server.key
  
команда по добавлению etcd нужного узла   member add u48sb252 --peer-urls=https://10.116.48.252:2380  мой узел называется u42sb252 и его endpoint https:// айпи адрес и порт, посмотреть который можно в /etc/kubernetes/manifests/etcd.yaml на любом узле на строке начинающейся на --initial-cluster
kubectl exec -n kube-system -it etcd-u48sb251 -- etcdctl \
  --endpoints=https://127.0.0.1:2379 \
  --cacert=/etc/kubernetes/pki/etcd/ca.crt \
  --cert=/etc/kubernetes/pki/etcd/server.crt \
  --key=/etc/kubernetes/pki/etcd/server.key \
  member add u48sb252 --peer-urls=https://192.168.48.252:2380
  
  важно! 
  после добавления etcd 
  скопировать строчку в кавычках
  ETCD_INITIAL_CLUSTER="u48sb251=https://192.168.48.251:2380,u48sb252=https://192.168.48.252:2380,u48sb253=https://192.168.48.253:2380"
  и ее значение прописать на добавляемом узле в /etc/kubernetes/manifests/etcd.yaml
  
чистим вольюм старых записей  
rm -rf /var/lib/etcd/*
перезапускаем кублет
systemctl restart kubelet
и после этого можем проверить, работает ли контейнер etcd на добавленном узле через crictl ps
и командой для просмотра всех участников на первой ноде

будет вывод вроде такого:

170f497ad4f9e051, started, u48sb251, https://192.168.48.251:2380, https://192.168.48.251:2379, false
6e39cd4bc2c859d8, started, u48sb252, https://192.168.48.252:2380, https://192.168.48.252:2379, false
74016601c4ca4e6f, started, u48sb253, https://192.168.48.253:2380, https://192.168.48.253:2379, false

это мы добавляем присоединенной ноде лейбл контролплейна
kubectl label node u192sb252 node-role.kubernetes.io/control-plane=  

так же зайти в /etc/kubernetes/manifests/etcd.yaml на других нодах, кроме первой
и дописать добавленный узел u192sb252=https://192.168.48.252:2380 в строку обо всех нодах кластера
    - --initial-cluster=u192sb251=https://192.168.48.251:2380,u192sb252=https://192.168.48.252:2380,u192sb253=https://192.168.48.253:2380