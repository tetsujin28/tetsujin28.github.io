# Site tetsujin28.github.io

Site commun des apps gratuites de Domingo Olmo Martin (Dom), directeur de la photographie : [Bandua](https://github.com/tetsujin28/bandua) (déchargement), [Bandua MHL Companion](https://github.com/tetsujin28/bandua-mhl-companion) (contrôle des rushes reçus), [Lugus Transfer](https://github.com/tetsujin28/lugus-transfer) (transfert) et [Ataecina](https://github.com/tetsujin28/ataecina) (récupération et réparation). Page d'accueil et modes d'emploi en ligne, en Astro.

## Règles de travail

- **Ne rien fusionner ni publier sans le feu vert de Dom.** Toujours passer par une branche et une pull request ; ne jamais pousser directement sur `main`.
- **Aucun tiret cadratin (caractère U+2014)** dans les textes, ni dans les messages de commit. Utiliser virgules, points ou parenthèses.
- Échanges avec Dom en français. Commentaires et messages de commit en français.
- **Toujours en trois langues** (français, anglais, espagnol) : toute nouvelle chaîne de la page d'accueil s'ajoute dans `src/i18n/home.fr.json`, `home.en.json` et `home.es.json`, avec les mêmes clés. Le français vouvoie, l'espagnol tutoie.
- **Textes publics** : ne mentionner que les nouvelles fonctions, les corrections de bugs, les améliorations, ce qui est supprimé et, au besoin, les mises en garde par rapport aux versions précédentes. Jamais les méthodes de travail, les essais ni les tests (ni comment, ni avec quels fichiers, ni ce qui reste à tester). Ne pas évoquer d'hypothétique version Linux : les apps existent pour Windows et macOS.
- Le vert et le rouge sont réservés aux statuts (vérifié, erreur).

## Modes d'emploi

Les modes d'emploi s'écrivent **dans le dépôt de chaque app** (`docs/GUIDE.md`, `GUIDE.fr.md`, `GUIDE.es.md`), qui reste la seule source. Ne jamais corriger `src/guides/*.html` à la main : corriger le `.md` de l'app (par une PR sur son dépôt), puis régénérer.

```
git -C ../bandua pull                          # d'abord, dans chaque dépôt d'app concerné
python3 tools/build-guides.py bandua           # ou lugus ../lugus-transfer, ou all
```

Le script écrit aussi les images (`public/<app>/guide/img/`, `public/assets/`) et la version de chaque app dans `src/lib/versions.json`.

## Organisation

```
src/components/   Home.astro (page d'accueil), GuidePage.astro
src/i18n/         textes de la page d'accueil (fr, en, es)
src/guides/       modes d'emploi générés par tools/build-guides.py
src/lib/          apps.ts (couleurs, descriptions, titres), versions.json, site.ts
src/pages/        routes (anglais à la racine, /fr/, /es/)
public/           images, icônes, robots.txt
tools/            build-guides.py
```

## Commandes

```
npm run dev       # vérifier en local
npm run build     # construire dist/
npm run deploy    # construire et publier sur la branche gh-pages (seulement avec l'accord de Dom)
```
