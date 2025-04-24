
1. Открыть следующие порты между узлами кластера:  8472 для UDP трафика, 4240 для TCP трафика.

Примечание: Если ранее были открыты порты 6783,6784/UDP и 6783/TCP между узлами, то можно их закрыть.
2. Убедитесь, что nexus работает корректно перейдя на web-интерфейс.
3. Скопируйте и распакуйте архив с cilium на узел с nexus.
```bash
mkdir ~/cilium/
tar -xvf cilium.tar.gz -C ~/cilium/
```
4. Зайдите в скрипт load_images.sh и отредактируйте переменную REPO_URL на ip адрес текущего Nexus репозитория.
5. Запустить скрипт load_images.sh.
```bash
sudo ./load_images.sh
```
7. Скопируйте helm-chart cilium-1.16.4.tgz в папку /opt/efros-do/helm-charts/ на первый узел.
```bash
sudo cp cilium-1.16.4.tgz /opt/efros-do/helm-charts/
```
7. На первом узле выполните команду для удаление flannel CNI:

sudo kubectl delete -n kube-system -f /opt/efros-do/weave.yml

8. На каждом из узлов удалить /etc/cni/net.d/10-weave.conflist файл:
```bash
sudo rm /etc/cni/net.d/10-weave.conflist
```

9. Удалите kube-proxy daemonset
```bash
sudo kubectl delete daemonset -n kube-system kube-proxy
```
10. 7. Удалите weave интерфейс на всех узлах.

sudo ip link set weave down

sudo ip link del weave
11. Проверить права и владельца папки ls -al /opt/cni/ на каждом узле
```bash
 ls -al /opt/cni/
итого 12
drwxr-xr-x 3 root root 4096 янв 14 10:15 .
drwxr-xr-x 8 root root 4096 янв 16 10:16 ..
drwxr-xr-x 2 root root 4096 янв 16 10:38 bin
# Если владелец не root и права отличные от того, что выше, то нужно привести в соотвестветсивие
sudo chown -R root:root /opt/cni/
```
13. На 1 узле выполните команду для установки weave CNI:

```bash
helm install cilium cilium-1.16.4.tgz --namespace kube-system \
--set k8sServiceHost=<ip адрес VIP> \
--set k8sServicePort=<порт VIP> \
--set image.repository="<ip адрес nexus>:<порт nexus>/cilium/cilium" \
--set hubble.relay.image.repository="<ip адрес nexus>:<порт nexus>/cilium/hubble-relay" \
--set hubble.backend.image.repository="<ip адрес nexus>:<порт nexus>/cilium/hubble-ui-backend" \
--set hubble.frontend.image.repository="<ip адрес nexus>:<порт nexus>/cilium/hubble-ui" \
--set envoy.image.repository="<ip адрес nexus>:<порт nexus>/cilium/cilium-envoy" \
--set operator.image.repository="<ip адрес nexus>:<порт nexus>/cilium/operator" \
--set ipam.operator.clusterPoolIPv4PodCIDRList=10.242.0.0/16
```

Для обновления ip адресов сервисов, нужно выполнить следующие действия.
12.  Дождаться пока поднимется cilium
sudo kubectl get po -n kube-system -w

13. Перезапустите core-dns.

sudo kubectl delete pod -n kube-system -l k8s-app=kube-dns

14. Перезапустите pod-ы certmanager командой на первом хосте:

sudo kubectl delete po -n certmanager -l app.kubernetes.io/instance=cert-manager

15. Перезапустите поды edo запустив следующие команды по очереди:

```bash
sudo kubectl get deployments -n edo -o name | xargs -I {} kubectl rollout restart {} -n edo
sudo kubectl get sts -n edo -o name | xargs -I {} kubectl rollout restart {} -n edo
# Последовательно удалить поды zookeeper, kafka и entity-operator, дожидаясь пока поды перейдут в состаяние Running
sudo kubectl delete po -n edo edo-kafka-cluster-zookeeper-0
sudo kubectl delete po -n edo edo-kafka-cluster-zookeeper-1
sudo kubectl delete po -n edo edo-kafka-cluster-zookeeper-2
sudo kubectl delete po -n edo edo-kafka-cluster-kafka-0
sudo kubectl delete po -n edo edo-kafka-cluster-kafka-1
sudo kubectl delete po -n edo edo-kafka-cluster-kafka-2
sudo kubectl delete po -n edo edo-kafka-cluster-entity-operator-<hash пода>
```

16. Проверить работоспособность системы
sudo kubectl get po -n edo