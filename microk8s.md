### Preinstallation

https://discuss.kubernetes.io/t/adding-a-worker-node-only-with-microk8s/14801

### Installation microk8s node on Astra Linux
```bash
cat << EOF > ~/install_microk8s.sh
#!/bin/bash

echo "[+] Adding Debian Buster repo..."
sudo sh -c "echo 'deb [trusted=yes] https://mirror.yandex.ru/debian/ buster main contrib non-free' >> /etc/apt/sources.list"
echo "[+] Adding repo's GPG keys..."
gpg --keyserver keyserver.ubuntu.com --recv-key 648ACFD622F3D138
gpg -a --export 648ACFD622F3D138 | sudo apt-key add -
gpg --keyserver keyserver.ubuntu.com --recv-key 0E98404D386FA1D9
gpg -a --export 0E98404D386FA1D9 | sudo apt-key add -
gpg --keyserver keyserver.ubuntu.com --recv-key DCC9EFBF77E11517
gpg -a --export DCC9EFBF77E11517 | sudo apt-key add -
echo "[+] Updating..."
sudo apt update
echo "[+] Installing snap..."
sudo apt install snapd -y
sudo snap install core
sudo snap install microk8s --classic
sudo usermod -a -G microk8s $USER
sudo mkdir -p ~/.kube
sudo chown -f -R $USER ~/.kube
EOF
chmod +x ~/install_microk8s.sh
sudo ./install_microk8s.sh
```