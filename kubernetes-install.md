# Install docker
`docker info`

os(e.g: ubuntu) will recommend the way to install docker if no docker installed: sudo apt install docker.io

ubuntu Ubuntu Server 20.04 LTS 64 give the info: Command 'docker' not found, but can be installed with:
`sudo apt install docker.io`
add docker group
`sudo groupadd docker`
since group 'docker' already exists, so just add the current user to docker group
`sudo gpasswd -a $USER docker`
update the group docker
`newgrp docker`



` vim /etc/docker/daemon.json`
{"exec-opts": ["native.cgroupdriver=systemd"]}

`sudo systemctl restart docker`


snap to install docker
 `sudo addgroup --system docker`
 `sudo adduser $USER docker`
 `newgrp docker`
 `sudo snap disable docker`
 `sudo snap enable docker`


# Install kubectl, kubelet, kubeadm
`sudo passwd root`
`su root`
`curl https://mirrors.aliyun.com/kubernetes/apt/doc/apt-key.gpg | apt-key add -`

`su ubuntu`
`sudo vim /etc/apt/sources.list.d/kubernetes.list`
deb https://mirrors.aliyun.com/kubernetes/apt kubernetes-xenial main

`sudo apt update`
`sudo apt install -y kubectl=1.23.0-00 kubelet=1.23.0-00 kubeadm=1.23.0-00 --allow-unauthenticated`

Your Kubernetes control-plane has initialized successfully!

To start using your cluster, you need to run the following as a regular user:

  mkdir -p $HOME/.kube
  sudo cp -i /etc/kubernetes/admin.conf $HOME/.kube/config
  sudo chown $(id -u):$(id -g) $HOME/.kube/config

Alternatively, if you are the root user, you can run:

  export KUBECONFIG=/etc/kubernetes/admin.conf

You should now deploy a pod network to the cluster.
Run "kubectl apply -f [podnetwork].yaml" with one of the options listed at:
  https://kubernetes.io/docs/concepts/cluster-administration/addons/

Then you can join any number of worker nodes by running the following on each as root:

kubeadm join 172.17.0.3:6443 --token 47ma1l.y9obxam4vn91y8vt \
        --discovery-token-ca-cert-hash sha256:7cf2df7cad69fd66af598b5f697158f87e5224512f8bf3322e39135ef6410e0e 

 `mkdir -p $HOME/.kube`
 `sudo cp -i /etc/kubernetes/admin.conf $HOME/.kube/config`
 `sudo chown $(id -u):$(id -g) $HOME/.kube/config`


`kubectl apply -f https://raw.githubusercontent.com/coreos/flannel/master/Documentation/kube-flannel.yml`

`kubectl describe nodes k8s-master  | grep Taints`

`kubectl taint nodes k8s-master node-role.kubernetes.io/control-plane:NoSchedule-`
