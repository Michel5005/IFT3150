---
title: Travail réalisé
---

<style>
    @media screen and (min-width: 76em) {
        .md-sidebar--primary {
            display: none !important;
        }
    }
</style>

# Références

## Références utilisées

### Ressources pour formule d'approximation des phases de la Lune

**NASA.** *Apprendre ce qu'est un mois synodique*

<https://eclipse.gsfc.nasa.gov/SEhelp/moonorbit.html>

Ce site explique ce qu'est un mois synodique, qui est utilisé dans le formule.

**Calculatrice pour phase lunaire.** *

<https://calcwisee.com/astronomy/moon-phase-calculator>

Le site montre la formule utilisée pour calculer la phase de la Lune a une date précise. La formule utilisée pour le calendrier est modifié et n'utilise pas le calcul de la fraction illuminée (illumination = (1- cos 2π * phase) / 2).

<https://theskylive.com/moon-calendar?year=2000&month=01>

La date de référence utilisée pour le calcul est le 6 janvier 2000 qui est une nouvelle lune.

### Librairies NPM

**NPM.** *react-calendar - Librairie Javascript* 

<https://www.npmjs.com/package/react-calendar>

Cette librairie a été utilisée pour faire la composante EventCalendar, qui est un calendrier interactif avec laquelle les utilisateurs peuvent intéragir afin de créer, modifier ou supprimer des événements.

**NPM.** *lunarphase - Librairie Javascript (N'est plus utilisé)*

<https://www.npmjs.com/package/lunarphase-js>

Cette librairie a été utilisée pour afficher les phases de la Lune sur le calendrier interactif. (Librairie a été remplacé pour une formule d'approximation afin de réduire la dépendance).

### Outils & technologies

**Git.** *Documentation officielle*

<https://git-scm.com/cheat-sheet>

La documentation a servi de référence pour les commandes Git utilisées pour voir les modifications faites au projet, ainsi que de créer et fusionner des branches.

**GeeksforGeeks.** *React - Apprendre React*

<https://www.geeksforgeeks.org/>

<https://www.geeksforgeeks.org/reactjs/reactjs-introduction/>

<https://www.geeksforgeeks.org/typescript/building-reusable-components-in-react-with-typescript-generics/>

La documentation React a aidé pour le développement de l'interface, plus spécifiquement pour la création des composantes réutilisables et des interations utilisateurs.

**React (Documentation officielle)** - *Apprendre React*

<https://react.dev/>

La documentation officielle de React a été une ressource essentielle puisque le projet est en React. Elle a été très utile pour tout ce qui était gestion d'état et la création de fonctions.

## Utilisation de l'intelligence artificielle

**Gemini 4 (Mode AI sur google)**

Gemini a été utilisé comme assistant de rechercher pour explorer les différentes pistes liées au composant *EventCalendar*, un calendrier interactif. Il a permis de trouver des solutions alternatives ne nécessitant pas l'utilisation d'API externes, mais plutôt l'utilisation de librairies comme *react-calendar* qui a été retenue dans le projet.

**Copilot (Edge)**

Copilot a été utilisé comme assistant de développement pour régler plusieurs problèmes liées aux micro services. Il a également été utilisé pour m'aider avec mes lacunes en CSS ainsi que pour l'intégration du backend simulé avec les pages que j'ai développé. Les suggesetions que Copilot m'a proposées ont été relues et vérifiés par de nombreuses compilations, des tests fonctionnels et des vérifications manuelles avant d'être gardés. Copilot a été utilisé comme outil d'assistance et n'a pas remplacé la validation du code par l'équipe.
