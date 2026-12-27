# Artworks élite — Xmas Tycoon

Collection de 9 artworks débloqués à 100 % des objectifs des 3 mandats
en un mandat et demi. Les images pleine résolution vivent ici, hors du
fichier du jeu : le jeu ne charge que les vignettes, et l'image complète
uniquement quand le joueur ouvre ou télécharge l'artwork.

## Contenu

- `artworks/` — 9 WebP pleine résolution, 1088 × 1952, 8,7 Mo au total
  (0,76 à 1,04 Mo pièce).
- `vignettes/` — les mêmes en 480 px de large, qualité 75, 209 Ko au
  total, environ 23 Ko pièce : assez légères pour être embarquées en
  base64 dans le jeu si on veut une galerie visible hors ligne, ou
  servies depuis ce dépôt comme le reste.
- `manifest.json` — pour chaque artwork : identifiant, titre, chemins,
  dimensions, poids, empreinte SHA-256 du fichier pleine résolution.

Les deux versions écartées cette nuit (SAGE en dôme, Derniers foyers hors
Samoa) ne sont pas dans le paquet.

## Dépôt sur GitHub

1. Créer un dépôt public, par exemple `xmas-tycoon-artworks`.
2. Y déposer le contenu de ce dossier tel quel (`artworks/`,
   `vignettes/`, `manifest.json`).
3. Les URLs brutes prennent alors la forme :
   `https://raw.githubusercontent.com/<compte>/xmas-tycoon-artworks/main/artworks/01-chambre-des-jumeaux.webp`

Un dépôt public suffit : ce sont des récompenses à télécharger, pas des
secrets. Le déblocage reste contrôlé côté jeu ; quelqu'un qui connaît
l'URL peut voir l'image, comme pour tout artwork publié.

## Intégration au jeu

Le jeu garde une constante de base et lit le manifeste à l'ouverture de
la galerie :

```js
const ARTWORKS_BASE = "https://raw.githubusercontent.com/<compte>/xmas-tycoon-artworks/main/";
const manifest = await fetch(ARTWORKS_BASE + "manifest.json").then(r => r.json());
// vignette : ARTWORKS_BASE + a.vignette
// pleine résolution et téléchargement : ARTWORKS_BASE + a.fichier
```

- Galerie : vignettes affichées, cartes verrouillées en silhouette tant
  que le déblocage élite n'est pas atteint.
- Clic sur une carte débloquée : chargement de la pleine résolution,
  bouton « Télécharger » pointant sur la même URL.
- Hors ligne ou dépôt injoignable : la galerie affiche les vignettes
  embarquées et un message, le reste du jeu n'est pas affecté.
- Nouvelle collection plus tard : ajouter les fichiers et les entrées
  du manifeste, aucun changement de code si les identifiants suivent le
  même schéma.

## Vérification

L'empreinte SHA-256 de chaque fichier est dans `manifest.json` : après
le dépôt, un téléchargement de contrôle peut être comparé à l'empreinte
pour prouver que le fichier servi est bien celui validé.
