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