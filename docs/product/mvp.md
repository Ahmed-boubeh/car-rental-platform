# Périmètre du MVP

Le lancement doit permettre à une seule agence marocaine de gérer une location de la demande jusqu’au retour et au règlement. L’équipe utilise la même application métier sur téléphone iOS ou Android et sur ordinateur via le Web. La simplicité d’usage et la disponibilité de l’interface en arabe et en français font partie des critères de lancement. [Besoins fonctionnels](requirements.md) · [Profils utilisateurs](personas.md)

Le propriétaire a tous les droits sur son activité. Le gérant pilote son agence selon les droits que le propriétaire lui attribue. L’agent reçoit les demandes par téléphone ou au comptoir, vérifie la disponibilité et confirme la réservation au client.

## Indispensable au lancement

| Parcours | Fonction attendue | Vérification |
|---|---|---|
| Consulter le parc | Retrouver un véhicule par immatriculation et voir sa disponibilité sur des dates données. Voir les départs et retours du jour. | Un véhicule réservé ou immobilisé apparaît indisponible sur la période concernée. |
| Réserver au comptoir | Retrouver ou créer une fiche client, choisir un véhicule et des dates, saisir le tarif en MAD, puis confirmer. | Le système empêche deux confirmations simultanées pour le même véhicule sur des périodes qui se chevauchent. Il indique le conflit à l’agent. |
| Préparer le contrat et le départ | Reprendre les données de la réservation dans le contrat, vérifier les éléments requis et relever l’heure, le kilométrage, le carburant et l’état au départ. | L’agent retrouve le contrat et l’état de départ depuis la réservation. |
| Enregistrer le retour | Relever l’état et l’heure réels, voir les écarts et signaler un véhicule à immobiliser. | Un retour tardif signale le prochain départ menacé. Un retour peut être enregistré même si le client doit encore de l’argent. |
| Suivre le règlement et la caution | Enregistrer les montants reçus, voir le solde et suivre la caution séparément. Tracer les corrections et restitutions autorisées. | Après deux paiements, le solde reflète les deux versements. Une restitution de caution apparaît dans son propre historique. |
| Immobiliser et remettre en service | Permettre au propriétaire ou au gérant habilité de bloquer un véhicule avec un motif et de le rendre à nouveau disponible. | Une réservation future touchée par le blocage est signalée au gérant. |

## Simplicité sur mobile et ordinateur

- Afficher les départs, les retours et les actions courantes dès l’accueil. Garder le même ordre d’étapes et les mêmes libellés sur téléphone et ordinateur.
- Donner à chaque écran une action principale visible. Demander les informations au moment où elles servent et reprendre celles déjà saisies. Employer des mots du comptoir comme « Remettre les clés » et « Enregistrer le retour ».
- Associer les icônes et couleurs de statut à des libellés courts. Prévoir des boutons faciles à toucher sur téléphone et un parcours utilisable au clavier sur ordinateur.
- Indiquer l’action à faire lorsqu’une erreur survient. Par exemple, si la voiture est déjà réservée, proposer de changer de véhicule ou de dates en gardant les données saisies.
- Rendre la réservation, le départ et le retour utilisables sur un petit écran sans défilement horizontal.

## Vérification des droits du gérant

Avec deux comptes gérant fictifs dans la même agence, donner à un seul le droit de valider un remboursement. Vérifier que lui seul peut le valider parmi les deux. Retirer ce droit et vérifier que seul le propriétaire peut encore valider le remboursement.

## Interface en arabe et en français

- Proposer « العربية » et « Français » dès le premier écran. Mémoriser le choix et laisser l’utilisateur changer de langue sans perdre sa saisie.
- Traduire les menus, boutons, statuts, messages d’erreur et consignes des parcours. Faire relire les libellés par des personnes qui travaillent en agence au Maroc.
- Afficher l’interface arabe de droite à gauche. Vérifier l’ordre de lecture et la lisibilité des immatriculations, téléphones, dates et montants lorsqu’ils apparaissent dans un texte arabe.

## Validation avec l’équipe de l’agence

Faire essayer la même réservation fictive, du choix d’un véhicule au retour et au règlement, sur **téléphone et ordinateur, en arabe et en français**. Inclure des personnes peu à l’aise avec la lecture ou les outils numériques. Observer si elles peuvent retrouver le véhicule, confirmer la réservation, enregistrer le départ et le retour et distinguer le solde de la caution sans aide. Rejouer un conflit de disponibilité et un changement de langue en cours de saisie. Corriger les blocages avant de valider les parcours.

## Après le MVP

- Réservation en ligne en libre-service et paiement en ligne par le client.
- Gestion de plusieurs agences et transferts de véhicules entre agences.
- Rôle de comptable et exports propres à ce rôle.
- Planification avancée de la maintenance par échéance ou kilométrage et tableaux de bord détaillés.

## Règles validées pour le lancement

- **Libellés.** Employer un français simple et un arabe écrit avec des mots courants au Maroc. Faire relire les deux versions par l’équipe de l’agence.
- **Contrat.** Générer un PDF imprimable à partir du modèle de l’agence et prévoir une signature papier au départ. Faire confirmer le modèle et la langue du contrat avant la mise en service.
- **Disponibilité.** Une demande en cours reste visible dans le dossier. Seule une réservation confirmée bloque le créneau. Vérifier à nouveau la disponibilité à chaque prolongation. Le propriétaire ou le gérant habilité fixe le temps de préparation entre deux locations.
- **Frais au retour.** Présenter au client les conditions de retard, de carburant, de kilométrage et de dommages avant le départ. Au retour, l’agent relève les écarts, puis le propriétaire ou le gérant habilité valide tout frais saisi manuellement avec son motif.
- **Délégation.** L’agent peut confirmer une réservation, corriger une erreur de saisie avant signature et enregistrer les paiements. Le propriétaire peut accorder ou retirer des droits à chaque gérant individuellement. Il peut notamment déléguer la tenue du comptoir et la validation des remises, annulations, remboursements ou retenues sur caution. Chaque remboursement ou retenue sur caution est enregistré avec son motif.
