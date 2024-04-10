# Kubernetes

Преднастройка haproxy и keepalived для высокодоступоности: https://github.com/kubernetes/kubeadm/blob/main/docs/ha-considerations.md 

Установка осуществляется с помощью kubeadm. О процессе подготовки нод и установки указано в [офф.документации](https://kubernetes.io/docs/setup/production-environment/tools/kubeadm/create-cluster-kubeadm/).

Для cgroup используется systemd, поэтому это надо учитывать при конфигурации containerd и при инициализации кластера.

Для инициализации это делается с помощью указания конфига при init:

```bash
sudo kubeadm init --config kubeadmconfig.yaml --upload-certs
```

Примечание: для Astra Linux нужно отпредактировать файл /etc/apt/sources.list для установки приложений из репозиториев.

Закомментируйте "deb cdrom:[OS Astra Linux 1.7.4 1.7_x86-64 DVD ]/ 1.7_x86-64 contrib main non-free" строчку и
раскомментруйте строчки ниже.

Команды необходимые для первичной настройки для добавление воркера в кластер.


```bash
cat <<EOF | sudo tee /etc/modules-load.d/k8s.conf
overlay
br_netfilter
EOF

sudo modprobe overlay
sudo modprobe br_netfilter

cat <<EOF | sudo tee /etc/sysctl.d/k8s.conf
net.bridge.bridge-nf-call-iptables  = 1
net.bridge.bridge-nf-call-ip6tables = 1
net.ipv4.ip_forward                 = 1
EOF
sudo sysctl --system
sudo swapoff -a
sudo sed -i '/ swap / s/^\(.*\)$/#\1/g' /etc/fstab
sudo install -m 0755 -d /etc/apt/keyrings
sudo apt-get update
sudo apt-get install -y curl
curl -fsSL https://download.docker.com/linux/debian/gpg | sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg
sudo chmod a+r /etc/apt/keyrings/docker.gpg
echo "deb [arch=amd64 signed-by=/etc/apt/keyrings/docker.gpg] https://download.docker.com/linux/debian buster stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
sudo apt-get update
sudo apt-get install containerd.io -f
containerd config default | sudo tee /etc/containerd/config.toml >/dev/null 2>&1
```
В следущем файле /etc/containerd/config.toml необходимо изменить параметр SystemdCgroup с false на true

```bash
SystemdCgroup = true
```

```bash
sudo systemctl restart containerd
sudo systemctl enable containerd

# для установки конкретной версии смотри инструкции на
# https://kubernetes.io/docs/setup/production-environment/tools/kubeadm/install-kubeadm/

# так же, возможно, понадобиться установить на Астру cri-tools_1.26.0-00_amd64.deb
# sudo apt install ./cri-tools_1.26.0-00_amd64.deb

sudo apt-get install -y apt-transport-https ca-certificates curl

sudo curl -fsSLo /etc/apt/keyrings/kubernetes-archive-keyring.gpg https://dl.k8s.io/apt/doc/apt-key.gpg

echo "deb [signed-by=/etc/apt/keyrings/kubernetes-archive-keyring.gpg] https://apt.kubernetes.io/ kubernetes-xenial main" | sudo tee /etc/apt/sources.list.d/kubernetes.list

sudo apt update

sudo apt-get install -y kubelet kubeadm kubectl
sudo apt-mark hold kubelet kubeadm kubectl
```


Для работы longhorn необходимо лоустановить 2 пакета 

```bash
sudo apt-get install nfs-common open-iscsi -y
```

Следующую команду необходимо выполнять на мастер ноде

```bash
kubeadm token create --print-join-command

```

Полученную команду необходимо запустить на воркере чтобы запустить процесс присоединения в кластер.