# Cahier des Charges

## Index  

1. Présentation générale du projet
   1. Présentation des acteurs
   2. Nature de la prestation demandés
   3. Estimation des grandes étapes et dates butoirs
   4. Organisation de l'équipe et du travail
2. Cahier des charges fonctionnel
   1. Fonctionnalités attendues
   2. Contraintes sur la réalisation projet
   3. Contraintes sur l'utilisation du produit
   4. Critères d'appréciation de la qualité du produit

-------------------

## Présentation générale du projet

### Présentation des acteurs

- *Maître d'ouvrage:* Laurent Provot
- *Chef de Projet:* [Romain Olivier](Rapports_individuel/Romain_OLIVIER.md)
- *Maîtrise d'oeuvre:*
  - [Emrick Pesce](Rapports_individuel/Emrick_PESCE.md),
  - [Thomas Blanc](Rapports_individuel/Thomas_Blanc.md),
  - [Yoann Periquoi](Rapports_individuel/Yoann_PERIQUOI.md),
  - [Augustin Laborie](Rapports_individuel/Augustin_LABORIE.md),
  - [Romain Olivier](Rapports_individuel/Romain_OLIVIER.md)

Suite à l'appel d'offre de **M. Laurent Provot**\*, les deux collaborateurs **Romain Olivier** et **Augustin Laborie** ont décidé de proposer une offre accepté par l'initiateur.  
Pour la bonne réalisation du projet, l'équipe a du s'agrandir et rallier **Emrick Pesce**, **Thomas Blanc** ainsi que **Yoann Periquoi**.  

Il est donc logique que **M. Laurent Provot** soit le maître d'ouvrage car il est à l'initiative de l'idée du projet sans pour autant faire parti de la production.  
Suite à la formation de l'équipe et de réunions préalable, nous avons décidé d'élire le chef de projet par vote.  
Le résultat fut l'élection de **Romain Olivier**.
Tous les membres de l'équipe sont cependant hiérarchiquement équivalent. C'est pourquoi chacun d'eux font parti de la maîtrise d'oeuvre.  

> \* Pour le bien de la réalisation du projet scolaire, cette situation est factice.
> La description de chacun des membres est disponible dans leur page personnelle.  


### Nature de la prestation demandée

Ce projet réside en la réalisation d'un logiciel permettant l'utilisation plus poussée du contrôleur LeapMotion.  
Le LeapMotion est un capteur permettant de virtualiser nos mains afin de réaliser des traitements grâce aux gestes effectués par l'utilisateur.  
Ce projet n'est pas une innovation puisque de nombreux autres logiciels sont déjà en circulation sur la plateforme. Cependant nous ne partons pas d'une base déjà existante pour réaliser notre propre logiciel.  

Nous devrons livrer un logiciel fonctionnel et déployable avec lequel sera disponible une interaction complète via une interface graphique et CLI.
Lors de ces interactions, on sera capable de rattacher des processus afin de se servir du LeapMotion comme un hub (voir GoogleHome / Alexa).
Ce logiciel a plusieurs objectifs:

- Une utilisation quotidienne pour quiconque possédant un Leap Motion
- Une aide supplémentaire pour les personnes en situation d'handicap
- Une solution innovante pour des interactions sans contact (respect des règles sanitaires)

### Estimation des grandes étapes et dates butoirs

![Image](img/Etapes.png)  

### Organisation de l'équipe et du travail

Ce projet se réalisera majoritairement en distanciel du fait de la crise sanitaire actuelle.  
Aucune réunion ou meeting n'est donc possible en présentiel sur la première période de réalisation.  

Pour la réalisation du projet, l'équipe de développement a opté pour une méthodologie inspirée de SCRUM (en version allégée).  

Les outils de conceptions de l'équipe seront:

- **Communication:** Discord / BBB / Teams
- **Version Control:** Git/GitLab/GitKraken/CircleCI
- **Éditeur:** IntelliJ IDEA, VSCode, Sublime Text //TODO Add sql
- **Matériel:** Ordinateurs personnels (Windows/Linux), LeapMotion
- **Langage:** Java, JavaFx, Spring(API), MarkDown
- **Design:** Adobe XD, Balsamiq, Photoshop

-------------------

## Cahier des charges fonctionnel

### Fonctionnalités attendues

Lors de ce projet, nous allons fournir différentes fonctionnalités:

```mermaid
graph TD
   app(Handy Hand) --> noy[Noyau]
   app --> grp[Interaction]
   app --> bdd[Base de Données]
   bdd --> mouv[Mouvements]
   bdd -.-> Scripts
   bdd --> inf[Infos Utilisateur]
   noy --> api[Rest API]
   grp --> gr[Interface Graphique]
   grp --> cli[Command Line Interface]
```

| Niveaux        | Description                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                        |
| -------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Niveau initial | **HandyHand**: Application reconnaissant des mouvements de mains et executant des scripts à partir de ceux-là                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                      |
| Niveau 1       | <table><tbody><tr><th>**Noyau:**</th><td> Responsable de toutes les interactions métiers avec le LeapMotion</td></tr><tr><th>Interaction:</th><td>Responsable de l'Interaction Homme-Machine</td></tr><tr><th>Base de Données</th><td>Responsable du stockage des données</td></tr></tbody></table>                                                                                                                                                                                                                                                                                                                                                                                                                                                |
| Niveau final   | <table><tr><th>Rest API</th><td>Permet la transistion de données entre toutes les interfaces et le noyau sans réécriture unique</td></tr><tr><th>Interface Graphique</th><td>Interface ergonomique permettant la configuration des interactions avec le LeapMotion</td></tr><tr><th>CLI</th><td>Interface simplifiée permettant la configuration sur des outils sans GUI</td></tr><tr><th>Mouvements</th><td>Collection de données représentants les mouvements compris par le noyau</td></tr><tr><th>Scripts</th><td>Collection de scripts reliables à des interactions avec le LeapMotion</td></tr><tr><th>Infos Utilisateurs</th><td>Collection d'informations données par l'utilisateur pour les interactions (Clé API, ...)</td></tr></table> |

### Contraintes sur la réalisation projet

Lors de la réalisation de ce projet, nous faisons face à différentes sortes de contraintes.  

Nous pouvons ainsi relever les difficultés du travail en  distanciel durant l'intégralité de la première période.  
Entre autre, on note l'utilisation de nos ordinateurs personnels comme outils principaux. La récupération des LeapMotion en situation de confinement. Les connexions internets instables et limitées de nos résidences. L'impossibilité de contact humain entre les collaborateurs mais aussi avec le maître d'ouvrage qui complexifie la communication et ralentit le processus de développement.  

Nous faisons aussi face à des contraintes de temps, le projet ayant des dates butoirs à respecter. Nous devons aussi prendre en compte le temps de réalisation de projets scolaires parallèles et des cours universitaires.  

### Contraintes sur l'utilisation du produit

L'utilisation du produit requiert l'obtention d'un Leap Motion ainsi qu'un ordinateur quelconque (Windows/Linux/Raspberry) avec Java installé.  
Avoir au minimum une main fonctionnelle avec 5 doigts.  

//TODO test dans le noir

### Critères d'appréciation de la qualité du produit

L'appréciation du produit se fera à travers différents vecteurs.  
Notamment les retours utilisateurs, l'ergonomie, la précision de détection, la rapidité d'execution.  
