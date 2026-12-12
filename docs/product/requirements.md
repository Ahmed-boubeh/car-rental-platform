# Besoins fonctionnels de l’agence

Livrable du [ticket #8](https://github.com/Ahmed-boubeh/car-rental-platform/issues/8). Les règles métier détaillées ci-dessous sont proposées pour revue. Le ticket #9 fixera les besoins retenus pour le MVP.

## Périmètre validé

Le lancement couvre une seule agence au Maroc. Le propriétaire a tous les droits sur son activité, le gérant pilote son agence et l’agent traite les locations au comptoir. L’agence saisit les demandes reçues par téléphone ou sur place. La réservation en ligne par le client, le rôle de comptable, ses exports dédiés et les transferts de véhicules entre agences sont reportés. [Profils utilisateurs](personas.md) · [Étude de marché](market.md)

## Règles métier et cas limites

| Domaine | Besoins et règles proposées | Cas limite à vérifier |
|---|---|---|
| Véhicules | Identifier chaque véhicule par une fiche unique. Afficher son kilométrage, son état et ses périodes d’occupation ou d’immobilisation. Conserver l’historique quand le véhicule sort du parc. | Un véhicule vendu a encore une réservation future. Signaler le dossier à réaffecter ou à annuler avant le retrait du véhicule. |
| Clients | Retrouver un client avant de créer une fiche. Associer chaque location à un client et aux conducteurs déclarés. Signaler les pièces manquantes ou expirées avant le départ. Limiter l’accès aux pièces aux opérations qui l’exigent. | Deux clients ont le même nom ou partagent un numéro de téléphone. Signaler un doublon potentiel et laisser l’agent vérifier les dossiers avant de les rapprocher. |
| Réservations | Saisir client, véhicule, heures de départ et de retour prévues et tarif convenu. Contrôler la disponibilité à la confirmation et à chaque modification. Une annulation autorisée libère le créneau et conserve son motif. | Deux agents tentent de confirmer le même véhicule sur des créneaux qui se chevauchent. Une seule confirmation aboutit et l’autre agent voit le conflit. |
| Contrats et départs | Préparer le contrat à partir de la réservation. Vérifier les informations requises, puis conserver les conditions convenues, l’heure réelle de départ, le kilométrage, le carburant et l’état du véhicule. Tracer les modifications après départ. | La voiture prévue tombe en panne avant la remise des clés. Vérifier la disponibilité du véhicule de remplacement et mettre à jour le contrat avant le départ. |
| Retours | Enregistrer l’heure réelle, le kilométrage, le carburant et les écarts avec l’état au départ. Séparer le retour physique du règlement du dossier. L’état constaté détermine si le gérant doit immobiliser le véhicule. | Le véhicule revient endommagé et une autre location est prévue. Le gérant immobilise le véhicule et la prochaine réservation est signalée pour réaffectation. Le solde du dossier de retour reste consultable. |
| Paiements et cautions | Afficher en MAD les montants dus, les règlements reçus et le solde. Conserver le montant, le mode, la date et l’auteur de chaque mouvement. Suivre les cautions séparément des recettes. Tracer toute correction ou restitution avec son motif et son autorisation. | Le client paie en deux fois et verse une caution distincte. Le solde de la location diminue avec les deux paiements. La restitution de la caution ne modifie pas ce solde. |
| Maintenance | Prévoir une intervention par date ou kilométrage. Rendre le véhicule indisponible pendant une immobilisation. Enregistrer l’intervention réelle et la remise en service par un utilisateur habilité. | Une immobilisation urgente entre en conflit avec une réservation confirmée. Enregistrer le blocage et signaler la réservation à replanifier au gérant. |

## Vérifications de bout en bout

- **Location enregistrée au comptoir.** Avec un client fictif, confirmer la réservation, préparer le contrat, enregistrer le départ et le retour, puis rapprocher le solde et la caution.
- **Prolongation en conflit.** Un client demande un jour de plus alors qu’une réservation suivante est confirmée. Le conflit est visible et les conditions actuelles restent applicables jusqu’à ce qu’une solution autorisée soit enregistrée.
- **Retour tardif.** L’heure prévue est dépassée. La location reste active jusqu’au retour réel et le gérant voit les prochains départs menacés.
- **Incident et règlement différé.** Après un dommage, le véhicule est immobilisé et le dossier conserve le montant restant dû. Le propriétaire peut relire l’historique des opérations.

## Décisions ouvertes

- **Disponibilité.** Déterminer si une demande non confirmée bloque un créneau, pour quelle durée et quel délai de préparation prévoir entre deux locations.
- **Comptoir et délégation.** Préciser qui remplace le propriétaire au comptoir, les corrections que l’agent peut faire seul et les actions financières ou annulations que le propriétaire peut déléguer au gérant ou à l’agent.
- **Contrat et départ.** Valider avec l’agence les pièces demandées, les champs du contrat, le mode de signature et les preuves d’état du véhicule.
- **Tarifs et caisse.** Valider les règles de retard, de carburant, de kilométrage et de dommages, ainsi que les modes de paiement et de gestion de caution retenus.
- **Maintenance.** Fixer les échéances à suivre et les conditions de remise en service.

Le document a été relu au regard des sept domaines et du périmètre validé. La revue métier doit confirmer les règles proposées avant leur reprise dans le ticket #9.
