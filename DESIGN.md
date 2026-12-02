# DESIGN.md · direction artistique de 1kohm.fr

Style retenu par Rudy le 10 octobre 2026 : **variante C, « couche technique cyber »**. Le 13 octobre 2026, Rudy a confirmé qu'on garde cette ligne : seulement de légères modifications, pas de refonte, pas de métaphore ni de décor. C'est un mélange dosé de trois influences :

- **Swiss design** pour la structure : grille de 12 colonnes, alignements stricts, hiérarchie typographique nette, beaucoup d'air.
- **Cyber / technique** pour l'ambiance : fond sombre façon plan d'ingénieur, quadrillage discret, libellés en police mono, codes de référence (PRJ-01, [01]), une seule couleur d'accent.
- **Wabi-sabi** pour l'humain : vraies photos d'atelier et de terrain non retouchées à l'excès, textes sobres, aucune surenchère d'effets. L'imperfection des photos réelles équilibre la rigueur de la grille.

Maquettes de référence (à lire avant tout travail de style) :
`_atelier/maquettes/` (dossier ignoré par git, jamais publié)
- `Technique.dc.html` : l'accueil en style C (référence principale).
- `Eclate.dc.html` : la vue éclatée animée en 2D.
- `Eclate3D.dc.html` : la vue éclatée en 3D isométrique, rotation à la souris. **C'est celle à intégrer.**

Ces fichiers sont au format « canvas » de Claude : du HTML avec des valeurs `{{...}}` calculées par la classe `Component` en bas de fichier. Les traduire en HTML, CSS et JavaScript ordinaires, sans dépendance.

## Couleurs (thème sombre, thème par défaut)

| Rôle | Valeur |
|---|---|
| Fond | `#0B100F` |
| Quadrillage du fond | `rgba(143,168,158,.07)`, lignes de 1px tous les 32px |
| Texte principal | `#E3ECE7` |
| Texte secondaire | `#A9BDB4` |
| Libellés, légendes | `#8FA89E` |
| Filets, bordures | `#22322D` (discret), `#3B5249` (marqué) |
| Accent unique | `#F2A541` (ambre) |
| Texte sur accent | `#0B100F` |
| Carte électronique (illustrations seulement) | `#173A30`, `#3F8A6A` |

Règles :
- Un seul accent. L'ambre sert aux liens actifs, au bouton principal, aux codes de référence, aux équerres du portrait. Jamais en grande surface de fond.
- Pas de dégradé décoratif, pas de néon, pas de lueur (glow), pas de glassmorphism.
- Le quadrillage reste à peine visible. S'il attire l'œil, il est trop fort.

## Thème clair (« tirage papier », disponible par le bouton)

Depuis le 9 novembre 2026, le thème sombre est de nouveau le thème par défaut (le clair l'était du 13 octobre au 9 novembre). Le bouton de thème permet de passer en clair (le choix de la personne est mémorisé). Le thème clair est la version papier du même plan :
- fond `#F3F1EA`, quadrillage `rgba(14,21,18,.06)` ;
- texte `#0E1512`, secondaire `#3D4A45`, libellés `#55655E` ;
- filets `#D5D2C8` et `#9AA59F` ;
- accent `#B86E12` (l'ambre `#F2A541` n'est pas assez contrasté sur fond clair).

Contraste minimum WCAG AA (4,5:1) pour tout texte, dans les deux thèmes.

## Typographie

Polices déjà hébergées dans `assets/fonts/`, aucun appel à Google Fonts.

| Usage | Police | Réglages |
|---|---|---|
| Titres | Archivo | graisse 600, `font-stretch: 92%`, interlettrage `-0.02em` sur les grands titres |
| Libellés, navigation, codes, boutons, chiffres techniques | IBM Plex Mono | 400 ou 500, 11 à 13px, majuscules pour les libellés de type `OBJETS_DÉPLOYÉS` |
| Texte courant | IBM Plex Sans | 400, 16 à 18px, interligne 1,6 |

Échelle indicative en bureau : h1 58px, h2 34 à 44px, h3 24px, texte 16 à 18px, libellés 11 à 13px. Sur téléphone, h1 vers 36px.

## Éléments de signature

- **Pas de barre d'état** au-dessus de l'en-tête (retirée le 9 novembre 2026 pour épurer).
- **Badge de disponibilité** sur le portrait de l'accueil, en haut à gauche : mono 11px majuscules, fond `--bg`, filet `--line`, point en ambre.
- **Logo** (depuis le 3 novembre 2026) : l'emblème 1kohm, le code CMS **102** (résistance de 1 kΩ) entre deux terminaisons, avec deux équerres de sérigraphie en haut à droite et en bas à gauche. Dans l'en-tête, SVG intégré au HTML : 102 et équerres en `currentColor` (`--ink`), terminaisons en `--accent`, il suit donc les deux thèmes. 84 px de large sur ordinateur, 64 px sur téléphone, jamais moins de 48 px ; en dessous, le favicon. Zone de protection : 2 T autour (T = largeur d'une terminaison, environ 7 % de la largeur). Le texte est vectorisé : ne jamais le recomposer en HTML. À ne pas faire : déformer ou faire pivoter, ajouter ou déplacer des équerres, colorer le 102, changer la couleur des terminaisons hors accent ou monochrome, ajouter ombre, dégradé ou lueur. Détail et versions : `CHARTE.md` du pack d'identité (hors dépôt). Fichiers du site : `favicon.svg`, `favicon.ico`, `img/marque/`.
- **Navigation** (depuis le 2 décembre 2026) : `[01] services  [02] projets  [03] salons  [04] à propos  [05] contact`. Technologies sort du menu : la page reste en ligne, ses technologies sont reprises en étiquettes dans /services/.
- **Héros de l'accueil** (2 décembre 2026) : logo complet (emblème + signature 1kohm, SVG intégré, `currentColor` et terminaisons en `--accent`) à gauche, phrase de l'entreprise et deux boutons à droite. Plus de portrait ni de badge sur l'accueil : ils sont sur /a-propos/.
- **Actualité** : bandeau sous le héros, visible sans défiler. Modèle par défaut `.actu` aux couleurs du site (filet ambre à gauche, image facultative, bouton `./en-savoir-plus`), gardé en commentaire dans `index.html`. **Exception voulue par Rudy (2 décembre 2026)** : l'actualité Le Grand Débrief reprend la charte de legranddebrief.com (orange `#FF5B22`, bleu nuit `#18184A`, Big Shoulders Display 900 et Schibsted Grotesk, polices `assets/fonts/gd-*`), avec les photos détourées des deux intervenants qui dépassent du bandeau. Ces couleurs et polices ne servent nulle part ailleurs.
- **Reconnaissances** : cinq depuis le 2 décembre 2026 (juge CES Innovation Awards 2027 en tête). Cinq colonnes sur ordinateur, rangée qui défile sur tablette et téléphone.
- **Cartes Services** : numérotées `01 / 03 · cadrer`, première carte avec filet ambre en haut, petite flèche entre les cartes sur ordinateur, rangée qui défile sur téléphone.
- **Boutons** : texte façon commande, `./voir-les-services` (fond ambre) et `./nous-contacter` (bordure `#3B5249`). Coins droits, pas d'arrondi.
- **Photos** : elles doivent être mises en valeur. Privilégier celles des appareils SONY, puis FUJIFILM, NIKON ou CANON, et lire les commentaires Finder que Rudy laisse sur ses photos.
- **Portrait** : légèrement désaturé (`grayscale(.85) contrast(1.1) brightness(.9)`), fines lignes de balayage par-dessus, quatre équerres ambre aux coins, légende mono `Rudy Houque · directeur technique · Lille` (« IMG_001 · opérateur » retiré le 15/10/2026 à la demande de Rudy).
- **Panneau de chiffres** : cases bordées, libellé mono en majuscules avec tiret bas (`COMPTES_ACTIFS`), valeur en Archivo 40px, sous-titre court, petite icône filaire animée. Règle de l'accueil : un bloc = un sujet. Chaque ligne a un en-tête (logo en une couleur, filet, petit titre ambre, titre) puis trois cases. Une seule ligne en haut de l'accueil : BLUEGRioT (70+ projets dirigés, 270+ propositions techniques, 10 ans de direction technique). Le CES a été déplacé le 15 octobre 2026 dans « Salons & veille » : bandeau « Juge des CES Innovation Awards 2027 » avec paillettes animées (seul effet « festif » du site), puis photo et trois tuiles (8 éditions, Média accrédité, Sur scène). LocaCup n'est pas dans les chiffres : il vit dans sa carte projet et le parcours.
- **Icônes filaires animées** : traits fins, une seule couleur, animation discrète. Pour un projet ou un salon, partir du vrai logo s'il existe dans `~/PortfolioWeb/Ressources/` (LocaCup, CES) et le reproduire fidèlement. Sinon, dessiner l'objet (cintre, chaussure pour #Choose) dans le même style.
- **Cartes projet** : bordure `#22322D`, code `PRJ-01 · RETAIL · 2019` en ambre, titre Archivo, étiquettes techniques en mono (`THREAD · RFID · BASSE CONSO`), icône filaire du projet. Au survol : léger soulèvement, et la photo du projet laisse place à une photo de Rudy en situation sur ce projet.
- **Reconnaissances** : mises en avant, avec leurs visuels (plateau BFM Lille, HDF100, plaque Stratégies 2019, vidéo Thread Group), éventuellement en carrousel simple. Elles doivent apparaître tôt sur l'accueil.
- **Pied de page** : `EOF · 1kohm.fr · Rudy Houque` et `1 kΩ : la résistance de base de tout montage`.

Les termes à l'allure de code restent lisibles par un recruteur : un libellé technique est toujours accompagné d'un sous-titre en français normal.

## Vue éclatée (pages projet)

Une vue éclatée animée par projet, en 3D isométrique, sur le modèle de `Eclate3D.dc.html`. Première à intégrer : le cintre connecté.

- CSS 3D (`perspective`, `transform-style: preserve-3d`, `rotateX` puis `rotateZ` sur la scène, `translateZ` par couche). Pas de WebGL, pas de bibliothèque.
- Les couches s'écartent en 900ms, courbe `cubic-bezier(.22,1,.36,1)`, décalage de 70ms entre couches. Les étiquettes apparaissent ensuite et restent toujours face à l'écran.
- Rotation lente automatique, arrêtée dès que la personne fait glisser. Glisser pour pivoter (souris et doigt), flèches du clavier, Entrée pour éclater ou rassembler.
- L'animation démarre quand la vue entre dans l'écran (IntersectionObserver), pas au chargement.
- `prefers-reduced-motion` : pas de rotation automatique, pas de transition, vue éclatée affichée directement.
- Sur téléphone : scène réduite (`scale`), étiquettes sous la scène plutôt qu'à côté si la place manque.
- Accessibilité : la scène a un `aria-label` et la liste des couches existe aussi en texte HTML à côté.
- Confidentialité : schéma de principe uniquement, aucune référence de composant, aucun détail de fabrication. Mention `schéma de principe · échelle libre`.
- L'ordre des couches du cintre reste à confirmer par Rudy.

Idées pour la suite, à ne faire qu'avec l'accord de Rudy : #Choose (semelle, carte, batterie, bobine de recharge, fibre optique) et Locacup (schéma d'architecture du service).

## Mouvement

- Durées : 150 à 250ms pour les survols, 400 à 900ms pour les entrées de section. Jamais plus d'une seconde.
- Courbes : `cubic-bezier(.22,1,.36,1)` pour les entrées, `ease-out` pour les fondus.
- Seulement `transform` et `opacity`.
- Effets voulus : sobres et originaux. Survol des cartes, léger flottement, carrousel simple qui défile doucement (pause au survol, arrêt avec `prefers-reduced-motion`).
- Pas d'effet de texte qui se tape lettre par lettre, pas de glitch, pas de parallaxe.

### Exception : l'animation d'accueil (depuis le 5 novembre 2026)

Seule animation autorisée à dépasser une seconde : **2,2 s**, **une seule fois par visiteur**, **sur l'accueil uniquement**.

- Ce qu'elle montre : un gros plan sur des chiffres qui défilent comme des rouleaux, dans le symbole schématique d'une résistance (rectangle, deux pattes, repère R1). La caméra recule pendant que les rouleaux ralentissent et se posent sur 102. Le symbole rétrécit et devient le logo : les pattes se rétractent, les côtés gauche et droit deviennent les terminaisons ambre, le haut et le bas glissent dans les angles pour former les équerres, puis la signature « 1kohm » apparaît. L'image finale reste figée 400 ms, puis le calque disparaît en fondu (350 ms, opacité seule) et il est retiré de la page.
- Construction : calque plein écran posé par-dessus l'accueil (`aria-hidden="true"`), la page est chargée normalement en dessous. Dessin en coordonnées SVG `0 0 320 180`, celles de l'emblème. Couleurs prises dans `--bg`, `--grid`, `--ink` et `--accent` : le calque suit le thème choisi. Logo en `min(78vw, 600px)` de large, jamais plus haut que 80 % de l'écran. Code : `assets/intro.js`, chargé seulement quand l'animation doit être jouée ; styles en fin de `site.css`.
- Décision dès le `<head>` d'`index.html` (classe `intro` sur `<html>`, sans flash du contenu). Mémoire : clé localStorage `1kohm-intro`. Si le stockage est indisponible, l'animation n'est pas jouée, pour ne pas la répéter à chaque visite.
- Un clic, un toucher, une touche ou la molette ferment le calque immédiatement (fondu de 150 ms).
- `prefers-reduced-motion` : rien ne s'affiche.
- Pas de bouton « rejouer » sur le site. Pour la revoir en test : ouvrir `/?intro`, ou effacer la clé `1kohm-intro` dans le stockage local du navigateur.
- Référence exacte : `mix3-reference.html` du pack d'identité (hors dépôt).

## Téléphone (règles du 9 novembre 2026)

Ce qui passe sur ordinateur n'est pas toujours adapté au téléphone. Sur téléphone, la page doit montrer l'essentiel vite.

- **Rangées qui défilent** : une suite de cartes ou de photos ne s'empile pas. Elle défile à l'horizontale, et la carte suivante dépasse à droite, coupée par l'écran, pour inviter à faire glisser (deux petites tuiles + une coupée, ou une grande carte + une coupée). Accroche magnétique (`scroll-snap`), pas de barre de défilement, pas de flèches.
- **Le bouton « voir tout »** se voit juste sous la rangée.
- **La page elle-même ne glisse jamais de côté** : seules les rangées défilent. Toute grille qui contient une rangée prend des colonnes `minmax(0,1fr)` (sinon elle s'élargit et la page entière bouge).
- **Boutons d'action côte à côte**, sur toute la largeur.
- **Chiffres clés** : seulement le chiffre et son libellé, sans phrase. Retirer ce qui est secondaire.
- **Récits longs** repliés après quatre lignes, avec `./lire-la-suite`. Le texte reste dans la page.
- Espacements resserrés entre les sections.

## Contenu contextuel et visuels

- Pas de bloc général qui mélange tout : un texte lié à un salon, un projet ou un onglet s'affiche avec lui (exemple : le bandeau `.sal-band` de chaque onglet de /salons/).
- Un bloc illustré l'est par un vrai logo ou une vraie photo, pris dans `Ressources/`. Dans une même rangée, tous les blocs ont un visuel, ou aucun.

## À éviter

Les clichés des sites générés : dégradés violets, cartes en verre dépoli, emojis dans les titres, icônes décoratives partout, ombres portées molles, coins très arrondis, sections « héros » centrées sans grille, trois cartes identiques avec icône, titre et paragraphe.
