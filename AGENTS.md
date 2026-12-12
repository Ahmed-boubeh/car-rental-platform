# Règles de travail du projet

Car Rental Platform vise les agences de location marocaines sur iOS, Android et Web, avec une évolution prévue vers un SaaS multi-tenant.

1. Avant toute intervention, inspecter le dépôt, les tickets existants et leurs relations.
2. Utiliser le [GitHub Project](https://github.com/users/Ahmed-boubeh/projects/2) comme source de vérité pour les sprints, priorités, estimations et statuts.
3. Vérifier les dépendances de chaque ticket avant de commencer. Les tâches indépendantes peuvent avancer en parallèle avec des périmètres distincts.
4. Rechercher et réutiliser le ticket existant pour éviter les doublons.
5. Mettre à jour le statut du ticket dans le Project selon l’avancement réel.
6. Créer une branche dédiée à chaque tâche à partir de la branche principale `main`.
7. Livrer le résultat demandé par le ticket et vérifier chacun de ses critères d’acceptation.
8. Documenter les décisions, les résultats et les questions ouvertes dans les livrables du ticket.
9. Relire les modifications et exécuter les vérifications adaptées avant de proposer une pull request.
10. Obtenir la validation explicite du responsable du projet avant toute fusion dans `main`.
11. Utiliser des données fictives. Garder les secrets et les données clients réelles hors du dépôt, des journaux, des tickets et des pull requests.
12. Soumettre tout choix architectural important à la validation du responsable avant sa mise en œuvre. Suivre la stack validée dans le ticket #10.

## Organisation des agents

Le Product Owner valide les décisions produit et les choix d’architecture importants, puis autorise chaque fusion dans `main`. Le coordinateur tient le backlog, prépare l’architecture et les spécifications, choisit les agents utiles et consolide leur travail. Les agents disposent de profils dans `.codex/agents/`.

Les effectifs s’appliquent à chaque catégorie concernée par le ticket ou la PR. Le coordinateur lance des agents distincts en réutilisant les profils existants. Il peut organiser les revues par vagues selon les places disponibles dans la session.

| Profil Codex | Effectif | Répartition |
|---|---:|---|
| `backend` | 3 | Un auteur NestJS, API ou PostgreSQL, un relecteur code et comportement, un relecteur données et contrats |
| `mobile` | 2 | Un auteur React Native ou Expo, un relecteur iOS, Android et parcours |
| `frontend_web` | 2 | Un auteur Next.js, un relecteur interfaces, clavier et parcours sur ordinateur |
| `qa_automation` | 2 | Un auteur des scénarios et tests, un second agent qui vérifie la couverture et reproduit les vérifications importantes |
| `devops_securite` | 2 | Un auteur infrastructure ou CI/CD, un relecteur permissions, secrets et sécurité défensive |
| `code_reviewer` | 2 | Deux relecteurs indépendants en lecture seule, l’un centré sur la conformité au ticket et l’autre sur les régressions et risques transverses |

Le coordinateur précise à chaque agent le ticket, les fichiers concernés, les critères d’acceptation et le résultat attendu. Les agents qui modifient des fichiers travaillent sur des périmètres sans chevauchement. Pour plusieurs tickets en parallèle, utiliser une branche et un espace de travail isolés par ticket. Attendre les dépendances réelles avant d’intégrer les travaux.

### Revue croisée

1. Fixer la version à relire en indiquant le commit de la PR ou du livrable. L’auteur fournit le lien du ticket, les décisions prises et les tests déjà exécutés.
2. Les relecteurs sont distincts de l’auteur et restent en lecture seule pendant la revue. Chacun examine la version indépendamment et relève les problèmes avec le fichier, l’impact et une preuve ou un test à faire. L’auteur et les relecteurs échangent ensuite leurs constats et confrontent les solutions. Les deux agents Code Reviewer échangent leurs avis après leur revue indépendante.
3. L’auteur traite les constats bloquants et les relecteurs vérifient les corrections sur le nouveau commit. Si un désaccord important persiste, le coordinateur expose les options, les risques et le point à arbitrer au Product Owner.
4. Le coordinateur consigne dans la PR le commit relu, les catégories et agents mobilisés, les vérifications effectuées et l’avis de revue. Une revue avec des agents disponibles en nombre insuffisant reste à compléter. Seul le Product Owner autorise la fusion.

Le coordinateur relie la branche et la PR au ticket GitHub et tient son statut et son sprint à jour dans le Project. Le coordinateur lance cette revue dans Codex et consigne l’avis dans la PR. Le [ticket #28](https://github.com/Ahmed-boubeh/car-rental-platform/issues/28) suit les contrôles déclenchés automatiquement sur GitHub.
