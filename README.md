# LivePulse

Scores en direct, résultats passés et programme à venir de presque tous les sports, sur une seule page.
Piège-Cote, le détecteur de fausses cotes de tennis de table, est devenu une catégorie du site : tout ce qu'il
faisait avant est conservé.

Site statique autonome : un fichier `index.html` accompagné du dossier `assets/` (photos de fond), sans serveur,
sans build, sans dépendance. Ouvrez-le dans
un navigateur et il fonctionne. Les données arrivent directement de leurs sources publiques, et vos favoris,
signalements et paris restent dans votre navigateur (stockage local) ; rien n'est envoyé ailleurs.

## Ce que fait le site

### Catégorie « Scores » (page d'accueil)

- **16 sports** : football, tennis, basketball, tennis de table, handball, volleyball, hockey sur glace, baseball,
  rugby à XV, football américain, badminton, fléchettes, eSoccer, MMA, football australien et rugby à XIII.
- **En direct, à venir, terminés** : la liste montre d'abord tous les matchs en direct de tous les sports, puis les
  matchs à venir, puis les résultats. Elle se rafraîchit toute seule toutes les 30 secondes quand la page est
  visible.
- **Anciens et récents matchs** : les boutons de jour, le champ de date et le bouton « Aujourd'hui » permettent de
  consulter une journée passée ou à venir (jusqu'à trois jours pour le programme).
- **Recherche et filtres** : par équipe, joueur ou compétition ; par état (en direct, à venir, terminés) ; par
  compétition ; par sport.
- **Vue « En direct » en grandes cartes** : le filtre « En direct » affiche chaque match en cours dans une carte
  (compétition, badge en direct avec la minute ou la manche, score en grand, sport et heure de coup d'envoi) ;
  un clic sur la carte ouvre le même détail que les lignes de la liste.
- **Favoris** : touchez l'étoile à côté d'un match pour suivre une équipe ; le filtre « Favoris » les rassemble.
- **Détail d'un match** : cliquez sur une ligne pour ouvrir le score par période ou par manche, les buts, les
  statistiques comparées et, quand le match existe chez Sunubet, les cotes et le code de pari.
- **Coupon de paris** : touchez une cote Sunubet (1, nul ou 2) dans le détail d'un match pour l'ajouter au coupon.
  La barre flottante affiche la cote totale ; le panneau recense les sélections, la mise et le gain potentiel, puis
  permet de copier le coupon, de le télécharger en .txt et d'ouvrir Sunubet pour recopier chaque match avec son code
  de pari. Aucun pari n'est placé automatiquement : aucun bookmaker ne permet le placement automatique depuis un
  site tiers. Le coupon reste dans le navigateur (localStorage).

### Catégorie « Piège-Cote »

Les huit onglets d'origine sont inchangés : Sunubet (matchs de tennis de table avec codes de pari et cotes, alertes
de fausse cote probable), Signalements, Pronostics, En direct, Matchs récents, Analyseur, Suivi des paris, Méthode et
limites.

Les anciennes adresses (`#sunubet`, `#pronostics`, `#en-direct`…) ouvrent toujours l'onglet correspondant.

### Adresses

- `index.html` ou `#scores` : tous les sports, aujourd'hui.
- `#scores/football`, `#scores/tennis`, `#scores/handball`… : un seul sport (remplacez par l'identifiant du sport,
  par exemple `tennis-de-table`, `hockey`, `rugby`, `football-americain`, `flechettes`, `mma`).
- `#piege-cote/sunubet`, `#piege-cote/pronostics`… : un onglet de la catégorie Piège-Cote.

## Sources des données

- **Sunubet** (source publique non officielle) : matchs en direct et à venir de tous les sports proposés, avec les
  cotes et les codes de pari. Elle sert aussi à la catégorie Piège-Cote.
- **ESPN** (source publique non officielle) : résultats par date du football, tennis, basketball, hockey, baseball,
  rugby à XV, football américain, volleyball, MMA, football australien et rugby à XIII.
- **SofaScore** (source publique non officielle) : scores de l'onglet « En direct » de Piège-Cote, comme avant,
  et matchs en direct supplémentaires pour la catégorie Scores (les seize sports). Elle passe par des relais
  publics d'accès, qui peuvent être lents ou indisponibles ; en cas d'échec, la liste en direct continue
  d'être alimentée par Sunubet et ESPN.

AiScore a servi de modèle, mais ses données ne sont pas librement réutilisables : le site ne les utilise pas.

## Limites à connaître

- **Pas d'historique** pour le tennis de table, le handball, le badminton, les fléchettes et l'eSoccer : ces sports
  s'affichent en direct et à venir, le jour où leurs matchs sont joués. Le site le signale sur les jours passés.
- **Vue d'ensemble** : sur « Tous les sports », les matchs en direct sont tous affichés ; les autres (à venir,
  terminés) sont limités à 300 par sport, et les résultats ne portent que sur les principales compétitions
  suivies par ESPN. Ouvrez un sport pour avoir sa liste complète.
- **Programme limité à trois jours** pour la plupart des sports ; au-delà, seules les compétitions suivies par ESPN
  annoncent leurs matchs.
- **Aucune garantie** : ces sources peuvent refuser de répondre, changer de forme ou afficher une cote dépassée.
  Vérifiez toujours la cote et le résultat sur le site officiel de l'opérateur avant de miser. Le site ne conseille
  aucun pari.
- Certaines compétitions d'un même sport peuvent porter deux noms proches selon la source ; le site réunit celles
  qui diffèrent seulement par le pays indiqué.

## Emplacements publicitaires

Quatre emplacements sont réservés et affichent, tant qu'ils sont vides, un cadre pointillé avec le format conseillé :

| Emplacement | Où | Format conseillé |
| --- | --- | --- |
| `haut` | bandeau au-dessus de la liste des sports | 728 × 90 (320 × 100 sur téléphone) |
| `milieu` | encart dans la liste, entre deux compétitions | 300 × 250 |
| `bas` | bandeau en bas de page | 970 × 90 |
| `colonne` | colonne à droite de la liste sur grand écran | 300 × 600 |

Pour les remplir, ouvrez `index.html` dans un éditeur de texte et cherchez la ligne :

```js
const PUBLICITE = { haut: '', milieu: '', bas: '', colonne: '' };
```

Collez entre les apostrophes de chaque emplacement le code fourni par votre régie publicitaire (Google AdSense ou
une autre), en écrivant `<\/script>` à la place de `</script>` à l'intérieur de ce code, puis enregistrez le fichier.
Par exemple, pour un bandeau fourni par une régie :

```js
const PUBLICITE = {
  haut: '<script async src="[adresse du script de votre régie]" crossorigin="anonymous"><\/script>' +
        '<ins class="annonces" style="display:block" data-ad-slot="[identifiant de l\'emplacement]"></ins>' +
        '<script>(annonces = window.annonces || []).push({});<\/script>',
  milieu: '', bas: '', colonne: ''
};
```

Remplacez le contenu des crochets par les valeurs données par votre régie ; l'exemple n'est pas un code utilisable
tel quel. Certaines régies demandent une validation du site avant de diffuser des annonces.

## Personnalisation

- **Nom du site** : « LivePulse » apparaît dans le titre de l'onglet, l'en-tête et les textes. Pour le changer,
  recherchez « LivePulse » dans `index.html` et remplacez-le partout (y compris la constante `NOM_DU_SITE`).
- **Photos de fond** : elles sont dans le dossier `assets/` — `hero-stade.jpg` derrière le titre, `fond-foule.jpg`
  en fond de page voilé, `tennis-table.jpg` derrière le bandeau Piège-Cote et `pied-stade.jpg` en pied de page.
  Pour les remplacer, déposez vos images avec les mêmes noms de fichier ; les voiles sombres (réglés dans le CSS
  de `.entete`, `body`, `.bande-piege` et `.pied`) garantissent la lisibilité du texte.
- **Jour de départ, nombre de matchs, sports suivis** : ils se règlent dans le script « scores » de `index.html`
  (recherchez `const SPORTS`, `LIMITE_VUE_GENERALE` et `JOURS_A_VENIR`).

## Déploiement

Aucune étape de build : héberger `index.html` tel quel.

- **GitHub Pages** : dépôt public → *Settings* → *Pages* → *Deploy from a branch* → branche `main`, dossier `/ (root)`.
- **Vercel** : importer le dépôt depuis [vercel.com/new](https://vercel.com/new) ; chaque mise à jour de `index.html`
  sur la branche principale redéploie le site.

Adresses utilisées pour le site : GitHub Pages `https://idimbengue003-web.github.io/contre-pied/` et Vercel
`https://contre-pied-rosy.vercel.app/`. Elles servent la version actuelle dès que cette branche est déployée.

Les favoris (étoile) et les données de Piège-Cote (signalements, pronostics, paris) sont enregistrés dans le
navigateur de chaque visiteur ; ils ne suivent pas d'un appareil à l'autre et ne sont pas perdus lors d'une mise à
jour du fichier.
