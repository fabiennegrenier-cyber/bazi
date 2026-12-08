# Historique des versions

## BaZi-Janae 1.0

Première version publiée sous ce nom. Reprend l'ensemble des travaux menés sur
le calculateur d'origine.

### Heure solaire vraie

- Saisie du lieu de naissance par recherche en ligne, avec repli sur l'API
  Adresse pour la France et possibilité de saisir latitude et longitude à la
  main.
- Détection automatique du fuseau horaire historique, heure d'été comprise, avec
  champ modifiable.
- Correction de longitude et équation du temps par algorithme NOAA.
- Panneau de traçabilité détaillant chaque étape de la conversion, accessible au
  survol ou au clic sur la case Heure.

### Corrections de calcul

- **Pilier de l'année** : bascule à Lì Chūn et non au 1er janvier. Deux piliers
  sur quatre étaient faux pour toute naissance entre le 1er janvier et le début
  février.
- **Nayins** : la formule d'attribution ne reconstituait pas le rang dans le
  cycle sexagésimal. Cinquante binômes sur soixante recevaient un nayin
  étranger. Remplacée par `(6 × tronc − 5 × branche) modulo 60`.
- **Table des termes solaires** : l'ancienne table ne donnait que le jour et se
  révélait fausse pour environ la moitié de ses entrées. Remplacée par un calcul
  astronomique, la table étant conservée en secours.
- **Grandes périodes** : l'âge de départ était figé à 5 ans avec un pas de 10.
  Remplacé par le calcul réel à partir du terme solaire encadrant.

### Interface

- Formulaire réorganisé : genre en tête, flèches identiques à gauche de chaque
  ligne, coordonnées repliables, heure solaire vraie affichée en direct.
- Sélection d'un dayun, d'une année, d'un mois, d'un jour et d'une heure, avec
  affichage des piliers correspondants à droite du thème.
- Exploration en cascade des mois, jours et heures.
- Code couleur à deux registres : gris pour le présent, ambre pour la sélection.
- Colonnes de largeur uniforme, typographie harmonisée, huit libellés de nayins
  renommés.
- Impression et export PDF adaptés.

### Vérifications

- Comparaison des 1 932 termes solaires de 1900 à 2060 avec pyephem : écart
  moyen 6,5 s, maximal 29,6 s.
- Dates de départ des dix grandes périodes confrontées à une référence externe :
  trois dates identiques, jamais plus de trois jours d'écart sur 93 ans.
- Contrôle de cohérence sur les paires homme/femme nées le même jour : la somme
  des deux écarts restitue bien un mois solaire complet.
- Structure sexagésimale des nayins : trente noms distincts, binômes appariés
  deux à deux.

## BaZi-Janae 1.1

- Largeur portée à 1320 px : le thème, le dayun et les piliers sélectionnés
  s'affichent sans défilement horizontal.
- Formulaire vierge à l'ouverture, chaque case portant son invite en gris
  italique. Contrôle de saisie avant calcul, avec message explicite.
- Bouton **Voir le temporel** à droite du pilier de l'année : les grandes
  périodes restent masquées jusqu'à ce qu'on les demande, et le bouton
  s'efface alors pour laisser la place aux sélections.
- Bouton **Nouveau calcul** à côté de l'impression, qui vide tout et ramène au
  formulaire.
- Ligne explicative sous la grille des années.

## BaZi-Janae 1.2

- Le message de contrôle s'efface dès que la case concernée est renseignée.
- Genre : Femme proposé en premier.
- Boutons unifiés : même taille, même couleur, même bordure que le bouton
  d'impression. Les deux boutons de bas de page sont alignés et centrés.
- Bouton **Voir le temporel** déplacé et centré sous le thème.
- Thème centré dans sa section, avec une largeur réservée pour les piliers
  sélectionnés afin que la mise en page ne se décale plus à chaque ajout.
- Ligne explicative sortie du cadre des années, centrée et agrandie.

## BaZi-Janae 1.3

- Phrase d'introduction en tête de la section temporelle, expliquant le
  fonctionnement des sélections.
- Titre des Quatre Piliers centré, formulaire intitulé « Renseignez vos données
  de naissance ».
- Le bouton **Afficher le temporel** devient **Masquer le temporel** une fois la
  section ouverte, et rétablit l'état des sous-sections au réaffichage.

## BaZi-Janae 1.4

- Le clic sur **Afficher le temporel** recentre sur le thème complété plutôt que
  sur les grandes périodes.
- Phrases explicatives en italique.
- Second bouton **Réinitialiser le temporel**, à côté de « Masquer », qui remet
  la sélection sur le dayun et l'année en cours et referme les sous-sections.


## BaZi-Janae 1.5

### Calculs

- **Flèches des déités** : reprogrammées selon l'annexe 19. Même polarité que
  le Maître du Jour : Parallèle et Production ↑, Richesse, Pouvoir et
  Ressource ↓. Polarité opposée : l'inverse. Auparavant, toutes les déités de
  même polarité portaient ↑ et toutes celles de polarité opposée ↓.
- **Mois sélectionné** : le pilier reste celui du mois solaire (ex. Jǐ Hài,
  7 nov – 7 déc), mais la date affichée suit désormais le jour choisi. Le
  7 décembre apparaît en décembre, et non plus en novembre. Sans jour choisi,
  la case indique les bornes du mois solaire.

### Graphisme

- Thème, dayun et piliers sélectionnés réunis dans une seule table : lignes et
  cadres parfaitement alignés à l'écran comme à l'impression, même liseré
  partout.
- Taille des déités unifiée dans toutes les colonnes, en troncs comme en
  troncs cachés, dans le thème, les grandes périodes et les piliers
  sélectionnés.
- À l'impression, la ligne d'en-tête (PILIERS, HEURE… DAYUN, ANNÉE…) a une
  taille unique.
- Encadré de l'heure solaire vraie : encadré et centré à l'écran, masqué à
  l'impression.
- Recherche du lieu : si aucun service de recherche n'est joignable, un message
  le dit clairement et les champs latitude, longitude et décalage horaire
  s'ouvrent pour une saisie à la main.

### Impression

- Tout le bilan tient sur une seule page A4, même avec les mois, les jours et
  les heures ouverts.
- Titre principal : « Vos Quatre Piliers », avec un espace avant le thème.
  Tous les titres de section ont la taille du titre « Années ».
- Première ligne (Piliers, Heure, Jour…) et colonne des libellés (Date,
  Troncs célestes…) agrandies.
- Déités agrandies et de taille identique partout (thème, piliers
  sélectionnés, grandes périodes).
- Idéogrammes, éléments et pinyin sont désormais tous réglés pour
  l'impression : plus de libellés coupés sur deux lignes.

### Ajustements

- Maître du Jour : la mention Fort / Moyen / Faible disparaît après la saison.
- Case Heure : le détail de l'heure solaire vraie s'ouvre et se ferme au clic
  seulement. Le survol faisait trembler l'écran.
- Dans un binôme, déité, élément, nom du tronc, nom de la branche et troncs
  cachés ont une seule taille : 11 px à l'écran et 9 px à l'impression dans le
  thème, une taille en dessous dans les grandes périodes. L'animal reste plus
  petit.
- « Vos Quatre Piliers » en plus grand, avec davantage d'espace sous le titre
  et une zone blanche avant les grandes périodes.
