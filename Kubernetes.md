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
kubectl create secret generic domain-tls -n edo --from-file=ca.crt=./ca.crt \ 
                                                --from-file=tls.crt=./tls.crt \
                                                --from-file=tls.key=./tls.key
```