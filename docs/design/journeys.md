# Parcours utilisateurs du comptoir

**Statut** · Proposition relue, en attente de validation métier

**Ticket** · [#15](https://github.com/Ahmed-boubeh/car-rental-platform/issues/15)

Les parcours couvrent une agence, sur téléphone et ordinateur, en français et en arabe. L’agent traite les demandes reçues par téléphone ou au comptoir. Le propriétaire a tous les droits dans son activité et délègue au gérant les actions de son choix. [Périmètre du MVP](../product/mvp.md) · [Profils](../product/personas.md)

## Vue d’ensemble

```mermaid
flowchart LR
    A["Demande reçue"] --> B["Réservation confirmée"]
    B --> C["Contrat signé sur papier et départ enregistré"]
    C --> D["Retour enregistré"]
    D --> E{"Solde et caution traités ?"}
    E -->|"Oui"| F["Dossier soldé"]
    E -->|"Suivi requis"| G["Dossier à suivre"]
    G --> E
```

L’accueil **Aujourd’hui** montre les départs et les retours du jour. Pour reprendre un dossier, l’agent recherche le client, la référence de réservation ou l’immatriculation depuis la vue concernée. L’état du véhicule, le solde de la location et la caution sont affichés séparément.

## Réserver un véhicule

1. Depuis l’accueil, choisir **Nouvelle réservation**. Rechercher le client par nom ou téléphone, puis créer sa fiche si nécessaire.
2. Saisir les dates et heures de départ et de retour prévues. Choisir un véhicule disponible et saisir le prix convenu en MAD.
3. Relire le client, le véhicule, le créneau et le prix, puis choisir **Confirmer la réservation**. Afficher l’état confirmé et la référence lorsque la réponse du serveur est reçue. Une demande en cours apparaît dans le dossier. La confirmation bloque le créneau.

**Si le véhicule vient d’être réservé ou immobilisé**, proposer un autre véhicule ou un autre créneau en conservant le client et le tarif saisis. Appliquer la même vérification lors d’une prolongation. Après une coupure pendant la confirmation, afficher une action **Vérifier la confirmation** qui reprend la même opération. Le résultat est rattaché au dossier sans créer de seconde réservation. [Contrat API](../architecture/api.md)

## Préparer le contrat et remettre les clés

1. Ouvrir le dossier confirmé depuis **Départs du jour**. Vérifier le client, les conducteurs, le véhicule, les informations requises et les conditions présentées au client.
2. Prévisualiser le PDF du contrat, l’imprimer depuis l’ordinateur de l’agence et le faire signer sur papier. Relever l’heure réelle, le kilométrage, le carburant et l’état du véhicule.
3. Choisir **Enregistrer le départ** au moment de remettre les clés. Afficher le véhicule comme sorti et montrer le retour prévu.

**Si une information manque**, indiquer le champ à compléter et garder la saisie. **Si la voiture est encore sortie ou immobilisée**, empêcher le départ et guider l’agent vers le propriétaire ou le gérant habilité pour réaffecter le dossier. Préparer le contrat correspondant au véhicule de remplacement avant la signature. Si l’impression échoue, proposer de rouvrir le même PDF.

## Enregistrer le retour

1. Ouvrir le dossier depuis **Retours du jour**. Afficher l’état de départ comme repère.
2. Saisir l’heure réelle, le kilométrage, le carburant et l’état au retour. Relever les écarts et leurs motifs.
3. Choisir **Enregistrer le retour**. Le véhicule est rendu même si le dossier affiche un solde à régler ou une caution à traiter.

**Si le retour est en retard**, signaler le prochain départ menacé. Le départ suivant reste bloqué tant que le véhicule est sorti ou immobilisé. **Si le véhicule est endommagé**, l’agent signale le problème. Le propriétaire ou le gérant habilité immobilise le véhicule et traite les réservations touchées. Tout frais manuel attend la validation d’une personne habilitée, avec un motif. [Modèle de données](../database/model.md)

## Régler et clôturer le dossier

1. Afficher côte à côte **Paiements et solde** et **Caution** sur ordinateur. Sur téléphone, afficher ces deux rubriques l’une après l’autre.
2. Enregistrer chaque règlement reçu et afficher le nouveau solde. Enregistrer la caution et sa restitution séparément. Le système vérifie les droits avant un remboursement, une retenue ou une correction. L’auteur et le motif des actions qui en exigent un restent consultables.
3. Proposer **Dossier soldé** quand le retour est enregistré, le solde réglé et la caution traitée. Si un élément reste ouvert, afficher ce qui reste à faire, par exemple « Véhicule rendu · 200 MAD à régler · caution à restituer ».

**Si un droit manque ou vient d’être retiré**, afficher un message compréhensible et orienter l’utilisateur vers le propriétaire ou un gérant habilité. La consultation peut rester disponible selon les droits du compte. L’opération refusée ne crée aucun mouvement.

## Mobile, ordinateur et langues

- Garder le même ordre d’étapes et un libellé principal par écran. Associer un texte court aux icônes et couleurs. Sur téléphone, le parcours tient sans défilement horizontal. Sur ordinateur, utiliser le clavier pour saisir les dates, parcourir les actions et retrouver les champs en erreur.
- Afficher **Français** et **العربية** dès le premier écran. Mémoriser le choix et conserver les champs en cours lors d’un changement de langue. En arabe, vérifier l’ordre de lecture ainsi que les immatriculations, heures, téléphones et montants dans les passages de droite à gauche.
- Faire relire les libellés d’action et les erreurs par l’équipe. Vérifier notamment les paires « Confirmer la réservation » et « تأكيد الحجز », « Enregistrer le retour » et « تسجيل الإرجاع ».

## Scénarios de revue métier

| Scénario | Résultat à observer |
|---|---|
| Location fictive complète | L’utilisateur retrouve le client et le véhicule, confirme, imprime le contrat depuis le Web, enregistre le départ et le retour, puis distingue le solde de la caution sans aide. Rejouer les étapes sur téléphone et ordinateur, chacun en français et en arabe. Utiliser l’ordinateur de l’agence pour l’impression dans les deux cas. |
| Conflit et coupure | L’utilisateur comprend le message, ajuste le créneau sans ressaisir le dossier et retrouve une confirmation unique après le rejeu. |
| Retour tardif ou incident | L’utilisateur enregistre le retour avec un solde dû. Le responsable voit le prochain départ touché et peut traiter l’immobilisation. |
| Révocation | Avec deux gérants, seul le gérant habilité réalise l’action financière. Une révocation bloque l’écriture suivante, même depuis un écran déjà ouvert. |
| Langue, clavier et petit écran | La saisie survit au changement de langue. Les données mixtes restent lisibles en arabe. L’utilisateur atteint et corrige les erreurs au clavier sur ordinateur. |

Inclure des personnes peu à l’aise avec la lecture ou le numérique. Pour chaque tâche, noter si elle est terminée sans aide, avec aide ou si elle est bloquée. Les agents Mobile, Frontend Web et QA ont contribué à la conception et aux scénarios de revue. Les essais métier restent à mener sur les maquettes des tickets #17 et #18.

## Décisions à confirmer

- Confirmer les mots arabes courants de l’agence ainsi que le modèle de contrat et sa langue.
- Valider le libellé « Dossier soldé » et les conditions exactes qui permettent de considérer la caution comme traitée.
- Avant les maquettes, préciser comment un écart au retour devient un frais visible à valider, puis comment ce frais entre dans le solde. Le contrat API actuel couvre le retour et les mouvements financiers. L’opération de validation du frais reste à spécifier.
