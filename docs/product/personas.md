# Profils utilisateurs des agences de location

Livrable du [ticket #7](https://github.com/Ahmed-boubeh/car-rental-platform/issues/7). Les profils et droits ci-dessous sont des hypothèses de travail à valider. Ils décrivent des responsabilités qui peuvent être cumulées par une même personne dans une petite agence.

Au lancement au Maroc, l’agent reçoit les demandes par téléphone ou au comptoir, vérifie la disponibilité du véhicule et confirme la réservation au client. La réservation en ligne en libre-service est reportée après le MVP. [Étude de marché](market.md#périmètre-des-réservations-au-lancement)

## Personas et besoins

| Profil | Objectif | Tâches courantes | Besoins |
|---|---|---|---|
| Propriétaire | Piloter l’activité et déléguer les opérations | Consulter le chiffre d’affaires, le taux d’occupation et les impayés. Attribuer les accès. | Vue synthétique des agences dont il a la charge, accès aux écarts de caisse et suivi des décisions sensibles. |
| Manager | Tenir les engagements de location malgré les changements de planning | Organiser les départs et retours, traiter les prolongations et immobiliser un véhicule indisponible. | Planning fiable, alertes de conflit, visibilité sur les prochaines remises de clés et possibilité de réaffecter un véhicule. |
| Agent de comptoir | Traiter une location de la demande jusqu’au retour | Saisir et confirmer la réservation, préparer le contrat, relever l’état du véhicule et enregistrer les encaissements reçus. | Accès rapide au dossier client et à la disponibilité, contrat prérempli et reprise des informations du départ au retour. |
| Comptable | Rapprocher les montants dus et encaissés | Contrôler les pièces, suivre les soldes, rapprocher les règlements et préparer les exports. | Référence commune entre location, pièce et règlement, distinction entre caution et paiement, traçabilité des corrections. |

## Droits proposés

Les droits s’appliquent aux agences attribuées à chaque utilisateur. En cas de cumul de rôles, l’agence attribue les droits correspondant aux responsabilités exercées. Les validations de remboursements et de corrections financières restent à arbitrer.

| Action | Propriétaire | Manager | Agent | Comptable |
|---|---|---|---|---|
| Attribuer les accès et leurs périmètres | Oui | — | — | — |
| Consulter le planning et les disponibilités | Oui | Oui | Oui | — |
| Saisir et confirmer une réservation | Via le rôle opérationnel attribué | Oui | Oui | — |
| Réaffecter ou immobiliser un véhicule | Via le rôle opérationnel attribué | Oui | Signaler le besoin | — |
| Préparer le contrat et enregistrer le départ ou le retour | Via le rôle opérationnel attribué | Oui | Oui | Consulter les pièces utiles |
| Enregistrer un encaissement ou une caution | Via le rôle opérationnel attribué | Oui | Oui | Consulter et rapprocher |
| Consulter les indicateurs financiers | Vue de pilotage | Vue de son périmètre | Solde du dossier traité | Vue de rapprochement |
| Exporter les données comptables | Oui | — | — | Oui |

« — » indique un droit non proposé pour ce rôle. Les documents d’identité et les photos d’état des lieux sont réservés aux personnes qui en ont besoin pour traiter une location ou un incident.

## Scénarios de validation

- **Prolongation.** Un client appelle pour garder le véhicule un jour de plus. L’agent vérifie le planning. En cas de conflit, le manager décide si une réaffectation est possible avant que l’agent confirme.
- **Retour et rapprochement.** L’agent enregistre l’état du véhicule, le règlement reçu et le sort de la caution. Le comptable doit pouvoir reconstituer les mouvements à partir du dossier et de ses pièces.
- **Cumul de rôles.** Dans une petite agence, le propriétaire tient aussi le comptoir. Vérifier s’il peut gérer la location et préparer la clôture de caisse avec les droits attribués, puis préciser qui contrôle les écarts.

## Décisions à valider

- Dans quelles agences le propriétaire tient-il aussi le comptoir et qui le remplace en son absence ?
- Quels écarts l’agent peut-il corriger seul ? Qui valide une remise, une annulation, un remboursement ou une retenue sur caution ?
- Le comptable doit-il accéder à plusieurs agences et quels champs faut-il inclure dans ses exports ?
- Lorsqu’un véhicule change d’agence, qui peut modifier son affectation et qui doit en être informé ?

Le document a fait l’objet d’une relecture de cohérence. La validation des besoins et des droits par le responsable du projet reste attendue. Les scénarios peuvent être vérifiés avec des dossiers fictifs.
