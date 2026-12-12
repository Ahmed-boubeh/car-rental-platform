# Profils utilisateurs des agences de location

Livrable du [ticket #7](https://github.com/Ahmed-boubeh/car-rental-platform/issues/7). Le MVP couvre une seule agence. Les rôles actifs sont le propriétaire, le gérant et l’agent de comptoir. Le rôle de comptable, les exports dédiés à ce rôle et les transferts de véhicules entre agences sont reportés.

Au lancement au Maroc, l’agent reçoit les demandes par téléphone ou au comptoir, vérifie la disponibilité du véhicule et confirme la réservation au client. La réservation en ligne en libre-service est reportée après le MVP. [Étude de marché](market.md#périmètre-des-réservations-au-lancement)

## Personas et besoins

| Profil | Objectif | Tâches courantes | Besoins |
|---|---|---|---|
| Propriétaire | Piloter l’activité et déléguer les opérations | Consulter le chiffre d’affaires, le taux d’occupation et les impayés. Attribuer les accès. | Vue synthétique de l’agence, accès aux écarts de caisse et suivi des décisions sensibles. |
| Gérant | Tenir les engagements de location malgré les changements de planning | Organiser les départs et retours, traiter les prolongations et immobiliser un véhicule indisponible. | Planning fiable, alertes de conflit, visibilité sur les prochaines remises de clés et possibilité de réaffecter un véhicule. |
| Agent de comptoir | Traiter une location de la demande jusqu’au retour | Saisir et confirmer la réservation, préparer le contrat, relever l’état du véhicule et enregistrer les encaissements reçus. | Accès rapide au dossier client et à la disponibilité, contrat prérempli et reprise des informations du départ au retour. |

## Droits proposés

Le propriétaire dispose de tous les droits de l’application sur son activité, y compris la gestion des accès et les opérations de comptoir. Pour chaque gérant, le propriétaire choisit les droits à accorder ou à retirer, action par action, dans l’agence attribuée au gérant. « Au choix du propriétaire » indique une permission que le propriétaire peut déléguer. Les droits de l’agent suivent le périmètre du MVP.

| Action | Propriétaire | Gérant | Agent |
|---|---|---|---|
| Configurer les droits d’un gérant | Oui | — | — |
| Attribuer les accès d’un agent | Oui | Au choix du propriétaire | — |
| Consulter le planning et les disponibilités | Oui | Au choix du propriétaire | Oui |
| Saisir et confirmer une réservation | Oui | Au choix du propriétaire | Oui |
| Réaffecter un véhicule à une réservation ou l’immobiliser | Oui | Au choix du propriétaire | Signaler le besoin |
| Préparer le contrat et enregistrer le départ ou le retour | Oui | Au choix du propriétaire | Oui |
| Enregistrer un encaissement ou une caution | Oui | Au choix du propriétaire | Oui |
| Consulter les indicateurs financiers | Vue complète | Au choix du propriétaire | Solde du dossier traité |
| Valider une remise, une annulation, un remboursement ou une retenue sur caution | Oui | Au choix du propriétaire | — |

« — » indique un droit non prévu pour ce rôle. Les documents d’identité et les photos d’état des lieux sont accessibles selon les besoins liés à la location ou à l’incident, dans le périmètre des droits du rôle.

## Scénarios de validation

- **Prolongation.** Un client appelle pour garder le véhicule un jour de plus. L’agent vérifie le planning. En cas de conflit, le propriétaire ou un gérant habilité décide si une réaffectation est possible avant que l’agent confirme.
- **Retour et rapprochement.** L’agent enregistre l’état du véhicule, le règlement reçu et le sort de la caution. Le propriétaire doit pouvoir reconstituer les mouvements à partir du dossier et de ses pièces.
- **Cumul de rôles.** Le propriétaire tient le comptoir et prépare la clôture de caisse avec son propre compte. Vérifier que ses droits lui permettent d’effectuer ces opérations.

## Décisions à valider

- Quand le propriétaire tient-il le comptoir et qui prend le relais en son absence ?
- Quels droits le propriétaire souhaite-t-il attribuer au premier gérant lors de la mise en service ?
