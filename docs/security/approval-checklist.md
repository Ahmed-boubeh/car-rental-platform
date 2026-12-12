# Ticket #28 — Gate de validation avant activation

Le dépôt **est public** au jour de l'étude. La sécurité financière et les données clients de location exigent de minimiser l'exposition. Ne jamais ajouter de secrets ou de dossiers réels dans les PR.

## Accord produit / propriétaire
- [ ] Confirmer le dépôt public ou décider de le rendre privé (réexaminer le coût de CodeQL/Dependency Review).
- [ ] Confirmer le budget et l'éligibilité Copilot Code Review; `oui / non / plus tard`.
- [ ] Choisir `CodeQL default setup` **OU** workflow avancé, et attendre le code pris en charge.
- [ ] Approuver `Dependency Review` et son seuil : `high` proposé.
- [ ] Valider les scans périodiques et consommation de minutes Actions.
- [ ] Autoriser explicitement la création de workflows sous `.github/workflows/`.

## Accord technique / QA (à coordonner avec #20 et #22)
- [ ] Confirmer que les workflows exécutent bien sur PR vers `main`.
- [ ] Vérifier les noms exacts et résultats des checks **avant** de les rendre requis.
- [ ] Définir la stratégie de revue humaine (un propriétaire qui crée sa propre PR ne peut pas constituer à lui seul une revue indépendante).
- [ ] Tester le blocage sur un cas synthétique et sans fusion.
- [ ] Vérifier les permissions minimales, forks et absence de secrets.
- [ ] Vérifier la politique de dérogation documentée, auditable et limitée.
- [ ] Conserver les liens des PR de test et runs de démonstration dans #28.

## Décision
Date : _à renseigner_

Décideur : _à renseigner_

Résultat : _en attente_

Risques acceptés / restrictions : _à renseigner_
