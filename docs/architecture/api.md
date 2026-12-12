# Contrat API REST du MVP

**Statut** · Proposition soumise à validation

**Ticket** · [#13](https://github.com/Ahmed-boubeh/car-rental-platform/issues/13)

Les applications Web et mobile utilisent les mêmes opérations métier sous `/v1`. Le [contrat OpenAPI](openapi.yaml) décrit le pilote et les formats échangés. Il s’appuie sur le [périmètre du MVP](../product/mvp.md), l’[architecture #11](https://github.com/Ahmed-boubeh/car-rental-platform/pull/33/files) et le [modèle #12](https://github.com/Ahmed-boubeh/car-rental-platform/pull/36/files).

## Identité, données et listes

- NestJS reçoit un jeton d’accès destiné à l’API. Le Web passe par son serveur Next.js, qui garde le jeton côté serveur. Sur mobile, l’application envoie le jeton directement. L’API résout le compte et son agence active, puis vérifie la permission et le périmètre de chaque opération, y compris un rejeu. Les détails de session et de MFA sont traités au #14.
- Les identifiants sont opaques. Les dates et heures sont échangées au format RFC 3339 avec décalage ou en UTC. L’interface affiche les horaires dans le fuseau de l’agence. Les montants utilisent des centimes entiers de MAD.
- Les listes acceptent un curseur opaque et une limite de 25 par défaut et 100 au maximum. Le serveur applique un ordre stable avec identifiant comme dernier critère. Le curseur reste lié à l’agence, aux filtres et à l’ordre de la requête. Une valeur invalide ou incompatible produit une erreur 400. Le planning demande une période bornée et affiche les alertes de conflit dans le périmètre du compte.

## Écritures et concurrence

- Confirmer, prolonger, annuler, enregistrer un départ ou un retour et corriger un mouvement sont des opérations explicites. Chaque opération contrôle l’état courant avant l’écriture. Les formulaires de modification ne remplacent jamais le statut d’un dossier.
- Les écritures métier utilisent `Idempotency-Key`. La clé est bornée par l’agence, le compte et l’opération. L’API conserve l’empreinte et le reçu minimal de l’écriture réussie dans la même transaction. Le reçu contient les références, le statut HTTP et les données minimales de reprise. Une demande identique repasse les contrôles de droits et de visibilité. Une confirmation restitue le résultat initial et sa version. Quand le contrat retourne une fiche modifiable, restituer la fiche de même identifiant et son ETag actuel à partir des données en base. Un mouvement financier est relu par son identifiant et reste protégé par la même clé au-delà de la fenêtre de rejeu ordinaire. En cas de doute après une coupure, le client réutilise la clé d’origine. Une clé réutilisée pour une demande différente renvoie 422 et une demande identique encore en cours renvoie 409. Les écritures financières gardent une référence d’opération unique durable.
- Pour modifier une ressource existante hors transition, la lecture fournit un ETag. Le client transmet `If-Match` sur les éditions. Si la version a changé, l’API répond 412. Une précondition absente produit 428. La confirmation et les autres transitions critiques utilisent les contrôles d’état côté serveur, le verrou du véhicule lorsque nécessaire et la transaction du modèle #12.

- Contrôler la permission correspondant au type de mouvement. Encaisser, rembourser, restituer une caution, exécuter une retenue et effectuer une contre-écriture sont des permissions distinctes. Pour un remboursement, une retenue ou une contre-écriture, le motif est obligatoire. L’auteur provient du contexte authentifié. Seul le propriétaire peut changer les permissions du gérant.

## Erreurs

Les erreurs sont renvoyées au format `application/problem+json`, avec un code stable que l’écran traduit en arabe ou en français. La réponse expose uniquement des informations utiles à l’appelant et un identifiant de requête pour le support. [RFC 9457](https://www.rfc-editor.org/rfc/rfc9457.html)

| HTTP | Exemple | Réaction attendue |
|---|---|---|
| 400 ou 422 | Paramètre invalide, règle métier enfreinte ou clé réutilisée avec un autre contenu | Garder le formulaire et signaler le champ. Pour une clé réutilisée, vérifier l’opération avant de la relancer. |
| 401 | Jeton absent, expiré ou invalide | Ouvrir une nouvelle session. |
| 403 | Droit manquant sur une action dans l’agence | Indiquer que l’action est réservée à un utilisateur habilité. |
| 404 | Dossier absent ou hors agence | Afficher le même message dans les deux cas. |
| 409 | Conflit de disponibilité, état incompatible ou requête identique en cours | Selon le code, proposer un autre véhicule, recharger le dossier ou reprendre l’opération en cours. |
| 412 ou 428 | Version périmée ou précondition absente | Recharger la version à jour avant de modifier. |

Les codes `VEHICLE_UNAVAILABLE`, `INVALID_TRANSITION` et `REQUEST_IN_PROGRESS` correspondent aux trois familles de conflits 409. `IDEMPOTENCY_KEY_REUSED` correspond à 422. `RESOURCE_NOT_FOUND` est identique pour un dossier absent ou hors agence.

## Exemple fictif

L’agent confirme `res_demo` en envoyant `POST /v1/reservations/res_demo/actions/confirm` avec `Idempotency-Key: demo-conf-001`. En succès, l’API répond 200 et renvoie la référence, l’état et le créneau du dossier confirmé. Après une coupure, le même appel avec la même clé restitue le résultat initial. Si le véhicule est pris, l’API renvoie par exemple une réponse 409.

```json
{
  "type": "about:blank",
  "title": "Conflict",
  "status": 409,
  "code": "VEHICLE_UNAVAILABLE",
  "requestId": "req_demo_002"
}
```

## Décisions ouvertes

- Fixer la période maximale des recherches de planning et la durée de conservation des clés de rejeu en fonction de la fenêtre de reprise réellement prise en charge par les clients.
- Confirmer avec l’agence les champs du contrat imprimé, les modes de règlement et les valeurs libellées dans les deux langues.
- Choisir le fournisseur d’identité et valider avec le #14 les règles d’expiration de session et de consultation des pièces. L’OpenAPI décrit l’API métier et son jeton d’accès.
