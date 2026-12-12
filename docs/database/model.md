# Modèle de données du MVP

**Statut** · Proposition soumise à validation

**Ticket** · [#12](https://github.com/Ahmed-boubeh/car-rental-platform/issues/12)

Le pilote utilise une seule agence. Le modèle rattache chaque dossier à cette agence au sein d’une organisation, afin de préparer la séparation des données à mesure que le produit évolue. Les réservations sont saisies par l’équipe. [Périmètre du MVP](../product/mvp.md) · [Architecture validée au #11, PR en attente de fusion](https://github.com/Ahmed-boubeh/car-rental-platform/pull/33/files)

## Entités et relations

```mermaid
erDiagram
    ORGANISATION ||--|{ AGENCE : regroupe
    COMPTE ||--o{ ACCES_AGENCE : utilise
    AGENCE ||--o{ ACCES_AGENCE : attribue
    ACCES_AGENCE ||--o{ DROIT_GERANT : porte
    AGENCE ||--o{ VEHICULE : exploite
    AGENCE ||--o{ CLIENT : enregistre
    VEHICULE ||--o{ IMMOBILISATION : subit
    CLIENT ||--o{ RESERVATION : demande
    VEHICULE ||--o{ RESERVATION : est_affecte
    RESERVATION ||--o| OCCUPATION : bloque
    RESERVATION ||--o| LOCATION : donne_lieu
    LOCATION ||--o{ CONTRAT : documente
    LOCATION ||--o{ MOUVEMENT_REGLEMENT : encaisse
    LOCATION ||--o{ MOUVEMENT_CAUTION : garantit
```

| Entité | Données et règles proposées |
|---|---|
| Organisation et agence | L’organisation représente l’activité du propriétaire. L’agence porte le parc, les dossiers et ses paramètres de préparation. |
| Compte, accès agence et droit gérant | Un compte peut avoir un accès par agence. L’accès porte le rôle et son état actif ou révoqué. Chaque délégation à un gérant nomme une action et reste limitée à son agence. Le propriétaire décide des droits attribués. |
| Véhicule et immobilisation | Une fiche véhicule porte son immatriculation, le kilométrage et son statut de parc. Une immobilisation porte le véhicule, la période, le motif et l’auteur. La remise en service clôt le blocage. L’historique reste consultable après le retrait d’un véhicule du parc. |
| Client | La fiche contient les coordonnées et les références nécessaires au dossier. Un nom ou un numéro de téléphone partagé peut déclencher une vérification de doublon. Les données à conserver et le traitement des copies de pièces sont à préciser au #14. |
| Réservation et occupation | La réservation conserve le client, le véhicule, les dates prévues, le prix en MAD, le statut et le motif d’une annulation. L’occupation matérialise le créneau bloquant d’une réservation confirmée. |
| Location et contrat | La location peut être ouverte dès la confirmation pour préparer le contrat et recevoir un acompte. Elle conserve les heures, kilométrages et états réels de départ et de retour, distincts des valeurs prévues. Le contrat conserve une version des conditions convenues pour pouvoir relire ce qui a été signé. Un retour peut être enregistré avec un solde encore dû. |
| Mouvements de règlement et de caution | Enregistrer des montants exacts en centimes de MAD, le sens, la date, le mode et l’auteur. Calculer le solde de location à partir du montant dû et des mouvements de règlement. Les versements et restitutions de caution ont leur propre historique. Une correction autorisée crée une contre-écriture datée et motivée qui référence le mouvement d’origine. |

## Isolation des agences

Porter un identifiant d’agence obligatoire sur chaque donnée métier. Chaque table référencée expose une clé unique sur la paire « agence, identifiant ». Une réservation référence son véhicule et son client par ces paires. Appliquer le même principe à l’occupation, à la location, au contrat, aux mouvements et à l’auteur lorsqu’il est enregistré comme membre de l’agence. Une occupation référence aussi le véhicule affecté à sa réservation, pour empêcher une divergence entre la fiche et le blocage.

L’API déduit l’agence du compte authentifié et de son accès actif. Elle filtre les lectures et vérifie le droit requis avant toute opération. Les clés étrangères composées protègent la cohérence des liens enregistrés. Pour vérifier l’isolation dès le pilote, utiliser deux agences fictives dans les tests.

## Disponibilité et écritures concurrentes

1. Stocker les instants avec fuseau horaire dans PostgreSQL et saisir et afficher les horaires de l’agence dans le fuseau `Africa/Casablanca`. L’occupation utilise une plage `tstzrange` de type `[départ, retour prévu + temps de préparation)`. Vérifier que le départ précède le retour et que la marge est positive ou nulle. Deux créneaux peuvent se toucher si aucun temps de préparation ne les sépare.
2. Mettre une contrainte d’exclusion GiST sur les occupations actives, avec égalité sur l’agence et le véhicule et chevauchement sur la plage. Prévoir `btree_gist` et une migration SQL versionnée pour cette contrainte. Une demande en cours ne crée aucune occupation. Une annulation libère l’occupation dans la même transaction que le changement de statut et conserve son historique. [Contraintes d’exclusion PostgreSQL](https://www.postgresql.org/docs/18/rangetypes.html#RANGETYPES-CONSTRAINT)
3. Sérialiser les écritures de disponibilité par véhicule. Sous `READ COMMITTED`, verrouiller d’abord la ligne véhicule, puis consulter les immobilisations actives dans une nouvelle requête avant d’inscrire ou de modifier une occupation. Une réaffectation verrouille les deux véhicules dans un ordre stable. Garder la confirmation, le changement de dates ou de véhicule et l’écriture de l’occupation dans une seule transaction. [Verrous de ligne](https://www.postgresql.org/docs/18/explicit-locking.html#LOCKING-ROWS) · [Isolation des transactions](https://www.postgresql.org/docs/18/transaction-iso.html#XACT-READ-COMMITTED)
4. Enregistrer l’immobilisation urgente sous le même verrou, dans une table distincte. Si l’immobilisation arrive en premier, une confirmation sur la période échoue. Si une confirmation arrive en premier, l’immobilisation est enregistrée et le planning signale la réservation touchée au gérant. Un retour tardif garde la location active et signale le prochain départ sans réécrire les dates convenues. Sous le même verrou véhicule, vérifier au départ réel qu’aucune autre location de ce véhicule n’a un départ enregistré et un retour encore absent, et qu’aucune immobilisation ne s’applique. Un index unique partiel sur les locations ainsi ouvertes peut renforcer cet invariant en base.

## Vérifications prévues

| Scénario | Résultat attendu |
|---|---|
| Deux connexions confirment des périodes qui se chevauchent sur le même véhicule | Une seule confirmation et une seule occupation existent. L’autre demande conserve son état antérieur. |
| Créneaux contigus, puis ajout d’une marge | Les créneaux contigus passent avec une marge nulle. La marge rejette le créneau qui empiète sur la préparation. Une plage vide ou inversée est refusée. |
| Prolongation en conflit ou annulation autorisée | La prolongation en conflit laisse le créneau initial intact. L’annulation libère uniquement le créneau du dossier annulé. |
| Blocage urgent et confirmation en concurrence | Vérifier les deux ordres possibles. Le blocage reste actif, toute confirmation déjà enregistrée reste visible et les nouvelles confirmations qui se chevauchent sont refusées. |
| Association croisée entre deux agences fictives | La base rejette le lien entre une réservation et un véhicule, un client ou un mouvement d’une autre agence. L’API refuse aussi la lecture hors agence. |
| Retour tardif, paiements fractionnés et caution | Le départ suivant est refusé tant que le véhicule est sorti ou immobilisé. Le retour reste enregistrable avec un solde dû. Deux versements réduisent le solde. La caution et sa restitution ne le modifient pas. Une correction conserve le mouvement d’origine. |

Ces scénarios sont des critères de vérification pour l’implémentation et seront à exécuter sur PostgreSQL, avec deux connexions distinctes pour la concurrence.

## Points à trancher

- Confirmer les événements qui libèrent une occupation après le retour réel et la façon de calculer le temps de préparation après une prolongation ou un retour anticipé.
- Préciser au #13 la clé qui permet de reconnaître une confirmation rejouée et de renvoyer le premier résultat sans créer de doublon.
- Confirmer au #14 la conservation des pièces, les droits d’accès et les éléments à journaliser pour une correction financière.
- Vérifier que l’environnement de déploiement permet `btree_gist` et tester la migration avec Prisma avant l’installation du schéma.
