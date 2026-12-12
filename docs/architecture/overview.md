# Architecture logicielle du MVP

**Statut** · Principes validés par le responsable du projet

**Ticket** · [#11](https://github.com/Ahmed-boubeh/car-rental-platform/issues/11)

Le MVP couvre une agence de location au Maroc. L’équipe reçoit les demandes, saisit les réservations et traite les départs et retours depuis un téléphone iOS ou Android ou depuis le Web. Le propriétaire configure les droits de chaque gérant. Les deux interfaces sont disponibles en français et en arabe, avec une disposition de droite à gauche en arabe. [Périmètre du MVP](../product/mvp.md) · [Stack validée](stack.md)

## Applications et déploiement

```mermaid
flowchart LR
    equipe["Équipe de l’agence"]
    mobile["Mobile iOS et Android · Expo"]
    web["Web sur ordinateur · Next.js"]
    api["API REST · NestJS"]
    db[("PostgreSQL")]

    equipe --> mobile
    equipe --> web
    mobile -->|"HTTPS"| api
    web -->|"HTTPS"| api
    api -->|"Persistance via Prisma"| db
```

- `apps/mobile` contient l’interface Expo iOS et Android. `apps/web` contient l’interface Next.js, avec les interactions clavier, le planning et l’impression sur ordinateur. Les deux s’appuient sur l’API pour les opérations métier.
- `apps/api` contient une seule application NestJS déployable, organisée en modules métier. Elle contrôle les droits et la disponibilité avant d’enregistrer une opération. Elle seule accède à PostgreSQL pour les opérations des utilisateurs.
- `packages/` accueille les éléments réellement partagés, par exemple le client d’API typé et le formatage des dates et montants. Le contrat API définit les échanges. Chaque interface adapte la présentation à son écran et traduit les messages issus des codes d’erreur.
- Le pilote prévoit deux services applicatifs, Web et API, et une base PostgreSQL accessible depuis l’API. La procédure de déploiement applique les migrations versionnées. Les builds mobiles sont distribués séparément et communiquent avec la même API. Les paramètres et secrets sont fournis par l’environnement. L’hébergeur et la stratégie de restauration restent à valider.

## Frontières des modules

Le découpage suivant propose un responsable pour chaque écriture. Un module passe par les cas d’usage du module responsable pour modifier ses données.

| Module | Données et opérations dont il est responsable | Dépendances métier autorisées |
|---|---|---|
| Agence et accès | Agence attribuée au compte, rôles, droits délégués et révocation. Le propriétaire règle les droits des gérants. | Service d’identité derrière un adaptateur, à définir au #14. Les autres modules reçoivent le contexte de l’agence et vérifient la permission de l’action. |
| Parc | Fiches véhicules, statut du parc, historique de maintenance et immobilisations. Signale les dossiers touchés lorsqu’un véhicule devient indisponible. | Disponibilité pour enregistrer ou lever une période d’immobilisation. |
| Clients | Fiches clients, conducteurs et informations utiles au départ. | Agence et accès pour limiter la lecture et les modifications au périmètre autorisé. |
| Disponibilité | Occupation des véhicules et contrôle des conflits entre demandes de confirmation, prolongations et immobilisations. | Références de véhicule et de période fournies par les cas d’usage appelants. Aucun appel à ces modules pendant le contrôle. |
| Locations | Demandes, réservations, contrats, départs, prolongations et retours réels. | Clients et Parc pour lire les éléments nécessaires. Disponibilité pour confirmer ou modifier une occupation. |
| Règlements | Paiements, cautions, remboursements, retenues et historique de leurs motifs. Distingue le retour physique du règlement financier. | Locations pour retrouver le dossier et les montants convenus. |

Les cas d’usage qui touchent plusieurs modules coordonnent leurs écritures dans une même transaction quand elles doivent réussir ensemble. Une confirmation de réservation et son occupation appartiennent à la même transaction. Le planning peut afficher qu’un véhicule est indisponible tout en signalant les réservations déjà confirmées à traiter. Cela permet de gérer un blocage urgent sans annuler automatiquement les dossiers concernés.

## Couches et sens des dépendances

```mermaid
flowchart LR
    http["Présentation · contrôleurs REST"] --> usage["Application · cas d’usage"]
    usage --> domain["Domaine · règles métier"]
    usage --> ports["Interfaces de persistance et de services"]
    infra["Infrastructure · Prisma et services externes"] --> ports
    infra --> db[("PostgreSQL")]
```

- Les **contrôleurs REST** valident la forme des entrées, transmettent le contexte de requête et traduisent les résultats en réponses HTTP.
- Les **cas d’usage** vérifient le droit requis pour l’agence avant l’opération, orchestrent les modules et délimitent les transactions.
- Le **domaine** porte les règles métier, comme la confirmation d’une demande ou la distinction entre solde et caution. Il peut être testé sans NestJS ou PostgreSQL.
- L’**infrastructure** implémente les interfaces dont les cas d’usage ont besoin. Les adaptateurs utilisent Prisma ou les services externes choisis.

## Exemple de confirmation d’une réservation

```mermaid
sequenceDiagram
    actor Agent
    participant UI as Mobile ou Web
    participant API as API NestJS
    participant DB as PostgreSQL
    Agent->>UI: Confirme le véhicule et les dates
    UI->>API: Demande de confirmation
    API->>API: Vérifie l’agence et le droit de confirmer
    API->>DB: Tentative de confirmation et d’occupation dans une transaction
    alt Véhicule disponible
        DB-->>API: Transaction validée
        API-->>UI: Réservation confirmée
    else Chevauchement avec une autre occupation
        DB-->>API: Conflit, transaction annulée
        API-->>UI: Conflit de disponibilité
        UI-->>Agent: Propose de changer le véhicule ou les dates
    end
```

La vérification affichée dans le planning guide le choix. La confirmation fait un nouveau contrôle au moment de l’écriture. Le test du #12 doit vérifier que deux confirmations simultanées pour le même véhicule sur des périodes qui se chevauchent aboutissent à une seule réservation confirmée. Le test du #14 doit vérifier qu’un gérant privé d’un droit ne peut plus l’exercer lors de sa prochaine action.

## Exigences de sécurité et de fiabilité du pilote

- **Comptes.** Prévoir un compte nominatif par personne et une double authentification obligatoire pour le propriétaire.
- **Droits.** L’API refuse toute opération protégée si la permission requise manque ou si le dossier relève d’une autre agence. Le propriétaire seul configure les droits des gérants. Un gérant ne peut pas étendre ses propres droits. Le retrait d’un droit s’applique dès la prochaine action protégée.
- **Pièces client et journal.** Collecter les informations nécessaires à la location. Valider avec l’agence le besoin de conserver des copies de pièces, les personnes habilitées et la durée de conservation. Journaliser les changements de droits, les annulations, les remboursements et les retenues sur caution avec l’auteur, la date et le motif quand il est requis. Garder les copies de pièces et les secrets hors des journaux.
- **Réservations.** PostgreSQL empêche le chevauchement de deux réservations confirmées pour un même véhicule. Une immobilisation urgente bloque les nouvelles confirmations et signale au gérant les réservations confirmées à traiter.
- **Reprise et restauration.** Lorsqu’un client API renvoie la même opération de confirmation après une coupure, restituer le résultat de la première opération sans enregistrer une seconde réservation. Vérifier qu’une sauvegarde peut être restaurée dans un environnement de test avant le pilote.

## Décisions à examiner dans les tickets suivants

- **#12 · Modèle de données.** Préciser le mécanisme qui protège la confirmation simultanée, les bornes des périodes et le traitement d’une immobilisation urgente qui recoupe une réservation existante.
- **#13 · Contrats API.** Fixer le format des codes d’erreur et des données du planning. Définir comment reconnaître une confirmation rejouée et restituer son résultat.
- **#14 · Sécurité.** Choisir le service de connexion, modéliser les permissions par agence et définir le circuit des pièces client avec l’agence.
- **#19, #21 et #22 · Socle, environnements et CI.** Fixer les versions et la configuration des environnements. Valider l’hébergement, les migrations, les sauvegardes et l’exercice de restauration avant la mise en service.
