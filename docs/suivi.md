---
title: Suivi du projet
---

<style>
    @media screen and (min-width: 76em) {
        .md-sidebar--primary {
            display: none !important;
        }
    }
</style>

# Suivi de projet

> :bulb: Cette page documente l’évolution du projet dans le temps.
> Elle sert à rendre visibles les décisions, ajustements et apprentissages.
> Les entrées peuvent être hebdomadaires ou bi-hebdomadaires.  
> N'oubliez pas d’effacer ou de mettre en commentaires les notes (`>`) avant la remise finale.

---

## Semaine 16-22 août
- Confirmation par courriel du projet par Louis

## Semaine 13-19 septembre
- Première rencontre avec l'équipe de la FAAQ et Louis pour clarifier la charge de travail et le mandat
- Configuration de ma clé SSH
- Signature du contrat et conditions générales
- Acceptation de ma clé SSH par la FAAQ
- Installation des microservices localement (Sans succès)

## Semaine 20-26 septembre
- Étude du code de Éris (Frontend)
- Vérification des architectures en local --> (Trop d'erreurs de compilation)
- Rencontre avec l'équipe de la FAAQ
- Configuration des microservices (Sans succès)

## Semaine 27 septembre - 2 octobre
- Vérification de setup avec Massimo
- Résoudre problèmes de setup
- Mise en commun
- Meeting avec Louis pour potentiellement changer de projet
- Configuration des microservices (Sans succès)

## Semaine 4-10 octobre
- Commencement des pages Création d'un club, Modifier un club
- Rencontre avec l'équipe de la FAAQ

## Semaine 11-17 octobre
- Rencontre avec l'équipe de la FAAQ
- Complétion des pages Création d'un club, Modifier un club

## Semaine 18-24 octobre (Semaine de lecture)
- Rencontre avec l'équipe de la FAAQ (prochaines étapes)
- Rencontre avec Louis (Suivi du projet)
- Début du travail sur les menus

## Semaine 25-31 octobre (Semaine d'examen)
- Modification des pages CreationClubPage et ModifierClubPage en fonction du feedback de Marc
- Tester sauvegarde après la création d'un club (Mock réponse avec LocalStorage pour voir si payload est bien reçu)

## Semaine 1-7 novembre 
- Implémentation des dashboards Gestion du club et Administration
- Rencontre avec l'équipe de la FAAQ
- Mise en commune 2 (<a href="miseencommune2.pdf" download="miseencommune2.pdf">Télécharger le PDF</a>)

## Semaine 8-14 novembre
- Intégration des dashboards Gestion du club et Administration comme élément des dashboards Club et Fédération
- Rencontre avec l'équipe de la FAAQ (Annulé)

## Semaine 15-21 novembre
- Création d'un composant pour la page événement
- Création et completion des pages événements pour club et fédération
- Amélioration des dashboards club et fédération
- Rencontre avec l'équipe de la FAAQ

## Semaine 22-28 novembre
- Ajout de comptes avec privilège club et privilège fédération dans mock du backend
- Rencontre avec l'équipe de la FAAQ
- Mise en commune 3 (<a href="miseencommune3.pdf" download="miseencommune3.pdf">Télécharger le PDF</a>)

## Semaine 29 novembre - 5 décembre
- Amélioration des pages d'événements (Calendrier plus grand, événements plus lisibles, max d'événements afficher/jour maintenant à 3)
- Configuration du mock backend avec les pages d'événements et création et modifier club
- Ajout de ce que j'ai fait au github
- Rencontre avec l'équipe de la FAAQ (absent)

## Semaine 6-12 décembre
- Finir site de suivi, références et synthèse
- Finaliser la présentation finale
- Finaliser le rapport

## Semaine 13-19 décembre
- Présentation finale (17 décembre à 11h)
- Remise du rapport finale

## Objectifs de la période
- Clarifier la problématique
- Explorer les solutions existantes
- Produire un premier prototype conceptuel

### Travail réalisé
- Page CreationClubPage : Page pour créer un club
- Page ModifierClubPage : Page pour modifier un club
- Dashboard Gestion du club (Intégré à la page de dashboard club)
- Dashboard Administration (Intégré à la page de dashboard fédération)
- Composante Carte : Regroupe des actions fesables dans des cartes ("tuiles") qui contient des redirections à des pages
- Page ClubEvenementPage : Page qui permet de créer/modifier/supprimer un événement qui apparaît sur un calendrier
- Page FederationEvenementPage : Page qui permet de créer/modifier/supprimer un événement qui apparaît sur un calendrier
- Composante EventCalendar : Composante calendrier de la page événement (Interaction possible avec la composante)
- Configuration du backend mock avec les pages faites plus haut 

### Décisions et ajustements
- Abandon de rouler tous les microservices en même temps (Trop complexe)
- Bypass le login afin de pouvoir développer l'interface sans avoir le backend
- Possiblement changer de projet en fonction de la méthode de travail choisie par la FAAQ
- Utiliser un backend mock afin de tester l'interface

### Difficultés rencontrées
- Problème de configurations des microservices
- Difficulté avec rouler les microservices à cause d'erreurs de compilation
- Difficile de communiquer avec la FAAQ
- Problème avec imports d'API (résolu)
