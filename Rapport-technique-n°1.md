
# Rapport technique

## Méthodologie utilisé

### Serveur web
Dans notre création de l’image docker nous avons installé un serveur apache à partir d’une image ubuntu. Nous avons copié une simple page html de bienvenue vers le fichier /var/www/html de notre image. Malheureusement, n’ayant pas encore reçu nos accès VPS, nous n’avons pu tester notre image que via le localhost.
### Serveur DNS
Notre configuration n’étant pas encore terminé nous n’avons pas encore fini la mise en place de notre docker image et pu tester notre serveur DNS.
## Etat d’avancement

### Serveur web
Nous n’avons pas encore mis en place la base de données, notre image docker est toutefois opérationnelle et nous réussissons à faire tourner une page HTML.
### Serveur DNS
Notre serveur DNS n’est actuellement que partiellement configuré, il nous reste les fichiers de zone à configurer. Nous nous demandons aussi quel nom de domaine pouvons-nous utiliser et nous attendons les adresses ip de nos VPS pour pouvoir finaliser la configuration de celui-ci.
## Schémas réseaux et plan d’adressage

### Schéma réseau Woody Toys

Nous avons décidé de mettre nos serveurs dans une DMZ afin d’augmenter la sécurité de notre réseau en isolant bien les services que l’extérieur peut contacter (nos serveurs) par rapport au réseau interne composé des postes de travail des employés de Woody Toys.

Nous avons décider d’isoler aussi la base de données dans un autre sous réseau qui augmente aussi la sécurité, ainsi si une personne malveillante arrive à infiltrer le réseau où se situe les serveurs, il y aura une barrière supplémentaire avant de pouvoir accéder aux données clients sauvegardées dans la base de données.

En ce qui concerne le réseau interne nous avons décidé de découper les activités en trois Vlan:

1. Vlan Direction(172.18.10.0/24): dans lequel nous retrouverons les terminaux de la direction et du secrétariat.
2. Vlan Administration(172.18.20.0/24): nous avons ici regroupé les terminaux de la comptabilité et des commerciaux.
3. Vlan Atelier(172.18.30.0/24): dans lequel nous aurons les postes de travail du hangar et de l’atelier de production.
Pour ce qui est de nos serveurs nous avons décider de les mettre dans le réseau 172.19.0.0/16 et notre base de données dans un sous réseaux en 172.19.10.0/24.
### Schéma prototype

Pour ce qui est de notre schéma physique, nous avons décidé de disposer de nos VPS comme suit:
1. VPS1 : hébergera notre service web avec la db et notre service mail.
2. VPS2 : comprendra notre serveur DNS et serveur voIP
3. VPS3 : On pensait faire une simulation de notre réseau interne via ce VPS


## Monitoring des service
Normalement une fois la configuration et le déploiement des services aucun monitoring ne sera nécessaire.
La base de données devra quand à elle être mise à jour dès que, par exemple, de nouveaux produits seront mis en production par l’entreprise.
## Bilan du travail et difficultés rencontrés

Nous avons rencontrés deux difficultés principales : 
1. Le fait de ne pas avoir encore en notre possession les VPS nous a un peu dérouté dans notre configuration du serveur DNS. Une clarification sur quel nom de domaine nous pouvons utiliser nous serait aussi bénéfique.
2. Le TEMPS. En effet, cette semaine a été assez chargé avec notamment une grosse échéance dans le projet d’électronique qui nous a monopolisé l’entièreté du week-end. La présentation de notre front-end en développement web. Sans oublié d’autres présentation à préparer comme par exemple en anglais. 
Tous ces facteurs ont fait que notre gestion du temps était plutôt compliquée et qui a mené à un travail qui demande encore un approfondissement. 











