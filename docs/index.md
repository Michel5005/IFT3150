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

Nous allons poursuivre le développement de la plateforme de gestion des membres de la FAAQ, en développant le frontend. De mon bord, je m'occuperais plus spécifiquement du côté admin, donc tout ce qui est question de gestion de privilèges, des clubs. L'interface doit permettre à un 

### Méthodologie

Sachant que le protoypage a déjà été conçue, la méthodologie qui sera utilisé est le suivant:

1. Analyse : Étudiez le backend Spring Boot existant, et analyse des demandes de la FAAQ
2. Développement avec le modèle Sprint : Développer de manière itérative rapides le backend et frontend, avec démonstration au superviseur et feedback à la fin d'une itération
3. Intégration continue : Envoie le code à la branche principale quand une tâche a été complétée
4. Documentation : Prendre en notes chaque décision prise tout au long du projet

### Validation et Évaluation

- Scénarios principales : Visitez chaque action possible (Inscription d'un membre, gestion de club, etc)
- Tests : Tests unitaires et d'intégration sur les interfaces ainsi que sur le backend
- Feedback utilisateurs : Rétroaction sur les prototypes présentées à chaque itérations par membres de la FAAQ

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
