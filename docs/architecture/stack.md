# ADR — Stack technique du MVP

**Statut** · Validée par le responsable du projet

**Ticket** · [#10](https://github.com/Ahmed-boubeh/car-rental-platform/issues/10)

**Date** · 12 décembre 2026

## Contexte

Le MVP vise une agence au Maroc. Il doit offrir des parcours simples en français et en arabe sur iOS, Android et Web. La même règle de disponibilité doit s’appliquer depuis tous les appareils. Le propriétaire configure les droits de chaque gérant dans son agence. La réservation en ligne par le client et l’exploitation de plusieurs agences sont prévues après le MVP. [Périmètre](../product/mvp.md)

## Choix retenus et alternatives

| Couche | Choix retenu | Alternative et compromis |
|---|---|---|
| Mobile | **React Native avec Expo** pour iOS et Android. TypeScript facilite le partage des types d’API et des libellés avec le Web. Expo documente la localisation et la disposition de droite à gauche. [Localisation Expo](https://docs.expo.dev/guides/localization/) | **Flutter** couvre aussi le mobile et le Web avec son outillage de traduction. Il introduit Dart et implique un autre mode de partage des contrats avec une API TypeScript. [Internationalisation Flutter](https://docs.flutter.dev/ui/internationalization) |
| Web | **Next.js avec TypeScript** pour une interface ordinateur adaptée au clavier, au planning et à l’impression. Prévoir une interface Web distincte et partager les contrats d’API, les libellés et les règles de formatage pertinentes. [Déploiement Next.js](https://nextjs.org/docs/app/guides/deploying-to-platforms) | **Expo Web** permet de mutualiser davantage de composants. Choix pertinent si un essai confirme que le planning, le clavier et l’impression sont satisfaisants sur ordinateur. |
| API | **NestJS avec TypeScript** et une API REST commune. Démarrer avec un monolithe modulaire. Garder les règles de réservation, de paiement et d’autorisation dans les modules métier. Les contrôles de droits sont appliqués côté serveur, pour l’agence et l’action concernées. [Guards NestJS](https://docs.nestjs.com/guards) | **Fastify seul** apporte une base plus légère. L’équipe doit alors établir elle-même l’organisation des modules et les conventions d’autorisation. |
| Données | **PostgreSQL avec Prisma**. PostgreSQL permet d’exprimer une contrainte de non-chevauchement pour un même véhicule. Prévoir une migration SQL versionnée si la contrainte choisie dépasse les capacités déclaratives de Prisma. [Intervalles et contraintes PostgreSQL](https://www.postgresql.org/docs/18/rangetypes.html) · [Migrations SQL personnalisées](https://www.prisma.io/docs/orm/v7/prisma-migrate/workflows/customizing-migrations) | **PostgreSQL avec SQL explicite** donne un contrôle direct sur contraintes et requêtes. Cela demande davantage de code de persistance et une gestion explicite des types. |

Organiser le code dans le monorepo existant, avec une application par surface et des modules métier dont les dépendances techniques restent aux frontières. Utiliser GitHub Actions pour les contrôles des PR. Les tickets #22 et #28 détailleront la CI et les contrôles de revue et de sécurité.

## Décisions pour le pilote

- Démarrer avec une seule agence et rattacher ses dossiers à cette agence. Les clients mobile et Web utilisent la même API.
- Laisser visibles les demandes en cours. Une réservation confirmée ou une immobilisation bloque le véhicule sur la période concernée. En cas de conflit, l’agent conserve sa saisie et peut choisir un autre véhicule ou d’autres dates.
- Attribuer un compte nominatif à chaque membre de l’équipe. Le propriétaire configure les droits du gérant action par action. L’API vérifie le droit à chaque opération protégée. Un droit retiré prend effet à la prochaine opération concernée.
- Recueillir les informations nécessaires au départ. Avant d’ajouter la conservation de copies de pièces, confirmer le besoin avec l’agence et définir qui peut y accéder et combien de temps les conserver.

## Coûts indicatifs

Ordres de grandeur en USD relevés le 12 décembre 2026 pour budgéter un pilote. Le choix du prestataire et l’achat de services restent à valider.

| Poste | Hypothèse de budget |
|---|---|
| Hébergement | **20 USD/mois de référence** pour deux petits services à 7 USD chacun (Next.js et API) et une instance PostgreSQL à 6 USD chez Render. Modèle de calcul pour un seul environnement. Vérifier la région, les sauvegardes, la capacité et les coûts de transfert, de stockage et de préproduction avant engagement. [Tarifs Render](https://render.com/pricing) |
| Builds mobiles | Expo EAS propose un quota gratuit de builds à priorité basse. Compter **19 USD/mois** si le forfait Starter devient nécessaire. [Plans et quotas Expo](https://docs.expo.dev/billing/plans/) · [Tarifs Expo](https://expo.dev/pricing) |
| Distribution sur les stores | **99 USD/an** pour l’Apple Developer Program et **25 USD une fois** pour Google Play Console, selon les conditions affichées. [Apple Developer Program](https://developer.apple.com/programs/) · [Google Play Console](https://support.google.com/googleplay/android-developer/answer/6112435?hl=en) |

Le chiffrage n’inclut pas le temps de travail, les taxes, le domaine ou les services optionnels. Le document ne fixe aucun fournisseur de production.

## Vérifications et décisions ouvertes

- **#11 et #13 · Architecture et API.** Définir les frontières des modules, le partage du contrat API et la réponse renvoyée lorsqu’une réservation entre en conflit.
- **#12 · Données.** Définir les intervalles bloquants et les migrations. Vérifier avec deux confirmations simultanées que PostgreSQL n’en accepte qu’une pour le même véhicule et la même période.
- **#14 · Droits et données.** Choisir le service de connexion et définir le modèle des permissions par agence. Prévoir les tests avec deux gérants ayant des droits différents et préciser le stockage, l’accès et la conservation des pièces.
- **#16 à #18 · Interface.** Vérifier le sens de lecture arabe, les dates, les montants, les immatriculations et un parcours de réservation réel sur mobile et Web. Tester au clavier le planning et l’impression du contrat depuis l’ordinateur.
- **#19 et #22 · Socle et CI.** Fixer les versions compatibles de Node.js, Expo, Next.js, NestJS, Prisma et PostgreSQL, puis documenter leur installation et les contrôles automatisés.

Choisir l’hébergeur du pilote après comparaison du coût complet, de la région de stockage et des possibilités de restauration des sauvegardes.
