# Design system du MVP

**Statut** · Proposition relue sur mobile et Web, en attente de validation

**Ticket** · [#16](https://github.com/Ahmed-boubeh/car-rental-platform/issues/16)

Le design system sert aux opérations du comptoir, de la réservation au règlement. Les interfaces mobile et Web partagent les libellés, le sens des couleurs et les états métier. L’espace disponible détermine la présentation. [Périmètre du MVP](../product/mvp.md) · [Parcours #15](https://github.com/Ahmed-boubeh/car-rental-platform/pull/39/files)

## Palette fonctionnelle

| Usage | Texte ou bordure | Fond | Application |
|---|---|---|---|
| Texte principal | `#182230` | `#FFFFFF` ou `#F5F7FA` | Titres, valeurs, contenu |
| Texte secondaire | `#475467` | `#FFFFFF` ou `#F5F7FA` | Aide, métadonnées et descriptions |
| Action principale | `#FFFFFF` | `#075E54`, survol ou pression `#064940` | Une action principale visible par étape |
| Lien ou focus | `#1D4ED8` | `#FFFFFF` ou `#F5F7FA` | Lien souligné et contour de focus, avec un espace clair entre le contour et un bouton coloré |
| Bordure de contrôle | `#64748B` | `#FFFFFF` ou `#F5F7FA` | Champ, sélection ou contrôle identifié par son contour |
| Succès | `#14532D` | `#DCFCE7` | Réservation confirmée ou retour enregistré |
| Avertissement | `#713F12` | `#FEF3C7` | Départ menacé, solde à régler ou confirmation à vérifier |
| Erreur ou blocage | `#991B1B` | `#FEE2E2` | Correction nécessaire, action refusée ou véhicule indisponible |
| Information | `#1E3A8A` | `#DBEAFE` | Information de contexte ou état en cours |
| Commande indisponible | `#475467` | `#E2E8F0` | Action momentanément indisponible, avec raison lisible au besoin |

Chaque statut associe un libellé court à une icône et une couleur. Un véhicule retourné peut encore avoir un solde dû ou une caution à traiter. Ces trois informations s’affichent distinctement. Les paires texte et fond ont un contraste calculé d’au moins 4,5:1. La bordure de contrôle dépasse 3:1 sur les deux fonds prévus. Vérifier le rendu de chaque état dans les maquettes et l’interface, notamment le focus, les bordures et les valeurs sur fond coloré. [WCAG 2.2](https://www.w3.org/TR/WCAG22/)

## Typographie et espacement

| Élément | Taille de base | Hauteur de ligne | Graisse |
|---|---:|---:|---:|
| Titre d’écran | 24 | 34 | 600 |
| Titre de section | 20 | 30 | 600 |
| Texte courant et saisie | 16 | 24 | 400 |
| Bouton et libellé de champ | 16 | 24 | 600 |
| Aide secondaire | 14 | 22 | 400 |

Inter est proposé pour le français et Noto Sans Arabic pour l’arabe, avec repli sur la police système. Les tailles sont en px CSS sur le Web et en unités logiques sur mobile, avec mise à l’échelle du texte selon l’appareil. Les champs, boutons et cartes doivent grandir avec les libellés. Vérifier les lettres arabes et leurs diacritiques dans une ligne à hauteur normale et dans un texte agrandi. [Noto Arabic](https://github.com/notofonts/arabic)

Utiliser une échelle d’espacement de 4, 8, 12, 16, 24 et 32. Garder le libellé, son champ et son aide dans le même groupe. Laisser plus d’espace entre deux groupes qu’entre leurs éléments. Sur petit téléphone, afficher les étapes en une colonne avec une action principale accessible lorsque le clavier est ouvert. Sur ordinateur, le planning peut utiliser un tableau sémantique et afficher une liste équivalente lorsque l’espace manque.

## Composants et états

| Composant | Usage | États et comportement attendus |
|---|---|---|
| Bouton et lien | Confirmer, revenir, ouvrir un dossier ou lancer une action sensible | Repos, survol Web, focus, pression, en cours et indisponible. Pendant une écriture, annoncer l’état et empêcher une seconde activation de la même action. Afficher la raison et la suite possible quand une action est bloquée. |
| Champ et groupe de dates | Client, véhicule, prix, période et état des lieux | Vide avec libellé visible, saisi, focus, erreur et lecture seule. Conserver la valeur après erreur. Rattacher le message au champ. Les dates peuvent être saisies au clavier et choisies dans un calendrier. |
| Carte ou ligne de dossier | Véhicule, réservation, départ et retour | État, sélection, indisponibilité et prochaine action. Utiliser un lien ou bouton explicite. Sur le planning Web, proposer une action clavier pour changer les dates ou le véhicule. |
| Liste de résultats et planning | Accueil Aujourd’hui, recherche et disponibilité | Chargement, liste remplie, liste vide, filtre sans résultat, erreur et relance. La vue liste conserve les filtres et les actions du tableau. Annoncer le nombre de résultats après filtrage sans déplacer le focus. |
| Badge d’état et récapitulatif | Statut du dossier, solde, caution | Libellés séparés et lisibles, même sans couleur. Regrouper le prix, les règlements et le solde. Afficher la caution dans son propre bloc. |
| Alerte et résumé d’erreurs | Conflit, permission refusée, résultat incertain | Décrire le problème et l’action possible. Si la confirmation a pu aboutir avant une coupure, afficher « Vérifier la confirmation » et reprendre la même opération. Un véhicule indisponible invite à changer les dates ou le véhicule en gardant la saisie. |
| Dialogue de validation | Action sensible avec montant ou conséquence | Donner un titre, le montant ou la conséquence, et des actions claires. À la fermeture, rendre le focus au déclencheur ou à son équivalent logique. |

## Français, arabe et accessibilité

- Afficher « Français » et « العربية » dès le départ. Conserver le dossier ouvert, les valeurs saisies et l’étape lors d’un changement de langue. En arabe, appliquer le sens RTL au document et aux composants. Inverser les seuls pictogrammes directionnels utiles. Isoler les immatriculations, téléphones et références dans le sens adapté et formater les horaires et montants avec la locale. [W3C — Sens de lecture HTML](https://www.w3.org/International/questions/qa-html-dir)
- Viser une cible tactile de 48 × 48 unités logiques sur téléphone, avec un espace suffisant entre les actions. Préserver la lecture et l’accès au bouton principal avec une grande taille de texte, un petit écran ou le clavier ouvert. Vérifier les libellés et annonces avec VoiceOver et TalkBack. [Accessibilité Android](https://developer.android.com/guide/topics/ui/accessibility/apps) · [Accessibilité Apple](https://developer.apple.com/design/human-interface-guidelines/accessibility)
- Sur le Web, garder un ordre clavier cohérent avec l’ordre visuel. Rendre le focus visible et le préserver après filtrage. Lors d’une soumission bloquée, placer le focus sur le résumé d’erreurs ou sur le premier champ invalide. Vérifier le zoom texte à 200 % et, séparément, la mise en page à 320 px CSS. Le planning peut afficher la vue liste à cette largeur. [WCAG 2.2](https://www.w3.org/TR/WCAG22/)

## Vérifications prévues et décisions ouvertes

- Pour les maquettes #17 et #18, vérifier en français et en arabe un écran de départ, un formulaire avec erreur et un retour où le solde et la caution restent distincts. Tester également le conflit et le changement de langue pendant la saisie.
- Valider avec l’agence la lisibilité des deux polices et les mots arabes des actions et des états.
- Retenir, lors des maquettes, la disposition du planning et le point de bascule vers la liste en fonction de l’espace utile. Confirmer l’emplacement des actions mobiles avec le clavier ouvert.
- Les deux agents Mobile et les deux agents Web ont comparé leurs propositions. Les contrastes des couleurs ont été calculés. Les essais sur appareil, au clavier et avec lecteur d’écran restent à faire sur leurs supports respectifs.
