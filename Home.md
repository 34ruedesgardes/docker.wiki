Bienvenue au 34 rue des Gardes !

# Création d'un Serveur Shipyard maître

```bash
curl -sS https://raw.githubusercontent.com/34ruedesgardes/docker/master/bootstrap-rpi | bash -x -s -- master
```

# Configuration d'un RaspberryPi et intégration au cluster Swarm

```bash
curl -sS https://raw.githubusercontent.com/34ruedesgardes/docker/master/bootstrap-rpi | bash -x -s -- node
```

# Déploiement d'un container

Il faut se rendre à l'adresse http://shipyard.34ruedesgardes.org:8080/#/deploy

On peut spécifier explicitement sur quel nœud sera déployé le container dans la section "Swarm Constraint" :
* Constrait : node
* Rule : ==
* Value : le nom ou l'ID du nœud (qu'on peut obtenir sur la page http://shipyard.34ruedesgardes.org:8080/#/nodes)

# Compilation d'une image compatible ARM

cf. https://resin.io/blog/building-arm-containers-on-any-x86-machine-even-dockerhub/
