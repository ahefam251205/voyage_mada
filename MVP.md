📄 MVP.md — Voyage Mada
1. Présentation du MVP

Nom du projet : Voyage Mada
Type : Application web (MVP)
Zone : Madagascar
Objectif du MVP :

Mettre en place une première version fonctionnelle permettant la réservation de voyages inter-régionaux et leur gestion par les coopératives.

Le MVP ne cherche pas à être complet ni parfait.
Il vise à valider l’idée, le fonctionnement technique et l’utilité réelle du service.

2. Objectifs principaux du MVP

Permettre aux voyageurs de consulter les trajets disponibles

Permettre la réservation simple d’un voyage

Permettre aux agents de gérer et valider les réservations

Réduire les appels téléphoniques et la gestion manuelle

Tester le projet avec une ou deux coopératives réelles

3. Utilisateurs du MVP
3.1 Client / Voyageur

Consulte les trajets

Effectue une réservation

Suit l’état de sa réservation

3.2 Agent / Coopérative

Gère les trajets

Consulte les réservations

Valide ou refuse les réservations

4. Fonctionnalités INCLUSES dans le MVP
4.1 Authentification

Inscription client

Connexion client

Connexion agent

Gestion des rôles (client / agent)

Déconnexion

4.2 Côté Client

Voir la liste des trajets disponibles

Filtrer par ville de départ et d’arrivée

Voir les détails d’un trajet (date, heure, places)

Réserver une place

Voir ses réservations

Voir le statut : en attente / validée / refusée

4.3 Côté Agent

Tableau de bord simple

Ajouter / modifier / supprimer un trajet

Voir les réservations par trajet

Valider ou refuser une réservation

Voir le nombre de places restantes

5. Fonctionnalités EXCLUSES du MVP (plus tard)

Ces fonctionnalités ne sont PAS développées dans le MVP :

Paiement en ligne (MVola, Orange Money, etc.)

Application mobile Flutter

Notifications SMS automatiques

Géolocalisation

Chat client–agent

Publicités et partenariats

Gestion avancée des statistiques

Multi-langue

6. Règles de gestion importantes

Une réservation ne devient valide qu’après validation par un agent

Un client ne peut réserver qu’un nombre limité de places

Un trajet ne peut pas dépasser la capacité du bus

Un agent ne peut gérer que les trajets de sa coopérative

Un client ne peut voir que ses propres réservations

7. Contraintes techniques du MVP

Backend : PHP (API simple)

Base de données : MySQL

Frontend agent : HTML / CSS / Bootstrap

Sécurité :

mots de passe hashés

requêtes préparées (PDO)

contrôle des accès

Environnement :

XAMPP en local

serveur Linux en production

8. Critères de réussite du MVP

Le MVP est considéré comme réussi si :

Un client peut réserver un trajet sans erreur

Un agent peut valider une réservation

Les places sont correctement mises à jour

Aucune donnée critique n’est exposée

Le système fonctionne sur une connexion limitée

9. Évolutions prévues après le MVP

Intégration des paiements mobiles

Application mobile Android

Notifications SMS

Partenariats avec plusieurs coopératives

Extension vers hôtels et colis

10. Conclusion

Ce MVP constitue la fondation technique et fonctionnelle du projet Voyage Mada.
Il permet de tester l’idée sur le terrain, d’améliorer le produit et de préparer une montée en charge progressive.
