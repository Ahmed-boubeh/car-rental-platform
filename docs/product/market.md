# Étude de marché — logiciels de gestion de location automobile

Ticket [#6](https://github.com/Ahmed-boubeh/car-rental-platform/issues/6) · 12 décembre 2026

Pour une agence marocaine de dix voitures, deux offres constituent des points de comparaison concrets. RentIQ affiche 150 MAD pour un mois. MyLocaFleet affiche 2 990 MAD pour un an au palier correspondant. Les contrats numériques figurent déjà dans les deux offres. La question à examiner avec les agences est de savoir où elles perdent encore du temps entre la réservation, la remise des clés et le règlement final. [RentIQ](https://cars.rentiq.ma/) · [MyLocaFleet](https://mylocafleet.com/)

## Périmètre des réservations au lancement

Pour le lancement au Maroc, l’agent saisit les demandes reçues par téléphone ou au comptoir, vérifie les disponibilités et confirme la réservation au client. La réservation en ligne en libre-service par le client est reportée après le MVP, sans date prévue. Cette décision de périmètre s’applique aux besoins fonctionnels (#8) et à la définition du MVP (#9).

## Matrice concurrentielle

L’échantillon comprend deux offres destinées au Maroc, un spécialiste automobile international et un logiciel international de location généraliste. Les montants reprennent les devises et périodes des éditeurs. Les fonctions sont déclaratives. La fiscalité, les frais de paiement et la qualité d’exécution restent à vérifier avant toute comparaison de coût complet.

| Marché et offre | Tarif public | Parcours et fonctions annoncés | Point à vérifier en démonstration | Source éditeur |
|---|---|---|---|---|
| Maroc · RentIQ | 150 MAD/mois par tranche entamée de 10 véhicules, utilisateurs illimités | Contrat PDF prérempli, caution, deuxième conducteur, lecture automatique des documents et signature à distance | Comment l’agent corrige-t-il une pièce mal lue avant la signature ? | [Offre et exemples de prix](https://cars.rentiq.ma/) |
| Maroc · MyLocaFleet | Starter à 1 990 MAD/an pour 1 à 7 voitures. Pro à 2 990 MAD/an pour 8 à 20 | Disponibilités, réservations, contrats français/arabe/anglais, suivi des paiements, maintenance et site de réservation | Une prolongation au comptoir signale-t-elle un conflit avec la prochaine réservation du véhicule ? | [Fonctions par forfait](https://mylocafleet.com/) |
| International · Renthub Software | Licence à 45 EUR/mois, plus 1 à 4 EUR par véhicule selon la flotte et les options | Planning, contrats et gestion de flotte. Prise en charge assistée et signature numérique proposées en modules | Quels modules et quel devis pour un état des lieux signé au départ et au retour ? | [Tarifs](https://www.renthubsoftware.com/en/car-rental-software-and-cloud-management/cloud-software-pricing-car-rental-management/) · [Modules](https://www.renthubsoftware.com/en/management-software-cloud-cloud-carrental/) |
| International · Booqable | Start à 35 USD/mois en mensuel ou 29 USD/mois en paiement annuel | Réservation en ligne, disponibilité, devis, contrats et factures. Le point de vente mobile figure en option | Comment rattacher kilométrage et dommages à un véhicule précis au retour ? | [Grille et options](https://booqable.com/pricing/) |

## Lacunes de l’étude et hypothèses à tester

| Ce qui reste inconnu | Hypothèse | Vérification proposée |
|---|---|---|
| Temps réellement consacré aux départs et aux retours | La double saisie entre téléphone, contrat et registre explique une partie des retards | Faire rejouer un départ puis un retour avec une réservation fictive. Compter les ressaisies et chronométrer chaque étape. |
| Fréquence et coût des conflits de disponibilité | Les prolongations tardives posent davantage de difficultés que la réservation initiale | Faire reconstituer le dernier conflit sans données nominatives. Identifier qui l’a détecté, quand et avec quelle conséquence. |
| Budget acceptable selon la taille du parc | Le passage à la tranche supérieure influence le choix d’abonnement des petites agences | Comparer les réactions à deux devis fictifs pour 10 et 11 voitures, à fonctions identiques. Recueillir le budget actuel et la préférence de facturation. |

Les pages commerciales renseignent sur l’offre disponible. La demande, les parts de marché, la fréquence des incidents et la disposition à payer restent à mesurer auprès des agences.

## Décisions ouvertes pour le cadrage

- **Segment initial (#7).** Interroger des responsables et des agents de comptoir dans des agences de tailles différentes avant de choisir la flotte cible.
- **Priorité opérationnelle (#8 et #9).** Comparer le temps perdu et la fréquence des incidents au départ, au retour et lors d’une prolongation avant de fixer le parcours prioritaire du MVP.
- **Tarification.** Arbitrer entre forfait d’agence et paliers de flotte après les entretiens. Les tarifs concurrents servent de repères pour ces échanges.
