# BaZi-Janae 八字

Calculateur de thème BaZi (Quatre Piliers de la Destinée) conçu comme ressource
pédagogique pour **Janae (in)formation**.

Application autonome : un seul fichier HTML, sans dépendance, sans installation.
Elle s'ouvre dans n'importe quel navigateur ou s'intègre dans une page web par
un simple cadre.

---

## Ce que fait le logiciel

### Heure solaire vraie

L'heure inscrite sur l'acte de naissance est convertie en heure solaire vraie du
lieu, en quatre étapes :

1. **Fuseau horaire historique** — déterminé automatiquement à partir du lieu et
   de la date, en s'appuyant sur la base tzdata du navigateur. Toute l'histoire
   légale française est couverte : heure de Paris jusqu'en 1911, heure d'été dès
   1916, UTC+2 sous l'occupation, absence d'heure d'été de 1945 à 1975.
2. **Correction de longitude** — quatre minutes par degré.
3. **Équation du temps** — algorithme NOAA, précision de l'ordre de la seconde.
4. **Heure solaire vraie** — affichée en direct sous l'heure légale, avec le
   détail complet de la chaîne accessible au survol de la case Heure du thème.

Le jour et l'heure se calculent sur l'heure solaire vraie du lieu ; le mois et
l'année se calculent sur l'instant réel comparé à l'instant du terme solaire.
Cette distinction évite toute question de fuseau pour les bornes de mois.

### Termes solaires

Les vingt-quatre termes ne proviennent pas d'une table mais d'un calcul
astronomique : longitude apparente du Soleil par série **VSOP87 tronquée**,
corrigée de la nutation et de l'aberration, puis résolution du franchissement
des multiples de 30°.

Précision vérifiée sur les 1 932 termes de 1900 à 2060 par comparaison avec
pyephem, bibliothèque astronomique indépendante : **écart moyen 6,5 secondes,
écart maximal 29,6 secondes**.

L'année BaZi bascule à Lì Chūn (立春), pas au 1er janvier.

### Grandes périodes

Le sens de déroulement suit la règle classique : direct pour un homme en année
yang ou une femme en année yin, inverse dans les deux autres cas.

La date de départ résulte de la dilatation de l'écart jusqu'au terme solaire :

```
décalage en jours = (jours × 120) + (heures × 5) + (minutes ÷ 12)
```

Ce facteur 120 traduit les équivalences traditionnelles — trois jours pour une
année, un jour pour quatre mois, une heure pour cinq jours, une minute pour deux
heures. Le décalage s'ajoute comme durée réellement écoulée.

Dix périodes sont calculées, chacune sur son propre terme solaire, avec sa date
et son heure de changement.

### Exploration en cascade

Un clic sur une année ouvre les douze mois solaires, un clic sur un mois ouvre
ses jours, un clic sur un jour ouvre ses douze heures doubles. Les piliers
retenus se rassemblent dans un tableau unique à droite du thème, dans l'ordre
année, mois, jour, heure.

La sélection reste toujours cohérente : le dayun suit automatiquement l'année
choisie.

### Autres éléments

Troncs cachés, dix déités, huit étoiles, nayins, Maître du Jour et sa force,
répartition des cinq éléments. Impression et export PDF avec pied de page.

---

## Fichiers

| fichier | rôle |
|---|---|
| `index.html` | l'application complète — c'est le seul fichier nécessaire |
| `README.md` | ce document |
| `CHANGELOG.md` | historique des versions |

---

## Intégration dans une page web

```html
<iframe src="https://VOTRE-COMPTE.github.io/VOTRE-DEPOT/"
        style="width:100%;border:none;min-height:1200px"
        title="BaZi-Janae"></iframe>
```

La page communique sa hauteur au parent par `postMessage`, ce qui permet un
redimensionnement automatique si la page hôte l'écoute.

---

## Limites connues

- La grille des jours d'un mois solaire affiche les deux journées de bordure,
  celles où tombent l'ouverture et la clôture. Le nombre de cases varie donc
  entre 30 et 32.
- Le changement de jour est fixé à minuit en heure solaire vraie, selon l'école
  du 晚子. L'école des 23 heures n'est pas implémentée.
- Les heures des termes solaires sont calculées, pas tabulées : elles restent
  valables hors de l'intervalle 1900-2060, mais la précision du modèle ΔT s'y
  dégrade progressivement.

---

## Sources et licences

- Recherche de lieux : [Open-Meteo](https://open-meteo.com/) — données GeoNames,
  licence CC BY 4.0, usage non commercial.
- Repli pour la France : [API Adresse](https://adresse.data.gouv.fr/) — Etalab,
  licence ouverte.
- Fuseaux horaires : base tzdata embarquée dans le navigateur.
- Théorie solaire : VSOP87, Bureau des longitudes.
- Équation du temps et position solaire : algorithmes NOAA d'après Meeus.

---

© Fabienne Grenier — Janae (in)formation. Tous droits réservés.
