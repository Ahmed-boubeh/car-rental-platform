# Ticket #28 — Revue automatique et sécurité des pull requests

Statut : **proposition à valider, NON activée**. Responsable de validation : propriétaire du dépôt.

## État de départ vérifié (12 décembre 2026)
- Dépôt `Ahmed-boubeh/car-rental-platform`, branche `main`, **public**.
- Aucun workflow dans `.github/workflows/` au moment de l'analyse.
- Aucun ruleset listé. La lecture de la protection de branche a retourné 403 : **protection non vérifiée**, pas preuve d'absence.
- Dépendances : tickets [#20](https://github.com/Ahmed-boubeh/car-rental-platform/issues/20) (règles Git) et [#22](https://github.com/Ahmed-boubeh/car-rental-platform/issues/22) (CI de base).
- Les applications et le langage sont encore au stade de conception : ne pas marquer CodeQL « opérationnel » avant l'ajout de code analysable.

## Options comparées

| Contrôle | Ce qu'il fournit | Coût / conditions (à confirmer sur le compte) | Recommandation |
| --- | --- | --- | --- |
| GitHub Copilot Code Review | Commentaires contextualisés sur les PR. Ne remplace **pas** une approbation humaine. | Selon documentation GitHub, revue automatique disponible via Copilot Pro, Pro+, Max ou licence Business/Enterprise. Le plan Free n'inclut pas la revue de PR. Les revues consomment des AI Credits et des minutes Actions; tarif exact dépend de l'offre et de l'usage. | **Optionnel**, ne pas activer avant validation du budget et de la licence. |
| CodeQL (Code scanning) | Analyse sémantique des vulnérabilités, alertes de code scanning. N'assure pas seul qu'une PR est bloquée. | Accessible sans licence Code Security sur les dépôts **publics** ; une migration vers privé peut nécessiter une offre de sécurité payante. | **Recommandé à titre de pilote**, une fois le code JS/TS présent et les permissions approuvées. |
| Dependency Review Action | Compare les nouvelles dépendances dans une PR et peut échouer selon un seuil de sévérité. | Disponible pour dépôts publics ; conditions payantes possibles pour privés. | **Recommandé**, seuil initial proposé `high` à approuver. |
| Revue humaine + branch protection | Conditionne la fusion à une revue explicite et à des checks. | Les protections de branche sont disponibles sur dépôts publics GitHub Free, mais le détail des contrôles dépend du plan/de la configuration. | **Indispensable** après accord avec #20. |

Sources officielles, consultées le 12/12/2026 :
- https://docs.github.com/en/copilot/how-tos/copilot-on-github/set-up-copilot/configure-code-review
- https://github.com/features/copilot/plans
- https://docs.github.com/en/copilot/reference/copilot-billing/models-and-pricing
- https://docs.github.com/en/code-security/reference/code-scanning/troubleshoot-analysis-errors/private-repository-enablement
- https://github.com/github/codeql-action
- https://github.com/actions/dependency-review-action
- https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-protected-branches/about-protected-branches

## Décisions proposées (nécessitent approbation explicite)
1. **NE PAS activer** de workflow ou de règles bloquantes dans cette PR. Les modèles YAML sont archivés dans `docs/security/workflow-templates/`, donc GitHub Actions ne les interprète pas comme workflows actifs.
2. Après validation, copier `dependency-review.yml` sous `.github/workflows/` et valider l'exécution sur une PR de test. Seuil provisoire : vulnérabilités **high et critical** bloquantes **uniquement si le check est rendu requis** dans les règles de branche.
3. Pour CodeQL, privilégier « default setup » GitHub si compatible avec le code et la configuration existante; sinon utiliser le modèle avancé fourni (ne pas faire fonctionner default et advanced simultanément).
4. Ne rendre le check `dependency-review` ou `codeql-analysis` **requis** qu'après une exécution concluante et le nom réel du check confirmé. Les alertes CodeQL ne bloquent pas automatiquement la fusion : la politique de scan et ses règles doivent être configurées et vérifiées.
5. Une approbation humaine explicite reste exigée; **ne jamais compter une éventuelle approbation Copilot** comme revue humaine. Le propriétaire valide les politiques, puis active « Require a pull request », le nombre d'approbations et les checks approuvés. Un dépôt géré par une seule personne peut nécessiter un second relecteur effectif : ne pas configurer un blocage impossible sans stratégie.
6. Ne pas utiliser `pull_request_target`, `write-all` ni jetons personnels pour les PR. Vérifier les paramètres des PR venant de forks.

## Déclencheurs et permissions proposés

| Mécanisme | Déclencheurs | Permissions du `GITHUB_TOKEN` |
| --- | --- | --- |
| Dependency Review | `pull_request` vers `main` (opened / synchronize / reopened) | `contents: read` |
| CodeQL avancé | `pull_request` vers `main`, `push` sur `main`, scan hebdomadaire (si approuvé) | `contents: read`, `security-events: write` |
| Copilot | Demande de revue automatique via paramètres utilisateur / ruleset GitHub | Gouverné par la fonctionnalité GitHub, distinct des workflows Actions |

Pour les PR issues de forks, tester la disponibilité des permissions d'upload CodeQL avant obligation de passage. Pinner les actions à des SHA complets avant l'activation en production, après validation des versions officielles.

## Exemple de procédure de traitement d'une alerte
1. Ouvrir **PR → Checks** et **Security → Code scanning alerts**, ou les logs/summary du job dependency-review.
2. Qualifier : vrai positif / faux positif, sévérité, exploitabilité, impact sur locataires et données personnelles.
3. Ouvrir ou lier une issue sécurité, assigner le correctif, corriger sur la branche de PR sans secrets ni données réelles.
4. Relancer les checks; pour un faux positif, consigner justification, approbateur et date, sans désactiver silencieusement le check.
5. Demander une **validation humaine distincte** et conserver la trace dans la PR avant fusion.

## Protocole d'essai et preuves attendues

### Cas A — Déclenchement
- Attendre que les templates aient été approuvés et activés.
- Créer une PR de test vers `main` avec un simple changement non sensible; vérifier les jobs dans **Checks**.
- Pousser un second commit, vérifier les nouveaux déclenchements; tester éventuellement `reopened`.
- Capturer URL de PR et URL des runs.

### Cas B — Dépendance vulnérable
- Dans une **branche jetable**, et avec **données fictives**, ajouter une dépendance de test connue vulnérable uniquement pour un essai approuvé (aucun déploiement); vérifier l'alerte *Dependency Review* dans le job et le seuil `high`.
- Vérifier qu'un check marqué **required** bloque la fusion. Retirer aussitôt l'exemple et ne jamais fusionner la branche vulnérable.
- Si le système ne trouve pas la dépendance, vérifier manifest et lockfile pris en charge avant de conclure.

### Cas C — CodeQL
- Après intégration de code JS/TS, lancer CodeQL sur une PR; relever l'URL du scan et les résultats. Pour une démo d'alerte, utiliser uniquement un exemple synthétique validé dans une branche jetable sans secrets ou données réelles.
- Vérifier explicitement la politique de blocage configurée : une simple alerte CodeQL ne garantit pas le blocage automatique.

### Cas D — Autorisation humaine
- Vérifier la règle de fusion, les bypass éventuels et la possibilité d'obtenir une approbation humaine valable sur ce dépôt personnel.
- Essayer la fusion d'une PR sans approbation (ne pas la fusionner); documenter l'état de blocage et l'approbation finale.

## Critères d'acceptation #28 : état au 12/12/2026

- [ ] Démonstration réelle sur PR avec jobs actifs : **en attente d'accord et de code**.
- [ ] Démonstration d'un échec bloquant : **en attente d'accord, politique et essai**.
- [x] Permissions minimales **définies dans les modèles** ; contrôle réel et validation humaine restent à activer.
- [x] Étude des outils, coûts/conditions, déclencheurs, limites et procédure d'alertes **documentée**.

**Ne pas fermer #28 tant que les quatre critères d'acceptation ne sont pas vérifiés en environnement réel.**
