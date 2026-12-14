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


# Évaluation

### 1. Études préliminaires

Ce projet cherche à faciliter les interactions des membres avec la Fédération des astronomes amateurs du Québec (FAAQ). Celles-ci consistent en la gestion de leur compte et profil, la recherche de clubs, les abonnements, l'accès aux événements, la gestion de club, la gestion de fédération et la gestion de co-membres. Pour ce qui est l'analyse des besoins, il n'était pas nécessaire dans notre cas. Les besoins avaient déjà été bien établi par les étudiants précédents. Or, Massimo et moi on a été mis à continuer le début d'interface que Yassine avait commencé. Les besoins établis nous montrent l'importance de développer une interface intuitive, ainsi que les trois niveaux de privilèges: membre, club et fédération.

L'étude du système existant a permis de comprendre l'architecture de la plateforme. La plateforme utilise une architecture de plusieurs microservices, dont Cérès pour la gestion des clubs et abonnements, Chiron pour le traitement des opérations bancaires, Hauméa pour l'authentification et la gestion des comptes utilisateurs et Éris qui est le frontend ce dont on travaille pour ce projet. On a rencontré beaucoup de problèmes lors de la configuration de ces microservices localement et donc on s'est décidé sur une approche plus indépendante. Cette approche étant de développer l'interface et utiliser un environnement simulé afin de pouvoir tester les principaux scénarios sans avoir besoin de dépendre sur les microservices.

Pour ce projet, le développement de l'interface est réalisé en React et TypeScript. L'intégration prévue avec les services repose sur des clients générés à partir de contrats OpenAPI, et un backend simulé pour tester les fonctionnalités développées. De plus, l'API Geoapify a été intégrée afin de moderniser et de faciliter la saisie des adresses. Et puis, l'API de test de Moneris pour simuler les paiements faites sur la plateforme. 

### 2. Réalisation

> Présentez les principales **contributions réalisées durant le projet**.
>
> Selon la nature du projet, il peut s'agir par exemple :
>
> * de fonctionnalités développées ;
> * d'un prototype ou d'une preuve de concept ;
> * d'une architecture ou d'une infrastructure mise en place ;
> * d'un traitement ou d'une transformation de données ;
> * d'une API, d'un outil ou d'un service ;
> * d'une amélioration apportée à un système existant ;
> * d'une expérimentation technique ;
> * d'une démarche de conception ou de modélisation.
>
> Présentez les éléments les plus importants ainsi que les principaux choix ayant orienté leur réalisation.
>
> L'objectif est de montrer **ce qui a effectivement été accompli**, et non de dresser simplement la liste des tâches réalisées.


### 3. Évaluation

> Présentez comment vous avez **vérifié, testé, évalué ou validé** les résultats du projet.
>
> La forme de l'évaluation dépend fortement de la nature du projet. Elle peut notamment reposer sur :
>
> * des tests fonctionnels ou automatisés ;
> * des scénarios d'utilisation ;
> * des tests utilisateurs ;
> * des mesures de performance ;
> * l'analyse de données ou de résultats ;
> * une comparaison avec une solution existante ;
> * des expérimentations ;
> * une validation auprès du superviseur, d'utilisateurs ou d'un partenaire ;
> * l'étude de cas représentatifs.
>
> Présentez les principaux résultats obtenus et ce qu'ils permettent de conclure.
>
> Lorsque certaines réalisations n'ont pas pu être évaluées formellement, indiquez clairement **ce qui a pu être vérifié et ce qui reste à valider**.


### 4. Bilan

> Prenez du recul sur l'ensemble du projet.
>
> Présentez notamment :
>
> * les principales contributions du projet ;
> * les objectifs atteints, partiellement atteints ou non atteints ;
> * les forces et limites du résultat obtenu ;
> * les difficultés ou contraintes importantes rencontrées ;
> * les apprentissages techniques ou méthodologiques réalisés ;
> * les éléments qui mériteraient d'être poursuivis ou améliorés.
>
> Le bilan doit permettre de comprendre **où en est réellement le projet à la fin de la session**, ce qui a été appris et quelles seraient les prochaines étapes pertinentes.
