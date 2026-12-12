# Sécurité et isolation des agences

**Statut** · Proposition soumise à validation

**Ticket** · [#14](https://github.com/Ahmed-boubeh/car-rental-platform/issues/14)

Le pilote accueille une agence avec des comptes nominatifs pour le propriétaire, le gérant et l’agent. Les environnements de vérification utilisent des dossiers fictifs et deux agences distinctes. [Périmètre](../product/mvp.md) · [Architecture #11](https://github.com/Ahmed-boubeh/car-rental-platform/pull/33/files) · [Modèle #12](https://github.com/Ahmed-boubeh/car-rental-platform/pull/36/files) · [Contrat API #13](https://github.com/Ahmed-boubeh/car-rental-platform/pull/37/files)

## Identité et sessions

- Choisir un fournisseur OpenID Connect géré après un essai Web et Expo. L’accès est sur invitation expirante et à usage unique. Le serveur fixe à l’émission l’agence, le rôle et le destinataire attendu. À l’acceptation, vérifier l’identité du destinataire puis lier l’accès et consommer l’invitation dans une seule transaction. Lier le compte interne au couple stable `issuer` et `sub` du fournisseur. Imposer la double authentification au propriétaire et vérifier côté serveur une preuve de niveau d’authentification fournie par le service choisi.
- Sur iOS et Android, utiliser le navigateur système avec le flux Authorization Code, PKCE S256 et des URI de retour enregistrées. Garder les jetons hors des journaux. Stocker le jeton de renouvellement dans le stockage sécurisé du système si le flux en utilise un. [OAuth pour applications natives](https://www.rfc-editor.org/rfc/rfc8252)
- Sur le Web, Next.js maintient la session côté serveur et transmet à NestJS le jeton d’accès de l’utilisateur. Le navigateur reçoit un cookie de session `HttpOnly`, `Secure` et `SameSite`. Next.js expose des routes Web explicites vers les opérations prévues au contrat. Les routes Web de modification vérifient l’origine et un jeton anti-CSRF. Les jetons d’accès et de renouvellement restent côté serveur. Servir les réponses métier sensibles et les PDF avec `Cache-Control: private, no-store` et exclure ces réponses des caches partagés Next.js ou CDN. [Sécurité OAuth](https://www.rfc-editor.org/rfc/rfc9700.html) · [OWASP — Gestion des sessions](https://cheatsheetseries.owasp.org/cheatsheets/Session_Management_Cheat_Sheet.html)
- NestJS valide la signature, l’émetteur, l’audience et la durée de validité du jeton. Il relit l’accès actif et les droits de l’utilisateur pour chaque opération, y compris après un rejeu. Après validation d’une révocation, toute nouvelle décision d’autorisation utilise les droits à jour. Une action financière en concurrence avec la révocation partage le verrou de la ligne d’accès, avant le verrou du véhicule ou du dossier si nécessaire.

## Rôles, permissions et périmètre

| Rôle | Règles proposées |
|---|---|
| Propriétaire | Tous les droits de son activité. Attribue et modifie les droits des gérants. |
| Gérant | Permissions explicites et modifiables par action dans l’agence qui lui est attribuée. Peut gérer les accès et invitations réservés au rôle Agent dans son agence si le propriétaire lui délègue ce droit. Le changement des droits d’un gérant reste au propriétaire. |
| Agent | Socle de comptoir. Saisit et confirme une demande, prépare le contrat, enregistre les départs, retours et paiements selon les règles du MVP. |

Le catalogue initial nomme les permissions par action, par exemple `reservation.confirm`, `vehicle.hold`, `payment.refund`, `deposit.retain` et `manager.permissions.update`. En cas de permission absente, l’API refuse l’action. Le contexte d’agence est établi à partir de la session et de l’accès en base. Les lectures et écritures filtrent par agence, y compris les listes, PDF, ressources imbriquées et réponses rejouées. Les clés étrangères composées empêchent les liens entre dossiers d’agences différentes. Hors agence, la réponse est la même que pour un dossier absent. Réévaluer la sécurité au niveau des lignes de PostgreSQL avant le passage à plusieurs agences et vérifier la compatibilité avec Prisma si elle est retenue. [OWASP — Autorisation](https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html)

## Menaces, contrôles et tests attendus

| Menace | Contrôle proposé | Vérification |
|---|---|---|
| Usurpation du compte propriétaire | Double authentification attestée et limitation des tentatives via le fournisseur. Sessions révoquables et invitations à usage unique. | Rejeter le compte propriétaire sans preuve MFA, un jeton expiré ou destiné à une autre API et une invitation expirée, déjà utilisée ou présentée avec un autre compte. |
| Accès à une autre agence | Filtre serveur sur l’agence et vérification des associations en base. Même réponse pour un dossier absent ou hors agence. | Avec deux agences fictives, contrôler liste, filtre, détail, PDF, sous-ressource, écriture et rejeu. Vérifier aussi qu’une association croisée est refusée par la base. |
| Extension ou maintien d’un droit | Vérifier les droits actifs côté serveur et réserver au propriétaire le réglage des droits de gérant. | Donner le remboursement à un seul gérant, retirer ce droit et rejouer la requête. Vérifier le refus et l’absence d’écriture. Refuser à un gérant une invitation destinée à un rôle supérieur ou à une autre agence. Tester les deux ordres de concurrence entre une révocation et une action financière. |
| Requête Web déclenchée depuis une origine tierce | Session Web via Next.js avec contrôle de l’origine et protection anti-CSRF sur les opérations d’écriture. | Refuser une écriture par cookie depuis une origine inattendue ou sans preuve anti-CSRF valide. |
| Divulgation de données ou altération de l’historique | Secrets fournis par le service de déploiement, identité de migration distincte, accès minimal à la base, journal dédié aux actions sensibles et sauvegarde protégée. | Inspecter les journaux après un refus, un remboursement et un changement de droit. Vérifier l’absence de secrets et de pièces. Restaurer une sauvegarde fictive dans un environnement isolé. |
| Exposition de copies de pièces si leur conservation est retenue | Stockage objet privé, accès médié par l’API et validation du type, de la taille et du contenu du fichier avant publication. | Refuser un téléchargement hors agence, un accès après révocation et un fichier dont le contenu ne correspond pas au type autorisé. |

## Données, secrets et audit

- Commencer le pilote avec les seules informations nécessaires à la location. Différer les copies de pièces jusqu’à validation par l’agence de leur usage, des personnes habilitées et de la durée de conservation. Si les copies sont retenues, tracer les consultations autorisées et servir les pièces par un accès privé contrôlé. Vérifier avant tout usage de données réelles les formalités applicables avec le responsable du traitement et la localisation de l’identité, des pièces et des sauvegardes. [CNDP — Transferts de données](https://www.cndp.ma/transfert-de-donnees-a-letranger/) · [OWASP — Téléversement de fichiers](https://cheatsheetseries.owasp.org/cheatsheets/File_Upload_Cheat_Sheet.html)
- Consigner les changements de droits, annulations, remboursements et retenues sur caution dans un journal métier à écriture additive. Enregistrer la référence de l’acteur, le dossier, l’action, la date, le résultat et un motif quand il est requis. Écrire l’événement avec la mutation dans la même transaction. Tracer les refus dans les journaux de sécurité sans divulguer le contenu du dossier à l’appelant. Exclure jetons, clés, copies de pièces et corps de requêtes des journaux. [OWASP — Journalisation](https://cheatsheetseries.owasp.org/cheatsheets/Logging_Cheat_Sheet.html)
- Garder les secrets de production dans le gestionnaire du déploiement. Isoler les environnements et les accès de migration. Revérifier au #22 et au #28 les droits des workflows et les contrôles exécutés avant fusion. Avant le pilote, tester et documenter la restauration hors production.

## Arbitrages issus de la revue à trois

| Choix | Recommandation | Reste à décider |
|---|---|---|
| Service d’identité | Fournisseur OIDC géré pour le pilote. L’auto-hébergement ajoute l’exploitation, les mises à jour et la récupération du service. | Comparer les fournisseurs sur un essai Expo/Web, le MFA attestable, les coûts, la région et la réversibilité. Fixer la durée des sessions et la procédure de récupération du compte propriétaire. |
| Isolation PostgreSQL | Filtres côté API, clés composées en base et tests croisés dès le pilote. | Réexaminer la sécurité au niveau des lignes avant d’ouvrir l’accès à plusieurs agences. |
| Copies et sauvegardes | Collecte minimale et sauvegardes restaurables. | Valider la conservation des pièces, la destination et la rétention des sauvegardes avec l’agence avant production. |

Le document a fait l’objet d’une revue de conception. Les tests ci-dessus sont des critères pour l’implémentation.
