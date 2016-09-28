Bienvenue au 34 rue des Gardes !

# Installation de HypriotOS sur le RPI

## Flashage de la carte SD

```bash
#!/bin/bash

# Mise à jour de la liste des paquets
sudo apt update

# Installation locale de flash (https://github.com/hypriot/flash)
curl -O https://raw.githubusercontent.com/34ruedesgardes/flash/fix-customization/$(uname -s)/flash
chmod +x flash

# Flashage de la carte
sudo apt install -y uuid-runtime pv
RPI_HOSTNAME="rpi-$(uuidgen)"
sudo ./flash --device mmcblk0 --hostname $RPI_HOSTNAME --ssid ruedegardes --password survivant75 https://downloads.hypriot.com/hypriotos-rpi-v1.0.0.img.zip << USERINPUT
yes
USERINPUT
```

## Connexion au RPI

```bash
RPI_IP=$(nmap -sP 192.168.1.0/24 | grep $RPI_HOSTNAME | grep -Eo '[0-9]{1,3}\.[0-9]{1,3}\.[0-9]{1,3}\.[0-9]{1,3}' | tail -n1 )
ssh-copy-id pirate@$RPI_IP
ssh pirate@$RPI_IP # Le mot de passe est "hypriot"
```

## Mise à niveau des paquets

```
sudo apt update
sudo apt upgrade -y
```


## Installation et configuration de dnsmasq

```
sudo apt update
sudo apt install -y dnsmasq
echo "server=/34ruedesgardes.org/192.168.1.76#53" | sudo tee /etc/dnsmasq.d/34ruedesgardes.org
sudo sed -i '/^nameserver 127.0.0.1/d' /etc/resolv.conf
sudo sed -i '1s/^/nameserver 127.0.0.1\n/' /etc/resolv.conf
sudo service dnsmasq restart
```

# Installation de Shipyard sur le RPI

```
curl -s https://raw.githubusercontent.com/janeczku/docker-shipyard-armv7/master/deploy.sh | bash -s
```

# Ajout d'un nœud à Shipyard

## Architecture amd64

```
curl -sSL https://shipyard-project.com/deploy | ACTION=node DISCOVERY=etcd://192.168.1.76:4001 bash -s
```

## Architecture armv7

```
curl -s https://raw.githubusercontent.com/janeczku/docker-shipyard-armv7/master/deploy.sh | ACTION=node DISCOVERY=etcd://192.168.1.76:4001 bash -s
```

# Configuration de dnsmasq

## sur un poste Linux local

```
sudo apt update
sudo apt install dnsmasq
echo "server=/34ruedesgardes.org/192.168.1.76#53" | sudo tee /etc/dnsmasq.d/34ruedesgardes.org
sudo service dnsmasq restart
```

Une fois ceci fait, Shipyard est accessible à l'adresse http://shipyard.34ruedesgardes.org:8080

## sur un poste Windows local

Il faut ajouter l'IP à la liste des serveurs DNS utilisés par la connexion réseau.
cf. https://www.opennicproject.org/configure-your-dns/how-to-change-dns-servers-in-windows-7/

# Déploiement d'un container

Il faut se rendre à l'adresse http://shipyard.34ruedesgardes.org:8080/#/deploy

On peut spécifier explicitement sur quel nœud sera déployé le container dans la section "Swarm Constraint" :
* Constrait : node
* Rule : ==
* Value : le nom ou l'ID du nœud (qu'on peut obtenir sur la page http://shipyard.34ruedesgardes.org:8080/#/nodes)

# Compilation d'une image compatible ARM

cf. https://resin.io/blog/building-arm-containers-on-any-x86-machine-even-dockerhub/
