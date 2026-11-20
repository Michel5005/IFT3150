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
    **Superviseur(s)**: Louis Edouard Lafontant 
    **Collaborateur(s):** Massimo Costarella-Serra, Marc St-Pierre, Jasmin Robert

## Description du projet

> :bulb: N'oubliez pas d'effacer ou mettre en commentaires les notes (`>`) en début de section

### Contexte

La Fédération des astronomes amateurs du Québec (FAAQ) regroupe 26 clubs et environ 2000 membres au Québec. Afin de gérer ses adhésions, ses paiements, ses communications et l'accès à ces services, elle utilise présentement des méthodes obsolètes, qui rend la maintenance difficile. La conception d'un backend Spring Boot a déjà été commencée par la FAAQ. Cependant, le frontend reste complètement à concevoir et à développer. Ce projet s'inscrit dans un chantier réel et actif, où l'équipe contribuera au backend et au frontend.

Le backend Spring Boot est une architecture en micro services, c'est-à-dire que le backend est découpé est plusieurs petits services autonomes tel que chacun est en charge d'une fonction spécifique ainsi que sa propre base de données.

L'architecture est le suivant:

<img width="616" height="264" alt="image" src="https://github.com/user-attachments/assets/b0d16184-1ec3-4c47-8162-a658e6af21df" />

Éris: Frontend React. Responsable de récolter des données et de les soumettre aux services.

Hauméa: Responsable de la sécurité, c'est-à-dire gestion de l'authentification et la vérification des jetons d'accès. Selon la requête faite, elle redirige la requête vers les services pertinents.

Cérès: Responsable des fonctionnalités affaires, c'est-à-dire la gestion des clubs, membres, abonnements, etc. Sa base de données ne contient ni numéro de carte de crédit ni mot de passe. Seule Hauméa peut utiliser les ressources de Cérès. 

Chiron: Responsable des données et transactions bancaires. Sa base de données ne contient pas de numéro de carte en clair, mais plutôt un jeton que le service bancaire nous donnera quand viendra la vérification de la carte de crédit
              
### Problématique

La FAAQ compte 26 clubs membres, environ 2000 membres et plus de 1200 transactions annuelles. Présentement, elle utilise un système d'adhésion, WordPress avec des plugins, MailChimp et ARMember. Ces outils sont peu intégrés, dispersés et les mises à jour doivent être fait manuellement. Ceci entraîne des coûts élevés, des données qui se repètent, un service à la clientèle insuffisant ainsi qu'une gestion complexe. La FAAQ cherche donc une plateforme qui regrouperait la gestion des membres, des communications, des paiements, des inscriptions et des accès. Ceci permettrait de réduire les coûts, améliorer l'efficacité ainsi qu'offrir une experience meilleure et moderne aux utilisateurs

### Proposition et objectifs

Nous allons poursuivre le développement de la plateforme de gestion des membres de la FAAQ, en développant le frontend. De mon bord, je m'occuperais plus spécifiquement du côté admin, donc tout ce qui est question de gestion de privilèges, des clubs.

Objectifs

1. Comprendre l'architecture microservices Spring Boot déjà envisagée par la FAAQ
2. Consolider et poursuivre le développement de certaines composantes
3. Concevoir et développer le frontend de la plateforme
4. Relier les interfaces aux services backend
5. Documenter les choix de conception et les décisions techniques
6. Produire un prototype fonctionnel exploitable qui couvre la gestion des membres, des familles, des clubs, des abonnements et des privilèges d'accès et des paiments/reçus
7. (Bonus) Intégration avec le site WordPress actuel de la FAAQ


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
| Mise en commun 3                | 27 Novembre   | 27 Novembre  || ⏳ À venir |
| Présentation + Rapport          | 30 Novembre  | 4 Décembre | Présentation + Rapport              | ⏳ À venir  |
