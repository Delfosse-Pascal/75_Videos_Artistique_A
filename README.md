# Galerie hors-ligne — Pascal Delfosse

<!-- bloc-github:debut -->
> 📦 **Dépôt GitHub de la collection « 75_Videos_Artistique_A »** — fichiers texte uniquement ; les médias restent sur le site.

- 🌐 **Site en ligne** : <https://filedn.eu/llN3kr5vmyEBPIWCwFj3O6h/75_Videos_Artistique_A/index.html>
- 💾 **En local** : copiez le dossier complet (avec les médias) et double-cliquez sur `index.html`.

## 📁 Contenu du dossier

| Dossier | Contenu (premier niveau) |
|---|---|
| racine | HTML : 1 · images : 1 · code : 1 · sous-dossiers (non versionnés) : 2 |
| `musique/` | audio : 7 |
| `videos/` | HTML : 2 · vidéos : 75 · sous-dossiers (non versionnés) : 1 |

## 🚫 Ce que ce dépôt GitHub contient (et ne contient pas)

- Seuls les **fichiers texte** (HTML, CSS, JS, JSON, Markdown, TXT, scripts) de la racine et des sous-dossiers directs sont versionnés, 10 Mo maximum par fichier.
- **Ne sont pas versionnés** : images, audio, vidéos, polices, curseurs, PDF et ebooks, archives, exécutables, ainsi que tous les sous-dossiers de 2e niveau et plus.
- Un clone du dépôt ne contient donc pas les médias : la consultation complète se fait en ligne ou avec une copie locale du dossier.
<!-- bloc-github:fin -->


Site web statique, navigable **hors-ligne** depuis le systeme de fichiers (`file://`).
HTML/CSS/JS pur, sans framework. Tout le CSS/JS necessaire est **inline** ; les ressources externes ne sont qu'un enrichissement.

## Ouverture locale
Double-cliquez sur **`index.html`** a la racine. Aucune installation, aucun serveur requis. Chrome / Firefox / Edge recents.

## Arborescence
```
/
├─ index.html                  ← accueil (cadre = Musiques_Gratuite_M4a.jpg)
├─ Musiques_Gratuite_M4a.jpg          ← image du cadre de l'accueil
├─ videos/
│  ├─ index.html               ← video 1–50
│  ├─ page-2.html              ← video 51–75
│  └─ vignettes/             ← vignettes (posters) extraites par video
├─ musique/                    ← fichiers mp3 SOURCE conserves (section retiree, non referencee)
├─ _menu_targets.json          ← memoire mapping menu (prefixe _, exclu du livrable)
└─ README.md
```

## Fonctionnalites
- **Vignettes sur les lecteurs** : chaque lecteur video porte un `poster` = image extraite de la video (`vignettes/<nom>.jpg`).
- **Image sur le cadre de l'accueil** : la tuile « Vidéos » affiche `Musiques_Gratuite_M4a.jpg`.
- **Tiroir video centre** ; lecteurs **4x plus grands** (`minmax(440px,1fr)`, 16:9).
- **Mouvement** : petales flottants, degrade d'en-tete anime, derive du fond, survol zoom, entree echelonnee. Respecte `prefers-reduced-motion`.
- **Trois menus centres** : principal (11 liens, `target="_blank" rel="noopener"`), social (5), barre d'outils (3 boutons : Police / Accueil / Clair-Sombre).
- **Lightbox** video plein ecran (clic ⌖, fleches, Echap) ; le poster sert d'apercu.
- **Pagination** au-dela de 50 medias. **Persistance** theme/police (`localStorage`).
- **Contraste WCAG AA verifie** (texte >= 4.5:1, UI >= 3:1) clair **et** sombre.

## Section musique retiree
Section/tiroir musique supprimee (page, bouton, pop-up, tuile). Fichiers source `.mp3` **conserves** dans `musique/` (non references).

## Ressources externes (echec silencieux)
Balises CSS/JS avec `onerror="this.remove()"`. Hors-ligne, la page reste fonctionnelle (CSS/JS inline).
`menu.js` distant **exclu** (il fait `header.innerHTML = ... + header.innerHTML`).

## Menu principal — table de mapping verifiee (pre-flight, le 2026-06-06)
| # | Label | URL (relative au domaine) | HTTP |
|---|-------|---------------------------|------|
| 1 | Accueil | `.../index.html` | 200 |
| 2 | Menu Rapide | `.../proget/index.html` | 200 |
| 3 | Aleatoire | `.../aliatoires/index.html` | 200 |
| 4 | Mes Bannieres | `.../Les_Bannieres_De_Pascal/index.html` | 200 |
| 5 | Musique Pascal | `.../Musique_Finale_Pascal/index.html` | 200 |
| 6 | Menu Sociaux | `.../menusociaux/index.html` | 200 |
| 7 | Mon Arts | `.../Mes-videos-Arts/index.html` | 200 |
| 8 | Video en ligne | `.../Video_En_Ligne/index.html` | 200 |
| 9 | Clips Video | `.../clipenligne/index.html` | 200 |
| 10 | Folie De Pascal | `.../Index_De_Folie_De_Pascal/index.html` | 200 |
| 11 | Illution Optique | `.../Optical_Full_Life/index.htm` | 200 |

Toutes les cibles : **200 OK**. Domaine : `https://filedn.eu/llN3kr5vmyEBPIWCwFj3O6h/`.

## Recapitulatif chiffre
- Medias indexes : **75** (0 audio + 75 videos) · Vignettes posters : **75**
- Pages HTML : **3** · Collections : **1**

## Curseurs
Aucun fichier curseur (`.cur` / `.ani`) — non applicable.
