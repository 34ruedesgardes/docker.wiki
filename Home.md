Bienvenue au 34 rue des Gardes !

# Création d'un serveur Shipyard maître

Insérer une carte SD dans l'ordinateur et exécuter la commande suivante : 

```bash
curl -sS https://raw.githubusercontent.com/34ruedesgardes/docker/master/bootstrap-rpi | bash -x -s -- master
```

# Intégration d'un nœrud au cluster

Insérer une carte SD dans l'ordinateur et exécuter la commande suivante : 

```bash
curl -sS https://raw.githubusercontent.com/34ruedesgardes/docker/master/bootstrap-rpi | bash -x -s -- node
```

# Déploiement d'un container

Il faut se rendre à l'adresse http://192.168.1.78:8080/#/deploy

On peut spécifier explicitement sur quel nœud sera déployé le container dans la section "Swarm Constraint" :
* Constrait : node
* Rule : ==
* Value : le nom ou l'ID du nœud (qu'on peut obtenir sur la page http://shipyard.34ruedesgardes.org:8080/#/nodes)

# Compilation d'une image compatible ARM

cf. https://resin.io/blog/building-arm-containers-on-any-x86-machine-even-dockerhub/
