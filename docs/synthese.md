---
title: Synthèse
---

<style>
    @media screen and (min-width: 76em) {
        .md-sidebar--primary {
            display: none !important;
        }
    }
</style>

## Synthèse

# Évaluation

### 1. Études préliminaires

Ce projet cherche à faciliter les interactions des membres avec la Fédération des astronomes amateurs du Québec (FAAQ). Celles-ci consistent en la gestion de leur compte et profil, la recherche de clubs, les abonnements, l'accès aux événements, la gestion de club, la gestion de fédération et la gestion de co-membres. Pour ce qui est de l'analyse des besoins, il n'était pas nécessaire dans notre cas. Les besoins avaient déjà été bien établis par les étudiants précédents. Or, Massimo et moi on a été mis à continuer le début d'interface que Yassine avait commencé. Les besoins établis nous montrent l'importance de développer une interface intuitive, ainsi que les trois niveaux de privilèges: membre, club et fédération.

L'étude du système existant a permis de comprendre l'architecture de la plateforme. La plateforme utilise une architecture de plusieurs microservices, dont Cérès pour la gestion des clubs et abonnements, Chiron pour le traitement des opérations bancaires, Hauméa pour l'authentification et la gestion des comptes utilisateurs et Éris qui est le frontend, ce dont on travaille pour ce projet. On a rencontré beaucoup de problèmes lors de la configuration de ces microservices localement et donc on s'est décidé sur une approche plus indépendante. Cette approche étant de développer l'interface et d'utiliser un environnement simulé afin de pouvoir tester les principaux scénarios sans avoir besoin de dépendre des microservices.

Pour ce projet, le développement de l'interface est réalisé en React et TypeScript. L'intégration prévue avec les services repose sur des clients générés à partir de contrats OpenAPI, et un backend simulé pour tester les fonctionnalités développées. De plus, l'API Geoapify a été intégrée afin de moderniser et de faciliter la saisie des adresses. Et puis, l'API de test de Moneris pour simuler les paiements faits sur la plateforme. 

### 2. Réalisation

Le projet a permis de développer une plateforme web en ajoutant et en améliorant plusieurs fonctionnalités concentrées aux administrateurs de club et à la fédération. Ceci consiste en la réalisation des tableaux de bord qui permettent aux administrateurs d'accéder rapidement aux principales fonctionnalités de gestion. De plus, des interfaces de création et de modification de clubs, incluant la gestion d'informations du club, des coordonnées ainsi que l'adresse, ont été intégrées. Une autre fonctionnalité implémentée est la gestion des événements. Des interfaces permettant la création, la consultation et la modification des événements de la fédération par un calendrier interactif ont été développées. Ces fonctionnalités permettent aux administrateurs d'organiser et de gérer les activités offertes aux membres.

Plus récemment, afin de faciliter et d'améliorer l'expérience utilisateur, l'intégration de l'autocomplétion des adresses a été intégrée avec l'API Geoapify, dans les formulaires de clubs et d'événements. Cette intégration fait en sorte que l'utilisateur a seulement besoin de faire une saisie manuelle et les autres champs d'adresse se remplissent automatiquement.

Pour le développement, un backend simulé a été utilisé afin de fournir des données et de reproduire certaines opérations nécessaires à l'interface, qui sont normalement réalisées par les microservices. Cette approche a permis de continuer le développement et de présenter les fonctionnalités même quand tous les services ne sont pas disponibles localement. Évidemment, l'environnement simulé ne remplace pas la validation avec les services réels.

### 3. Évaluation

Les fonctionnalités développées ont été validées à l'aide de compilations et de scénarios manuels dans l'application avec l'environnement simulé. Ces vérifications confirment qu'un visiteur de la plateforme non authentifié est redirigé vers la page de connexion. Ceci dit, lorsqu'on a commencé le développement, on a dû omettre l'authentification afin de pouvoir travailler sur l'application. L'authentification a été remise lorsqu'on avait produit un backend simulé pour simuler les scénarios au complet. De ce qui concerne les scénarios comme créer un club et modifier un club et modifier les informations personnelles, les champs sont sauvegardés et relus par le backend simulé. Le flux de recherche de club et le paiement par Moneris sont également fonctionnels. 

À part quelques messages d'avertissement, il n'y a pas d'erreur qui empêche la compilation du frontend même avec les changements récents. On peut donc dire que notre frontend compile avec succès.

Bien évidemment, les vérifications avec l'environnement simulé ne confirment pas que tous les scénarios fonctionnent avec les microservices. Cependant, pendant la rencontre du 9 décembre, Marc nous a informés que nos implémentations marchaient bien de son bord.

### 4. Bilan

Ce projet a produit une plateforme web fonctionnelle pour montrer plusieurs besoins essentiels de la FAAQ. De plus, on a indépendamment produit un environnement simulé qui permet de développer et de tester les différents scénarios. Malgré les difficultés de configuration rencontrées avec les microservices, on a quand même pu contribuer au développement en utilisant des données et des services simulés.

Lors de la rencontre le 9 décembre, Marc nous a confirmé qu'il a ajouté nos branches de développement localement de son bord, et l'ensemble du projet fonctionne toujours sans aucun problème. Il nous a confirmé qu'il avait utilisé des fausses cartes de crédit afin de tester les paiements et que toutes les fonctionnalités implémentées marchaient bien.

Enfin, la FAAQ a maintenant une interface web fonctionnelle qui a les principales fonctionnalités pour que les membres, les clubs et la fédération puissent l'utiliser.
