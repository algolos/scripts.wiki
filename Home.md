Welcome to the scripts wiki!

# JQ
### Script returns uncode list of secrets without helm release information
```bash
kubectl get secret -n prod  -o json | jq '[.items[] | { "name": .metadata.name, "data": .data | map_values(@base64d)} | select (.name | startswith("sh.helm.release") | not)]'
```
### Get IPs of crawler-service pods
```bash
kubectl get pod -n prod  -o json | jq '[.items[] | { "name": .metadata.name, "ip": .status.podIP }| select (.name | startswith("crawler-service"))]'
```

# PSQL 
### Script to get info about number of connections to Postgre DB.
```sql
select usename, count(*) from pg_stat_activity group by usename;

select count(*) from pg_stat_activity;

show max_connections
```

### Create backup of exact database(metabase)
```bash
pg_dump -h 127.0.0.1 -p 5432 -U stolon -d metabase > rkn_metabase_bu_uat.sql
```

# Ansible

### Do ping to all hosts
```bash
ansible all  -i ./hosts -m ping --extra-vars 'ansible_user=user ansible_password=password'
```
### Create users with password

inventory
```text
[all:vars]
ansible_ssh_user=user
ansible_ssh_pass='password'
ansible_become_pass= 'password'
ansible_ssh_common_args='-o StrictHostKeyChecking=no'
become_user= root
ansible_connnection= ssh
ansible_become_method= sudo

[masters]
10.135.20.5
10.135.20.6
10.135.20.7
```
command:
```bash
ansible -i hosts masters -m user -a "name=cleaner-user password={{ newpassword|password_hash('sha512') }} state=present createhome=yes" -b --extra-vars "newpassword=my_good_pass"
```

### Create group 'containerd', change group for file and add exist user to 'containerd'.
```bash
ansible -i hosts workers -m group -a "name=containerd state=present" -b

ansible -i hosts workers -m user -a "name=cleaner-user groups=containerd append=yes" -b

ansible -i hosts workers -m file -a "path=/var/run/containerd/containerd.sock group=containerd" -b
```

# Bash

### Clean files older than 30 days
```bash
find /opt/backup -type f -mtime +30 -delete 
```

### Get process that use exact port
```bash
sudo lsof -i -P -n | grep 5000 
```

### Download packages with dependences in current folder
```bash
sudo docker run -it -v $(pwd):/root/ --rm debian:buster  bash -c 'apt update &&\
cd /root/ &&\
PACKAGES="nmap" &&\
apt-get download $(apt-cache depends --recurse --no-recommends --no-suggests \
  --no-conflicts --no-breaks --no-replaces --no-enhances \
  --no-pre-depends ${PACKAGES} | grep "^\w")'
```
### Replace word to several lines
```bash
DATA="emdo-kube-4
10.144.41.40 emdo-kube-4
10.144.41.41 emdo-kube-5
10.144.41.42 emdo-kube-6";

sed -i "s/ubuntu-ga/${DATA//$'\n'/\\n}/" /etc/hosts;
```

# Docker
### Delete images with `none` tags
```bash
docker image prune --filter="dangling=true"
```
```bash
# Delete all containers except nexus and edo-installer
nerdctl rm -f $(nerdctl ps -aq | grep -v -E $(nerdctl ps -aq --filter name='nexus' --filter name='edo-installer' | paste -sd "|" -)) 2>/dev/null
# Delete all images except edo-kube-installer and nexus3
nerdctl rmi -f $(nerdctl images -q | grep -v -E $(nerdctl images -q --filter=reference='edo-kube-installer|nexus3' | paste -sd "|" -))
```
### Use insecure registry
```
echo "password" | sudo nerdctl --insecure-registry login -u admin --password-stdin nexus:5000
```
# crictl
### Logs container by name
```bash
crictl logs -f -t $(crictl ps -a | grep "haproxy"|  awk '{print $1}')
```
### Delete pod by name
```
crictl rmp -f $(crictl ps -a | grep "haproxy"|  awk '{print $9}')
```

# watch
### Get progress of file copy
```bash
cp ubuntu-15.10-desktop-amd64.iso /home/tecmint/ & watch -n 0.1 du -s /home/tecmint/ubuntu-15.10-desktop-amd64.iso
```
