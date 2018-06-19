
**# INTRODUCTION**
***
On entend souvent parler de Business intelligence ou informatique décisionnelle, et pour la plupart des personnes, il ne s’agit que d’un terme abstrait qui ne leur évoque rien, ou qu’une infime partie de ce qu’est en réalité la BI. En effet, mettre en place de la BI au sein d’une entreprise ne consiste pas seulement à mettre en place du Data Mining, ou de l’analyse de données. Avant d’arriver à ces étapes, il est important d’analyser les besoins auxquels la solution BI doit répondre.

Avant toute chose, il est nécessaire de définir ce qu’est la Business Intelligence. Une fois les bases posées, nous évoquerons les différents éléments qui composent une solution BI, pour ensuite aborder plusieurs termes employés dans ce domaine, afin d’avoir une compréhension plus précise de ce dernier, avec un bagage terminologique à ce sujet, ainsi qu’une vue d’ensemble de ce qu’est l’informatique décisionnelle. 


**L’informatique décisionnelle** (en anglais **business intelligence (BI)** ou **decision support system (DSS))** est l'informatique à l'usage des décideurs et des dirigeants d'entreprises. Elle désigne les moyens, les outils et les méthodes qui permettent de collecter, consolider, modéliser et restituer les données, matérielles ou immatérielles, d'une entreprise en vue d'offrir une aide à la décision et de permettre à un décideur d’avoir une vue d’ensemble de l’activité traitée.

1. Les données opérationnelles sont extraites périodiquement de sources hétérogènes : fichiers plats, fichiers Excel, base de données (DB2, Oracle, SQL Server, etc.), service web, données massives et stockées dans un entrepôt de données.
2. Les données sont restructurées, enrichies, agrégées, reformatées, nomenclaturées pour être présentées à l'utilisateur sous une forme sémantique (vues métiers ayant du sens) qui permet aux décideurs d'interagir avec les données sans avoir à connaître leur structure de stockage physique, de schémas en étoile qui permettent de répartir les faits et mesures selon des dimensions hiérarchisées, de rapports pré-préparés paramétrables, de tableaux de bords plus synthétiques et interactifs.
3. Ces données sont livrées aux divers domaines fonctionnels (direction stratégique, finance, production, comptabilité, ressources humaines, etc.) à travers un système de sécurité ou de datamart spécialisés à des fins de consultations, d'analyse, d'alertes prédéfinies, d'exploration de données, etc.


# Enjeux de l'informatique décisionnelle

***
Actuellement, les données applicatives métier sont stockées dans une (ou plusieurs) base(s) de données relationnelle(s) ou non relationnelles.

![](https://www.supinfo.com/articles/resources/213492/4316/1.png)

Ces données sont extraites, transformées et chargées dans un entrepôt de données généralement par un outil de type ETL (Extract-Transform-Load) .
Un entrepôt de données peut prendre la forme d’un data warehouse ou d’un datamart. En règle générale, le data warehouse globalise toutes les données applicatives de l’entreprise, tandis que les datamarts (généralement alimentés depuis les données du data warehouse) sont des sous-ensembles d’informations concernant un métier particulier de l’entreprise (marketing, risque, contrôle de gestion…), des usages spécifiques (analyse, reporting...), ou encore répondent à des exigences ou contraintes particulières (cloisonnement des données, volumétrie...). Le terme **comptoir de données** ou **magasin de données** est aussi utilisé pour désigner un datamart.

Les entrepôts de données permettent de produire des rapports qui répondent à la question « Que s’est-il passé ? », mais ils peuvent être également conçus pour répondre à la question analytique « Pourquoi est-ce que cela s’est passé ? » et à la question pronostique « Que va-t-il se passer ? ». Dans un contexte opérationnel, ils répondent également à la question « Que se passe-t-il en ce moment ? », voire dans le cas d’une solution d’entrepôt de données actif « Que devrait-il se passer ? ».

Le reporting est probablement l'application la plus utilisée encore aujourd'hui de l’informatique décisionnelle, il permet aux gestionnaires :

  *   de sélectionner des données relatives à telle période, telle production, tel secteur de clientèle, etc.
  *     de trier, regrouper ou répartir ces données selon les critères de leur choix
  *     de réaliser divers calculs (totaux, moyennes, écarts, comparatif d'une période à l'autre…)
  *     de présenter les résultats d’une manière synthétique ou détaillée, le plus souvent graphique selon leurs besoins ou les attentes des dirigeants de l’entreprise

![](https://www.supinfo.com/articles/resources/213492/4316/2.png)


# Fonctions essentielles de l'informatique décisionnelle

***
## Fonction de collecte
La fonction collecte (parfois appelée datapumping) recouvre l'ensemble des tâches consistant à détecter, sélectionner, extraire et filtrer les données brutes issues des environnements pertinents compte tenu du périmètre couvert par le SID. Comme il est fréquent que les sources de données internes et/ou externes soient hétérogènes — tant sur le plan technique que sur le plan sémantique — cette fonction est la plus délicate à mettre en place dans un système décisionnel complexe. Elle s'appuie notamment sur des outils d'ETL (extract-transform-load pour extraction-transformation-chargement).

Les données sources qui alimentent le SID sont issues des systèmes transactionnels de production, le plus souvent sous forme :

1. d'éléments issus de l'enregistrement de flux : compte-rendu d'événement ou compte-rendu d'opération . C'est le constat au fil du temps des opérations (achats, ventes, écritures comptables…), le film de l'activité quotidienne, en tous cas régulière, de l'entreprise
2. d'éléments reflétant une situation à un moment donné : compte-rendu d'inventaire ou compte-rendu de stock. C'est l'image photo prise à un instant donné (une fin de période par exemple : mois, trimestre…) de données caractérisant un stock. Par exemple : le stock des clients, des contrats, des commandes, des encours…

La fonction de collecte joue également, au besoin, un rôle de recodage. Une donnée représentée différemment d'une source à une autre impose le choix d'une représentation unique et donc d'une mise en équivalence utile pour les futures analyses.

## Fonction d'intégration
La fonction d'intégration consiste à concentrer les données collectées dans un espace unifié, dont le socle informatique essentiel est l'entrepôt de données. Élément central du dispositif, il permet aux applications décisionnelles de masquer la diversité de l'origine des données et de bénéficier d'une source d'information commune, homogène, normalisée et fiable, au sein d'un système unique et si possible normalisé.

Au passage les données sont épurées ou transformées par :

1. un filtrage et une validation des données en vue du maintien de la cohérence d'ensemble : les valeurs acceptées par les filtres de la fonction de collecte mais susceptibles d'introduire des incohérences de référentiel par rapport aux autres données doivent être soit rejetées, soit intégrées avec un statut spécial
2. une synchronisation : s'il y a nécessité d'intégrer en même temps ou à la même « date de valeur » des événements reçus ou constatés de manière décalée ou déphasée
3. une certification : pour rapprocher les données de l'entrepôt des autres systèmes « légaux » de l'entreprise comme la comptabilité ou les déclarations réglementaires)

C'est également dans cette fonction que sont effectués éventuellement les calculs et les agrégations (cumuls) communs à l'ensemble du projet.

La fonction d'intégration est généralement assurée par la gestion de métadonnées, qui assurent l'interopérabilité entre toutes les ressources informatiques, qu'il s'agisse de données structurées (bases de données accédées par des progiciels ou applications), ou des données non structurées (documents et autres ressources non structurées, manipulés par les systèmes de gestion de contenu).

## Fonction de diffusion (ou distribution)
La fonction de diffusion met les données à la disposition des utilisateurs, selon des schémas correspondant aux profils ou aux métiers de chacun, sachant que l'accès direct à l'entrepôt de données ne correspond généralement pas aux besoins spécifiques d'un décideur ou d'un analyste. L'objectif prioritaire est à ce titre de segmenter les données en contextes informationnels fortement cohérents, simples à utiliser et correspondant à une activité décisionnelle particulière. Alors qu'un entrepôt de données peut héberger des centaines ou des milliers de variables ou indicateurs, un contexte de diffusion raisonnable n'en présente que quelques dizaines au maximum. Chaque contexte peut correspondre à un datamart, bien qu'il n'y ait pas de règles générales concernant le stockage physique.

À ce stade et lorsqu'il s'agit de concevoir un système de reporting, trois niveaux de questionnement doivent être soulevés :

1. À qui s'adresse le rapport spécialisé ? : choix des indicateurs à présenter, choix de la mise en page
2. Par quel trajet ? : circuit de diffusion type « workflow » pour les personnes ou circuits de transmission « télécoms » pour les moyens
3. Selon quel agenda ? : diffusion routinière ou déclenchée sur événement prédéfini

## Fonction présentation
Cette quatrième fonction, la plus visible pour l'utilisateur, régit les conditions d'accès de l'utilisateur aux informations, dans le cadre d'une interface Homme-machine déterminé (IHM). Elle assure le contrôle d'accès et le fonctionnement du poste de travail, la prise en charge des requêtes, la visualisation des résultats sous une forme ou une autre. Elle utilise toutes les techniques de communication possibles : outils bureautiques, requêteurs et générateurs d'états spécialisés, infrastructure web, télécommunications mobiles, etc.

## Fonction administration
C'est la fonction transversale qui supervise la bonne exécution de toutes les autres. Elle pilote le processus de mise à jour des données, la documentation sur les données (les méta-données), la sécurité, les sauvegardes, et la gestion 
des incidents.

**# CONCLUSION**
***
Nous avons vu un aperçu de ce qu’était l’informatique décisionnelle, ainsi que les éléments qui compose une solution BI. Il reste évidemment énormément de choses à dire à ce sujet, mais je pense que cet article aura eu pour effet de faire comprendre au plus grand nombre ce qui se cache derrière ce terme.

Pour finir, je pense qu’il est important d’ajouter que puisque la mise en place d’une solution BI dans une organisation implique de nombreux bouleversements, il est impératif d’initialiser une conduite du changement, afin de préparer les personnes concernées aux remaniements de leurs habitudes de travail, entrainées par la solution BI. Cela se fait via la formation, en expliquant pourquoi ce changement est nécessaire dans l’entreprise, afin que tout le monde se sente impliqué, et que les personnes concernées s’investissent dans ce projet.




![](https://www.supinfo.com/images/partners/CiscoLogo.jpg) ![](https://www.supinfo.com/images/partners/IbmLogo.jpg) ![](https://www.supinfo.com/images/partners/OracleSunLogo.jpg) ![](https://www.supinfo.com/images/partners/AppleLogo.jpg) ![](https://www.supinfo.com/images/partners/NovellLogo.jpg) ![](https://www.supinfo.com/images/partners/IntelLogo.jpg)  ![](https://www.supinfo.com/images/partners/accentureLogo.jpg) ![](https://www.supinfo.com/images/partners/SAPLogo.jpg) ![](https://www.supinfo.com/images/partners/PrometricLogo.jpg) ![](https://www.supinfo.com/images/partners/ToeicLogo.jpg) ![](https://www.supinfo.com/images/partners/MicrosoftITALogo.jpg) 