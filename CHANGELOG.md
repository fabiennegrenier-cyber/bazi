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
