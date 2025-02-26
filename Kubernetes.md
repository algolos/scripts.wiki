### Open bash in pod
```bash
sudo kubectl exec -it edo-radius-58cfb45bd6-vj6hh -n edo -- /bin/bash
```
### Run diagnostic network pod 
```bash
sudo kubectl run -it --image=jrecord/nettools nettools --restart=Never --namespace=edo
```

### Rolling restart pods
```bash
sudo kubectl rollout restart -n edo deployment/edo-radius
```

### Scale deployment
```bash
sudo kubectl scale --current-replicas=2 --replicas=3 -n edo deployment/mysql
```
### Get service logs
```bash
sudo kubectl logs -n edo -l app=edo-flow-service
```
### Port-forward
```bash
sudo kubectl port-forward --address localhost,10.19.21.23 -n edo service/efros-posgresqlbit-pgpool 5432:5432
```
### Create secret from files in current dir
```bash
kubectl create secret tls domain-tls -n edo --certificate-authority=./ca.crt \ 
                                                --cert=./tls.crt \
                                                --key=./tls.key
```
### Helm get custom values
```bash
sudo helm -n edo get values efros
```

### Helm upgrade
```bash
$POSTGRES_PASSWORD=$(kubectl get secret --namespace edo efros-posgresqlbit-postgresql -o jsonpath="{.data.password}")
$REPMNGR_PASSWORD=$(kubectl get secret --namespace edo efros-posgresqlbit-postgresql -o jsonpath="{.data.repmgr-password}")
helm upgrade efros C:\Git\edo-helm-chart --namespace edo --kubeconfig=C:\Users\rozdobara-e\.kube\config \
 --set posgresqlbit.postgresql.password=$POSTGRES_PASSWORD \
 --set posgresqlbit.postgresql.repmgrPassword=$REPMNGR_PASSWORD
```
### Get special pod by labels
```bash
kubectl get po -n kube-system -L 'component in (kube-controller-manager,kube-scheduler,etcd,kube-apiserver)' - L k8s-app=kube-proxy -w
```
### Get data from etcd
```bash
etcdctl --endpoints=https://127.0.0.1:2379     --cacert=/etc/kubernetes/pki/etcd/ca.crt     --cert=/etc/kubernetes/pki/apiserver-etcd-client.crt     --key=/etc/kubernetes/pki/apiserver-etcd-client.key     get "/skydns" --prefix
```