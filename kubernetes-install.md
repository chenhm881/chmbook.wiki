# Install docker
`docker info`

os(e.g: ubuntu) will recomend the way to install docker if no docker installed: sudo apt install docker.io or sudo snap install docker

ubuntu Ubuntu Server 20.04 LTS 64 give the info: Command 'docker' not found, but can be installed with:
`sudo apt install docker.io`
add docker group
`sudo groupadd docker`
since group 'docker' already exists, so just add the current user to docker group
`sudo gpasswd -a $USER docker`
update the group docker
`newgrp docker`
` vim /etc/docker/daemon.json`
"exec-opts": ["native.cgroupdriver=systemd"]

`sudo systemctl restart docker`
