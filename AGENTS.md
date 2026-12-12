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

| Profil Codex | Responsabilité |
|---|---|
| `backend` | NestJS, API, PostgreSQL et migrations |
| `mobile` | React Native, Expo, iOS et Android |
| `frontend_web` | Next.js et parcours sur ordinateur |
| `qa_automation` | Tests automatisés et vérification des critères d’acceptation |
| `devops_securite` | Docker, CI/CD et contrôles de sécurité défensifs |
| `code_reviewer` | Revue indépendante en lecture seule |

Le coordinateur précise à chaque agent le ticket, les fichiers concernés, les critères d’acceptation et le résultat attendu. Les agents qui modifient des fichiers travaillent sur des périmètres sans chevauchement. Pour plusieurs tickets en parallèle, utiliser une branche et un espace de travail isolés par ticket. Attendre les dépendances réelles avant d’intégrer les travaux.

Le coordinateur relie la branche et la PR au ticket GitHub, tient son statut et son sprint à jour dans le Project et reçoit les résultats de QA et de revue avant de proposer la fusion au Product Owner. Le [ticket #28](https://github.com/Ahmed-boubeh/car-rental-platform/issues/28) suit les contrôles qui seront déclenchés automatiquement sur GitHub.
