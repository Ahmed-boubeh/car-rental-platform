# #28 — Contrôles gratuits compatibles dépôt privé

Décision propriétaire : aucun abonnement supplémentaire. Copilot Code Review, CodeQL et Dependency Review ne sont pas retenus. Le dépôt n'est pas rendu privé par cette PR.

## Outils et limites
| Outil | Usage | Coût logiciel |
|---|---|---|
| Semgrep Community Edition CLI | SAST local, règles versionnées | 0 |
| Gitleaks CLI | Secrets dans les commits | 0 |
| pnpm audit | Dépendances vulnérables (registre npm) | 0 |
| ESLint + Prettier | Qualité et formatage | 0 |
| Reviewdog | Annotations de résultats ESLint | 0 |
| GitHub Actions | Orchestration | Quota gratuit privé, consommation à surveiller |

Pas de revue IA équivalente à Copilot : les annotations sont issues de règles déterministes. Pas de service cloud Semgrep ni de licence Gitleaks Action. Le registre npm reçoit les informations nécessaires à l'audit. Ne pas transmettre de secrets aux outils. Vérifier les quotas et désactiver les dépenses supplémentaires avant activation.

Sources à vérifier lors de l'intégration : https://github.com/semgrep/semgrep ; https://github.com/gitleaks/gitleaks ; https://pnpm.io/cli/audit ; https://eslint.org ; https://prettier.io ; https://github.com/reviewdog/reviewdog ; https://docs.github.com/en/billing/concepts/product-billing/github-actions ; https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-protected-branches/about-protected-branches

## Intégration
Le modèle inactif décrit les jobs à intégrer au pipeline #22 après initialisation #19. Utiliser les versions verrouillées des CLI et les SHA complets des actions, vérifier les checksums des binaires. Aucun workflow actif dans cette PR. Exécuter sur pull_request vers main (opened, synchronize, reopened), sans pull_request_target, sans secrets, permissions contents: read. Reviewdog utilise le reporter github-check pour les annotations via le workflow command github-annotations (retenir github-annotations, sans écriture API). Les forks doivent rester en lecture seule. Les scripts et règles de scan doivent être revus avant activation.

Seuils proposés : lint sans warning, format conforme, audit high/critical, findings Semgrep des règles approuvées, secrets Gitleaks. Toute erreur technique de scan doit échouer, pas être assimilée à un résultat sain. Tests #22 séparés. Pas de données clients réelles.

## Blocage et validation humaine
GitHub Free sur dépôt privé ne fournit généralement pas la protection de branche nécessaire aux checks obligatoires. Ne pas promettre un blocage natif gratuit : vérifier le forfait réel. Sans fonctionnalité disponible, les jobs échouent et la fusion reste interdite par procédure humaine, mais techniquement possible. Documenter cette limitation et demander une décision explicite avant clôture du critère de blocage. Aucun achat automatique. Ne pas fusionner automatiquement. Coordonner #20 et #22.

## Tests et traitement
Sur PR jetable : vérifier déclenchement initial et synchronize, annotations ESLint, échec formatage, règle Semgrep synthétique, secret fictif de test Gitleaks (jamais un vrai secret), dépendance de test connue vulnérable sans déploiement. Vérifier échec de chaque job, absence de fuite dans les logs et réussite après correction. Ne jamais fusionner les exemples vulnérables. Vérifier blocage réel si disponible. Conserver URLs des runs et preuves dans #28. Trier alertes par impact, créer correctif, relancer; toute exception doit être justifiée et approuvée. Une revue humaine explicite reste nécessaire.

Statut : préparation uniquement. Exécution réelle, versions verrouillées, règles Semgrep, scripts du monorepo et capacité de blocage restent à valider.
