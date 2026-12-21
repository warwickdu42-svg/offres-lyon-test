# Offres Lyon · Refonte de la copie de test

## Deuxième version · navigation et cartes

[Ouvrir la version de test](https://warwickdu42-svg.github.io/offres-lyon-test/#julien)

Cette version remplace la première présentation. Elle conserve le mode test, les deux thèmes, les règles de classement et les actions métier.

| Zone | Décision et règle de conception |
| --- | --- |
| Navigation | À partir de 1 150 px, les listes et leurs compteurs sont fixes à gauche. Les filtres passent à droite et les offres au centre. L’objectif est de retrouver les commandes sans remonter la page. Les onglets restent horizontaux en dessous de ce seuil. |
| Identité | La silhouette de Lyon est un dessin SVG original créé pour cette interface. Il donne un repère local sans téléchargement supplémentaire. Les monogrammes sont issus des noms et ne représentent pas des logos officiels. |
| Suivi | Les cinq indicateurs partagent un bandeau. Les relances sont distinguées par un libellé, une horloge et une couleur. Les commandes défilent horizontalement sur écran étroit. |
| Cartes | Les fiches larges rapprochent le titre et le salaire mensuel, avec les données de contrat sur une ligne et les six statuts sous la description. Les fiches étroites conservent une grille de caractéristiques. La sélection est à droite. |
| Tableau | La dernière colonne reste accessible pendant le défilement dans les zones étroites. Les en-têtes restent lisibles. |
| Libellés | Ajout de « Mes listes », « Offres de … » et « Offres à trier ». Les intitulés de statut et les actions sont conservés. |

Les seuils, le bleu nuit et le choix de l’illustration sont des décisions propres au projet. La disposition plus large montre moins de cartes côte à côte sur ordinateur. À 1 280 px, la première carte mesure 275 px de haut sur les données d’essai, contre 475 px pour la première refonte. À 375 px, elle passe de 520 à 484 px.

### Vérifications de la deuxième version

- 34 nouvelles captures locales dans `captures/v2/` sur les mêmes données fictives, à 375, 768, 1 280 et 1 920 px, en clair et sombre. Le tableau demande 72 px de défilement horizontal à 768 px et aucun à 1 280 et 1 920 px dans cet essai. Les textes réels peuvent modifier ces mesures.
- Tests locaux des filtres, tris, listes, statuts, sélection, transfert, annulation, relance, attribution, thèmes et clavier. Aucun POST tenté et aucune erreur console observée sur les parcours clavier. Contrôles supplémentaires à 320, 390, 961, 1 150 et 1 440 px avec simulation de panne et de partage.
- Pour revenir à la première refonte sur le dépôt de test, restaurer uniquement `index.html` depuis `13608cb`. Pour retrouver la copie isolée sans refonte, suivre la procédure en fin de rapport. Le report en production reste à décider.

## Première version · historique

21 décembre 2026 · [Ouvrir la copie](https://warwickdu42-svg.github.io/offres-lyon-test/#julien)

La version visuelle publiée correspond au commit `87f9bb5` du dépôt de test. Le site d’origine et la feuille partagée n’ont reçu aucune modification. La copie lit les offres réelles. Elle ne sert pas à conserver des candidatures.

## Décisions et règles de conception web-assets

| Zone | Changement et justification |
| --- | --- |
| Base visuelle | Couleurs par rôle, contrastes et chiffres tabulaires pour comparer les offres. Les polices système remplacent les trois familles distantes pour éviter les requêtes externes et les décalages au chargement. Les couleurs du manifeste et du navigateur suivent la nouvelle palette. |
| En-tête et listes | Conserver les gestes familiers et montrer directement l’outil. Les compteurs restent dans les onglets, avec un soulignement actif. Le choix du thème est mémorisé parmi les préférences de test. |
| Suivi | Rendre les alertes et la période identifiables. Chaque tuile associe un chiffre à un libellé et à une icône sur ordinateur. Les pastilles horizontales restent disponibles sur téléphone. |
| Filtres | Regrouper les réglages liés et faciliter le retour aux résultats. Séparateurs, états sélectionnés, retour du focus et fermeture par Échap. Le panneau ouvert rend le reste de la page inactif. |
| Cartes | Faciliter la comparaison. Les quatre informations principales occupent deux colonnes. Les titres sont des liens bleus, les salaires renseignés restent identifiables par leur unité. Les six statuts sont directs. Déplacer se déplie dans la carte et conserve le défilement interne si nécessaire. |
| Tableau | Garder les mots lisibles et les colonnes accessibles. En-tête fixe, survol, région navigable au clavier et défilement interne sur écran étroit. À 768 px, 107 px de défilement horizontal au lieu de 347 sur le jeu d’essai. |
| Sélection et retour d’action | Rendre la sélection explicite et l’action réversible. La position du message Annuler s’adapte à la hauteur de la barre groupée. Les commandes reconstruites retrouvent le focus lorsqu’elles restent disponibles. |
| Téléphone | Agrandir les cibles et limiter les mouvements. À 375 px, statut et Déplacer passent de 31 à 44 px, puces de 29 à 44 px, case des cartes de 18 à 44 px de zone activable. Le défilement animé respecte la préférence de réduction des mouvements. |

Le guide ne fixe ni les teintes exactes, ni les seuils de grille, ni la police, ni la présentation du sélecteur. Les choix retenus gardent le bleu, les commandes aux mêmes endroits et une densité compatible avec plusieurs milliers d’offres. La hauteur de la première carte à 375 px passe de 379 à 520 px sur l’échantillon. C’est la contrepartie des cibles agrandies et des deux colonnes.

**Textes.** Ajout du titre « Filtres » sur ordinateur, du groupe « Thème » et des intitulés accessibles « Automatique », « Clair », « Sombre » et « Tableau des offres ». Aucun statut ni libellé métier renommé. Le bandeau de test et le nom du manifeste proviennent de l’étape d’isolement.

**Ressources.** [Lucide](https://github.com/lucide-icons/lucide/tree/main/icons), contributeurs Lucide et Feather. Tracés regroupés en symboles SVG dans index.html, dimensions et couleur pilotées par CSS. Notices ISC et MIT intégrées au HTML. Les icônes de l’application installable restent intactes.

## Vérifications et limites

- Chrome local, 84 offres fictives. Captures aux largeurs 375, 768, 1280 et 1920 en clair et sombre. 34 images avant et 34 après, dans `captures/avant/` et `captures/apres/`, exclues de Git. Les captures montrent les cartes, filtres ou tableau selon la largeur, menus et sélection.
- Sur ces huit configurations, essais des listes, tuiles, filtres, tris, résultats vides, pagination, six statuts, relance, annulation, transfert, attribution, sélection, thèmes et rechargement. Parcours clavier de la navigation, du statut et du menu. Aucune erreur console relevée sur le parcours clavier. Les requêtes d’offres ont été interceptées localement, sans tentative de POST.
- À 320, 390, 961 et 1440 px, contrôles complémentaires de sélection Ctrl et Maj, actions groupées, cache hors connexion et disparition du statut après rechargement. Presse-papiers et partage simulés, aucun message envoyé.
- Contrastes calculés sur la palette. Bordure des commandes sur surface claire 3,66:1 et sombre 4,86:1. Texte d’alerte sur fond clair 5,63:1. Ces mesures ne certifient pas une conformité WCAG complète.
- Vérification en ligne sur les deux sites. 4 143 offres chargées au moment du contrôle. Bandeau de test présent sur la copie. Le statut Intéressé a disparu au rechargement et est resté désactivé après actualisation. Pas d’erreur console observée. Le contrôle réseau détaillé des POST a été fait localement. Pas de capture réseau du site public.
- À vérifier sur téléphone physique, notamment les encoches, le partage natif et les très longs intitulés. La vue Tableau conserve un défilement horizontal si nécessaire. La mise en service sur le site d’origine reste à décider.

## Isolement et historique

Les règles d’attribution, filtres, tris, salaire, dates, relances et API sont conservés. Le mode test garde les actions en mémoire, bloque les écritures et suspend la synchronisation périodique. Les préférences et la copie des offres ont leurs propres clés. La navigation utilise toujours history.replaceState. Aucun framework ni compilation.

La branche locale `refonte-locale` et la branche distante `main` ont été enregistrées séparément car le terminal ne résolvait pas github.com. Les arbres Git ont été comparés avant publication. Les identifiants de commits diffèrent. Pour continuer depuis GitHub, récupérer main dans le clone de test propre avec `git fetch origin`, `git switch main` puis `git merge --ff-only origin/main`. Ne pas forcer de push.

## Revenir en arrière

1. Dans le clone de test, vérifier avec `git remote -v` que seule la destination offres-lyon-test est présente et avec `git status` que les changements locaux sont sauvegardés.
2. Sur main à jour, `git restore --source=copie-isolee -- index.html manifest.webmanifest` restaure l’ancienne présentation avec les protections. Tester avant de créer un nouveau commit. Garder les captures exclues et revérifier la destination avant toute publication.
3. Le tag `origine` correspond au site sans protections. Le consulter avec `git diff origine copie-isolee -- index.html manifest.webmanifest`. Ne pas publier ce tag comme version de test et ne pas ouvrir sa page avec les vraies données.

## Report futur, non effectué

Partir d’une branche neuve de la production à jour. Comparer les changements depuis copie-isolee et reprendre seulement les styles, symboles et licences, gabarits, commandes de thème, gestion du focus et ajustements d’affichage utiles. Garder les évolutions métier de la production. Ne jamais remplacer en bloc son index.html. Conserver ses clés de stockage, son API, son cache, sa synchronisation, son manifeste et son indexation. Écarter MODE_TEST, le bandeau, les noms de test et noindex. Refaire les essais avec des données isolées avant toute décision de publication.
