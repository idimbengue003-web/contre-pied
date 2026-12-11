# Contre-Pied

Pronostics de tennis de table : les cotes passées au crible, la grosse cote d'abord.

Site statique autonome : un seul fichier (`index.html`), sans serveur, sans build, sans dépendance. Ouvrez-le dans un navigateur et il fonctionne ; vos saisies restent dans votre navigateur (stockage local).

## Ce que fait le site

- **Sunubet (onglet principal)** : matchs de tennis de table **Sunubet** récupérés automatiquement — en direct et à venir — avec le **code de pari** de chaque match (ex. `31689`), les deux cotes et, en direct, les manches et les sets. Le site repère tout seul les **contre-pieds candidats** (grosse cote nettement au-dessus de la petite, écart ≥ 15 % et cote ≥ 2), les résume avec leurs codes en tête de page, et permet de chercher un match par nom de joueur. Actualisation automatique toutes les 45 secondes quand l'onglet est affiché. Source : API publique Sunubet (plateforme SportyTech), non officielle, appelée directement par le navigateur (CORS ouvert par la source).
- **Pronostics** : un verdict par match à venir (données d'exemple, saisie manuelle ou match « suivi » depuis l'onglet Sunubet). La petite cote est toujours écartée ; la grosse cote est conseillée uniquement quand sa valeur estimée est positive (valeur = probabilité estimée × cote − 1).
- **En direct** : taper le nom d'un joueur pour retrouver ses matchs en cours, à venir et ses derniers résultats ; ou lister tous les matchs de tennis de table en cours. Scores issus de la source publique SofaScore (non officielle) ; cette source ne publie pas de cotes.
- **Matchs récents** : tableau des résultats passés, recherche, filtre par tournoi, ajout de résultat, import/export CSV, et comparaison chiffrée de trois stratégies (toujours la grosse cote / toujours la petite / grosse cote seulement si sa valeur estimée est positive).
- **Analyseur** : saisir les deux cotes d'un match pour obtenir la marge du bookmaker, la probabilité implicite de chaque joueur, le seuil de victoires pour être remboursé et la valeur estimée.
- **Suivi des paris** : enregistrer ses paris réels et leur résultat ; réussite et rendement calculés séparément pour les grosses et les petites cotes.
- **Méthode et limites** : le détail des calculs et ce que le site ne sait pas faire.

La probabilité « de forme » est estimée par un Elo recalculé sur les résultats enregistrés, mélangé avec parcimonie à la probabilité du marché (au maximum 50 %, et seulement si chaque joueur compte au moins 3 résultats).

## Comment jouer un contre-pied chez Sunubet

1. Ouvrez l'onglet **Sunubet** : la bande « Contre-pieds candidats » liste les matchs à grosse cote avec leur **code** (ex. `31329`).
2. Ouvrez Sunubet, retrouvez le match par son code (ou le nom des joueurs) et vérifiez que la cote affichée correspond.
3. Misez sur le joueur conseillé (la grosse cote) si le verdict vous convient — puis enregistrez le pari via « Suivre ce pari » pour suivre son résultat dans l'onglet Suivi.

## Limites — à lire avant de parier

- Les joueurs, tournois, scores et cotes fournis au premier lancement dans l'onglet Pronostics sont **fictifs** et marqués « Exemple ». Ils servent uniquement à montrer le fonctionnement.
- Les codes et cotes de l'onglet Sunubet viennent d'une **source publique non officielle** : disponibilité et exactitude sans garantie ; les cotes bougent en permanence, vérifiez le code et la cote chez Sunubet au moment de miser.
- Les scores de l'onglet En direct proviennent d'une source publique non officielle (SofaScore) : disponibilité et exactitude sans garantie, et elle ne publie pas de cotes.
- Les autres onglets (Pronostics, Matchs récents, Analyseur, Suivi) restent manuels : aucun calcul ne « garantit » les meilleurs pronostics ; les estimations restent des estimations.
- Miser toujours sur la grosse cote n'est pas une stratégie rentable prouvée : les travaux sur les paris décrivent un « biais favori-outsider » (*favourite–longshot bias*), surtout étudié sur les courses de chevaux et non vérifié ici pour le tennis de table — voir [l'article Wikipedia](https://en.wikipedia.org/wiki/Favourite-longshot_bias).
- Parier comporte des risques de perte et de dépendance.

## Déploiement

Aucune étape de build : héberger `index.html` tel quel.

- **GitHub Pages** : dépôt public → *Settings* → *Pages* → *Deploy from a branch* → branche `main`, dossier `/ (root)`. La page est servie à `https://idimbengue003-web.github.io/contre-pied/`.
- **Vercel** : projet déjà déployé sur https://contre-pied-rosy.vercel.app/ — chaque `git push` sur `main` redéploie automatiquement (ou ré-importer le dépôt depuis [vercel.com/new](https://vercel.com/new)).
