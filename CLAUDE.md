# Canaux TV — contexte du projet

Pierre Hamel, ingé son live (façade / retours) en tournée. Outil pour choisir les **canaux TV libres** pour ses systèmes HF (micros, ears) sur une liste de salles, en **changeant de canaux le moins souvent possible**.

Répondre en français. Interfaces **minimalistes, sans textes d'aide ni tutos** (pas de « clique ici pour… », « écris ici… »). Fournir des fichiers complets plutôt que des extraits.

## Ce qui est en ligne

- `index.html` (racine) : page web autonome, publiée par GitHub Pages → https://pierrehamell.github.io/canauxtvplanner/
  Version privée (avec Workbench en plus) en artifact Claude : https://claude.ai/artifact/B5sHVf9KCkx5bf2rfqbqnT. Le PDF passe par la capacité `downloads` de Claude dans l'artifact, par un lien `<a download>` classique sur GitHub.
- Pas d'app Mac : Pierre ne veut que la page web (app retirée le 11/12/2026).

## Interface

Principaux (±) · Spare (±) · Lieux (une salle par ligne, numéros « 1. » retirés) · Calculer · PDF. À côté de chaque salle : « scan », « scan ville » (en gras) ou « scanzone ».
Résultat par bloc : plage de dates, canaux principaux en gros, une salle par ligne, spare (et à partir de quelle salle ils changent). En orange : dates impossibles (avec canaux libres) ou sans spare. En rouge : salles introuvables / absentes de la base.

## Règles de calcul

- Bande **Shure G56 : 470–636 MHz → canaux 21 à 40** (le 41 n'est pas entièrement couvert, exclu). Canal N : 470 + 8·(N−21) MHz.
- Principaux **jamais adjacents entre eux** (écart ≥ 2). Spare : non adjacents entre eux, et on évite les canaux voisins des principaux (pénalité), sauf si ça évite un changement.
- **Moins de changements possible** : on garde une combinaison tant qu'elle est libre (algorithme glouton « run le plus long », optimal pour minimiser le nombre de changements). À longueur égale : garder la combinaison précédente. Peu importe qu'un changement bouge 1 ou 2 canaux : seul le nombre de changements compte.
- Besoin type de Pierre : 2 principaux + 2 spare ; seuls les spare devraient bouger idéalement. Il utilise souvent 24 et 34.
- Une date impossible (pas assez de canaux libres) ne casse pas le bloc : elle est signalée à part.

## Sources de données

**Scanzone (source principale)** — `https://www.scanzone.fr/transmitters/ajax/data/{lat},{lon}` (JSON). Pour chaque canal : `channels[N].transmitters[].height` ; niveau du canal = hauteur max. Seuils : ≥210 critique, ≥140 important, ≥70 moyen, >0 faible. **Canal exclu si ≥ 140 (important ou critique).**
- Appel possible depuis une page ouverte sur scanzone.fr ; **bloqué depuis une autre page web (CORS)** et depuis le shell cloud de Claude (proxy). WebFetch de Claude a marché pour un point (Lannion).
- La couleur des barres = pays (bleu France, vert étranger) × parité du canal ; violet = expérimentation. **Ne dépend pas de la distance**, ne sert pas au calcul.

**Workbench — retiré de la page publique le 11/12/2026** (doute sur le droit de redistribuer des données tirées du logiciel Shure). Les relevés (Wireless Workbench 7.9.0, base hors ligne, rayon 50 km, 29/11/2026 ; trou à Toulouse) restent dans la version privée de Pierre : artifact Claude https://claude.ai/artifact/B5sHVf9KCkx5bf2rfqbqnT (avec le sélecteur Scanzone | Workbench) et dossier local `~/Desktop/Code/Canaux TV privé/` (page, `venues.json` avec `w`, Excel Workbench). Ne jamais remettre de données Workbench dans ce dépôt public.

**Scans perso de Pierre** — `data/scans_pics.json` (pic en dBm par canal, depuis ses fichiers .sdb3 Workbench). **Depuis le 11/12/2026, le scan est prioritaire** : pour une salle qui a un scan (21 scans dont la salle est sûre → 19 salles, champ `k`), seuls les canaux > −80 dBm au scan sont exclus, Scanzone ne compte plus, quel que soit l'âge du scan (les émetteurs TV bougent très peu). **Scan ville** (`k` = 2) : une salle sans scan propre prend les scans de sa ville (ville reconnue dans le champ `c` : lyon, metz, nancy, marseille, bordeaux…), en bloquant un canal dès qu'un seul scan de la ville le voit > −80 dBm. Ça rend utiles les 12 scans dont la salle exacte est inconnue (Metz, Nancy 2026, Le Havre, Clermont 2026, Évry, Alençon, Marseille, Angers, Vannes, Laval, Le Mans, Tours). Les autres salles suivent Scanzone. Dans le résultat (page et PDF), chaque salle porte sa source : « scan », « scan ville » (en gras) ou « scanzone ».

## Validation (33 scans, canaux 21–40, occupé = pic > −85 dBm)

| Méthode | Canaux donnés libres | Occupés au scan | Fiabilité | Bloqués à tort |
|---|---|---|---|---|
| Workbench 50 km | 422 | 19 | 95,5 % | 207 |
| Scanzone ≥ moyen | — | — | ≈ idem | bloque encore plus |
| **Scanzone ≥ important** | 504 | 22 | 95,6 % | 128 |
| Bloquer si les deux d'accord | 542 | 24 | 95,6 % | 92 |

- Workbench trop sévère dans le Sud-Est (Nice : 1 canal libre vs 14 Scanzone ; Annecy, Chambéry, Saint-Étienne) et à Lille.
- Scanzone trop sévère dans l'Est (Strasbourg 3 libres, Amnéville, Metz, Nancy) : émetteurs allemands/luxembourgeois ; les scans montrent ces canaux propres.
- Pièges vus aux scans et ratés par les bases : **Rouen Zénith canal 22 à −46 dBm** (aucune des deux bases), Brest Arena 40 à −49 dBm, Caen 22 à −76 (Workbench le voit, Scanzone non). Canaux 31 et 40 souvent faibles dans les scans 2026 : probablement d'autres HF dans les salles.

## Données (`data/`)

- `venues.json` : base embarquée dans la page. Par salle : `n` nom, `c` ville + alias de recherche, `x` type (zenith/arena/smac/ville), `s` canaux exclus Scanzone (21–40, ≥140), `m` exclus par les scans perso, `k` = 1 si la salle a son propre scan, 2 si elle prend les scans de sa ville (dans les deux cas seul `m` compte).
- `Base canaux TV Scanzone.xlsx` : onglets Zéniths, SMAC, Arenas, Mode d'emploi, X = canal exclu, canaux 21–48.
- `smac.tsv` : 96 SMAC de métropole (liste Ministère de la Culture, data.gouv.fr, maj 27/08/2025) : type L/C, nom, adresse, CP, ville, lat, lon. Kabardock (Réunion) exclu.
- `arena.tsv` : 27 arenas (liste faite par Claude, positions approximatives).
- Extras ajoutés à la page avec données Scanzone seulement : Épernay Millésium, Bruxelles Palais 12, Genève Arena, Lannion (centre-ville).
- Recherche d'une salle dans la page : jetons normalisés (sans accents) sur nom + ville + alias ; égalité → priorité Zénith > Arena > SMAC > ville.

**Ajouter une salle à la page** : récupérer Scanzone au point de la salle (≥140 → exclu), l'ajouter dans les données embarquées de `index.html` (balise `<script id="data">`) et dans `data/venues.json`, puis pousser. Le lien GitHub Pages ne change pas.

## Historique utile

- Tournée Épernay → Dijon (19 dates) : Épernay Millésium, Lille Zénith, Strasbourg Zénith, Amnéville Galaxie, Lyon LDLC Arena, Nice Nikaïa, Montpellier Arena, Poitiers Arena, Bordeaux Arena, Toulouse Zénith, Aix Arena, Clermont-Ferrand Zénith, Nantes Zénith, Reims Arena, Bruxelles P12, Caen Zénith, Rouen Zénith, Genève Arena, Dijon Zénith.
  - Scanzone + scans : 32+38 (1–9), 21+24 (10–17), 22+25 (18–19).
  - Workbench : 30+35 (1–7), 21+24 (8–18), 22+24 (Dijon) ; Nice impossible (seul le 23).
- Semaine du 3/12/2026 : Toulouse (Bikini), Nantes, Rennes, Lannion, en 22+34. Le 34 est critique au Bikini et à Lannion (émetteur de Lannion) → 22+33 ou 22+37 libres sur les 4 dates (Scanzone).

## Limites connues

- Les deux bases ne listent que des émetteurs TV ; elles ne voient pas les autres HF dans ou près de la salle. Le scan sur place reste le juge final.
- Partage : le dépôt et la page GitHub sont publics (données Scanzone redistribuées). Pierre ne vend rien.
- Depuis une session Claude cloud : pousser dans ce dépôt marche (app Claude installée sur GitHub) ; activer/régler GitHub Pages par l'API est bloqué par le proxy.
