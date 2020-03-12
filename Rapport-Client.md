
# Rapport Client

## Besoins

### Cahier de charge
Nous avons été contactés par WoodyToys (WT), une entreprise fabricant des jouets en bois de manière artisanale. Ils souhaitent remplacer leurs serveurs jugés trop vieux. 
Nous avons donc été appelés dans le but d’élaborer et de valider une nouvelle infrastructure d’hébergement des services informatiques :
* interne
* web
* mail
* Ip

### Traductions des besoins
* L’entreprise WoodyToys souhaite une nouvelle infrastructure d’hébergement pour les services informatiques suivant et en respectant certains points :
* Pour le service interne, nous devons proposer un plan d’adressage ip permettant aux postes de bénéficier d’un accès aux différents services internes et externes.	
* Il faut mettre en place un serveur web capable d’héberger le portail web de présentation des produits, le site de vente en ligne réservé aux revendeurs et enfin l’outil ERP qui ne sera accessible qu’en interne.
* Chaque employé possède une adresse mail. L’entreprise possède également des adresses mail génériques qui devront être redirigés vers un poste en particulier. Les employés devront pouvoir consulter et envoyer leurs courriels à l’aide d’un client mail classique depuis l’entreprise mais aussi en déplacement et à domicile.
* L’entreprise doit être rendu accessible en VoIP depuis internet via une adresse spécifique et aboutir sur le poste de la secrétaire.
* Les employés doivent pouvoir communiquer entre eux à l’intérieur et à l’extérieur à l’aide de communications avec identifiant. Mais aussi posséder une boîte vocale.
* Les plans devront être imaginés de façon à pouvoir s’adapter facilement dans le cas d’une éventuelle fusion.


       
## Déploiement 

### Propositions de solutions techniques et choix.

**Serveur web**

Parmi les serveurs web les plus utilisés nous retrouvons :
* Apache
* Nginx 
* IIS
 Nous avons donc décidé de retirer de la liste IIS pour ne garder que les deux plus populaires et permettant aussi la diversité au niveau des plates-formes supportées. 
Même si les deux dernières rivalisent, notre choix se porte sur Apache.
Les deux serveurs sont multi-plateformes mais on remarque pour Ngnix une baisse de performance sous Window qui est la plate-forme la plus souvent utilisé.

**Base de données**

Pour la base de données nous avons hésité entre :
* PostgreSql 
* Mysql
Nous avons choisi Mysql pour pouvoir utiliser MariaDB offrant de meilleures performances, une meilleure sécurité et plus flexible avec les langages de programmations.

**Serveur DNS**

Nous nous sommes posés moins de questions en ce qui concerne le serveur DNS. Nous avons choisi Bind9 pour des raisons de flexibilité, de sécurité et de facilité de configurations. Nous pouvons ajouter à cela les fréquentes mise à jour de cette technologie.

**Service mail**

Encore à choisir.

**VoIp**

Encore à choisir.