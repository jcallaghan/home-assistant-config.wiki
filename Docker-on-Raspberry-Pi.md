***Draft Notes

Flashing via Balena Etcher.
```
sudo apt-get update && sudo apt-get upgrade
curl -fsSL https://get.docker.com -o get-docker.sh
sudo usermod -aG docker pi
sudo reboot
docker version
docker info
curl -L https://downloads.portainer.io/agent-stack.yml -o agent-stack.yml && docker stack deploy --compose-file=agent-stack.yml portainer-agent
```

* https://phoenixnap.com/kb/docker-on-raspberry-pi
* https://medium.com/the-reverse-angle/building-a-raspberry-pi-cluster-with-docker-8d53ee614479
* https://rux.vc/2020.01/installing-docker-machine-on-raspberry-pi/