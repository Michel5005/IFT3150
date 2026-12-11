---
title: Vue d'ensemble du projet
---

<style>
    @media screen and (min-width: 76em) {
        .md-sidebar--primary {
            display: none !important;
        }
    }
</style>

# Vue d'ensemble du projet

!!! info "Informations générales"
    **Session**: Automne 2026  
    **Auteur(s)**: Michel Vuu (20278607)  
    **Thème(s)**: Développement web  
    **Superviseur(s)**: Louis Edouard Lafontant Marc St-Pierre (Développeur) , Jasmin Robert (FAAQ)
    **Collaborateur(s):** Massimo Costarella-Serra

## Description du projet

Le projet vise à créer une interface utilisateur qui sera utilisée par la Fédération des astronomes amateurs du Québec (FAAQ). Le but est de créer une interface intuitive et intéressante pour les utilisateurs.

Pour l'instant, la FAAQ n'a qu'une page de connexion, les autres fonctionnalités de l'interface devront être créées dans le cadre du projet. Après le développement des différentes composantes, elles devront être présentées et approuvées par le comité de la FAAQ. Dans la version finale de l'interface, seules les pages et fonctionnalités qui ont été validées par le comité seront incluses.

### Contexte

Le projet se positionne dans un cadre organisationnel et technologique associé aux actions de la FAAQ. Ce projet vise à créer une interface qui facilite l'interaction avec les fonctionnalités et les informations fournies par l'organisation.

D'un point de vue technologique, le projet vise à concevoir une interface utilisateur répondant aux exigences de la FAAQ. L'accent est mis sur la facilité de navigation, la transparence de l'affichage de l'information et la convivialité de l'utilisateur. L'interface doit aussi s'adapter à l'environnement technologique déjà en place au sein de l'organisation.

En ce qui concerne l'aspect organisationnel, le projet a pour objectif de répondre à une demande spécifique de la FAAQ en proposant une interface qui simplifie l'accès à ses services ou ses instruments pour les utilisateurs visés.
              
### Problématique

La FAAQ compte 26 clubs membres, environ 2000 membres et plus de 1200 transactions annuelles. Présentement, elle utilise un système d'adhésion, WordPress avec des plugins, MailChimp et ARMember. Ces outils sont peu intégrés, dispersés et les mises à jour doivent être fait manuellement. Ceci entraîne des coûts élevés, des données qui se repètent, un service à la clientèle insuffisant ainsi qu'une gestion complexe. La FAAQ cherche donc une plateforme qui regrouperait la gestion des membres, des communications, des paiements, des inscriptions et des accès. Ceci permettrait de réduire les coûts, améliorer l'efficacité ainsi qu'offrir une experience meilleure et moderne aux utilisateurs

### Proposition et objectifs

La proposition vise à développer une interface utilisateur complète pour la FAAQ. En vue de ce projet, mes tâches consistent à développer les composantes nécessaires en React qui permettraient à un utilisateur de créer et modifier un club et de pouvoir créer des événements, ainsi qu'à peaufiner les dashboards club et fédération de sorte à faciliter l'utilisation de la plateforme et à afficher les informations pertinentes. 

L'interface doit permettre à l'utilisateur qui est administrateur d'un club de pouvoir modifier les informations du club. Ce même utilisateur devrait aussi pouvoir créer des événements à partir d'un calendrier interactif. Elle doit également permettre à un utilisateur ayant les privilèges de type fédération de créer un club et de lui aussi créer des événements à partir d'un calendrier interactif. Les événements doivent être modifiables et supprimables.

Les principaux objectifs sont donc de développer une interface intuitive, de faciliter l'utilisation des services qu'offre la plateforme.

### Méthodologie

Pour ce projet, le développement de la plateforme sera fait de manière itérative. Pour commencer, il faut identifier les besoins et les fonctionnalités nécessaires pour déterminer quelles composantes doivent être développées. Ces composantes seront ensuite développées en React. La priorité sera mise sur l'expérience utilisateur, sur la cohérence visuelle des différentes pages et sur le bon déroulement des fonctionnalités associées aux actions possibles d'un club et des événements.

Au cours du développement, les différentes composantes qui auront été développées pourront être présentées aux responsables du projet afin d'obtenir leurs avis et de faire des ajustements si nécessaire. Avant l'intégration des composantes dans la version définitive de l'interface, une vérification finale sera faite par le comité de la FAAQ.

### Validation et Évaluation

La validation et l'évaluation de l'interface et de ses composantes seront faites avec l'aide du comité de la FAAQ. Les pages et fonctionnalités développées seront montrées au comité pour donner des avis sur leur performance et s'ils correspondent bien aux besoins. Ces avis aideront à identifier les aspects qui ont besoin d'être améliorés ou refaits. Ensuite, des ajustements pourraient par la suite être faits sur l'interface en fonction des avis reçus.

## Échéancier (Pas Finale)

!!! info
    Le suivi complet est disponible dans la page [Suivi de projet](suivi.md).
    La synthese est disponible dans la page [Synthese](synthese.md).
    Les références sont disponible dans la page [Références](references.md).

| Activités                      | Début   |   Fin   | Livrable                            | Statut      |
|--------------------------------|---------|---------|-------------------------------------|-------------|
| Ouverture de projet             | 16 Septembre  | 18 Septembre  | Proposition de projet               | ✅ Terminé  |
| Études préliminaires            | 18 Septembre   | 23 Septembre  || ✅ Terminé |
| Mise en commun 1                | 30 Septembre   | 30 Septembre  || ✅ Terminé |
| Page Créer un club              | 30 Septembre   | 3 Octobre  || ✅ Terminé |
| Page Modifier un club           | 3 Octobre   | 13 Octobre  || ✅ Terminé |
| Composante Carte                | 2 Novembre   | 7 Novembre  || ✅ Terminé |
| Dashboard "Gestion du club"     | 2 Novembre   | 7 Novembre  || ✅ Terminé |
| Dashboard "Administration"      | 2 Novembre   | 7 Novembre  || ✅ Terminé |
| Mise en commun 2                | 7 Novembre   | 7 Novembre  || ✅ Terminé |
| Intégration du dashboard "Gestion du club" au dashboard club       | 8 Novembre   | 13 Novembre  || ✅ Terminé |
| Intégration du dashboard "Administration" au dashboard fédération     | 8 Novembre   | 13 Novembre  || ✅ Terminé |
| Amélioration de l'interface dashboard club              | 16 Novembre   | 19 Novembre  || ✅ Terminé |
| Amélioration de l'interface dashboard fédération        | 16 Novembre   | 19 Novembre  || ✅ Terminé |
| Composante calendrier pour la page événement       | 18 Novembre   | 19 Novembre  || ✅ Terminé |
| Page ClubEvenementPage          | 18 Novembre   | 19 Novembre  || ✅ Terminé |
| Page FederationEvenementPage    | 18 Novembre   | 19 Novembre  || ✅ Terminé |
| Mise en commun 3                | 27 Novembre   | 27 Novembre  || ✅ Terminé |
| Présentation + Rapport          | 17 Décembre  | 17 Décembre | Présentation + Rapport              | ⏳ À venir  |
