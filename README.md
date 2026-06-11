# Projet Web Interactif – HTML, CSS et JavaScript

## Présentation

Ce projet est une application web interactive développée dans le cadre d'un apprentissage des technologies front-end. Il met en œuvre les langages HTML, CSS et JavaScript afin de créer une interface dynamique permettant l'interaction avec l'utilisateur et la navigation entre plusieurs pages.

L'application repose sur une question simple proposée à l'utilisateur. Selon sa réponse, un comportement spécifique est déclenché par JavaScript, incluant une redirection vers une seconde page contenant des informations complémentaires.

---

## Objectifs du projet

Les principaux objectifs de ce projet sont les suivants :

* Concevoir et structurer des pages web à l'aide de HTML5 ;
* Mettre en forme une interface graphique moderne avec CSS3 ;
* Développer des fonctionnalités interactives grâce à JavaScript ;
* Gérer les événements utilisateur (clics, survols, etc.) ;
* Mettre en œuvre la navigation entre plusieurs pages web ;
* Appliquer les bonnes pratiques de développement front-end.

---

## Technologies utilisées

| Technologie | Rôle                                      |
| ----------- | ----------------------------------------- |
| HTML5       | Structure et contenu des pages            |
| CSS3        | Mise en forme et design                   |
| JavaScript  | Interactivité et comportements dynamiques |

---

## Structure du projet

```text
projet/  
│
├── html/
│   ├── index.html  
│   └── reponse.html  
│  
├── css/  
│   └── style.css  
│
├── js/  
│   └── script.js  
│
└── images/  
```

---

## Fonctionnalités

### Page d'accueil

* Affichage d'une question destinée à l'utilisateur ;
* Présence de deux choix de réponse ;
* Interface simple et intuitive.

### Interaction dynamique

* Gestion des clics grâce à JavaScript ;
* Déclenchement d'actions en fonction du choix effectué ;
* Effets visuels renforçant l'expérience utilisateur.

### Navigation entre pages

* Redirection automatique vers une seconde page lorsque la condition est remplie ;
* Utilisation des fonctionnalités natives du navigateur.

### Seconde page

* Affichage d'informations complémentaires ;
* Présence de liens cliquables permettant d'accéder à des ressources externes ou à des profils sur les réseaux sociaux.

---

## Rôle du fichier JavaScript

Le fichier JavaScript constitue le cœur interactif de l'application. Il permet notamment :

* de détecter les actions de l'utilisateur ;
* de gérer les événements associés aux boutons ;
* de modifier dynamiquement le comportement de la page ;
* d'effectuer des redirections vers d'autres pages du site.

Exemple :

```javascript
window.location.href = "reponse.html";
```

Cette instruction permet de rediriger automatiquement l'utilisateur vers la seconde page du projet.

---

## Compétences mobilisées

La réalisation de ce projet a permis de développer les compétences suivantes :

* Structuration de contenu web ;
* Mise en forme responsive et ergonomique ;
* Programmation événementielle en JavaScript ;
* Gestion de l'expérience utilisateur ;
* Organisation d'un projet web en plusieurs fichiers ;
* Utilisation de GitHub pour le versionnement et la diffusion du projet.

---

## Perspectives d'amélioration

Plusieurs évolutions peuvent être envisagées :

* Adaptation complète aux appareils mobiles ;
* Ajout d'animations avancées ;
* Intégration d'un formulaire de contact ;
* Connexion à une base de données ;
* Mise en place d'un système d'authentification ;
* Développement d'une version avec technologies back-end.

---

## Auteur

Bah Mohamed Lamine
---

## Licence

Ce projet est destiné à un usage pédagogique et académique.
