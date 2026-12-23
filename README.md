# Moteur de widget TOEIC et feuilleton audio « Bay Four »

- `moteur.min.js` : le moteur JavaScript complet, styles compris. Il lit ses données dans une balise `<script type="application/json" id="tq-data">` et s'affiche dans l'élément `#tq`.
- `saison1/` : dix épisodes originaux en anglais (`eNN.mp3`) avec leurs questions d'entraînement et le minutage des répliques (`eNN.json`).

Les voix sont **synthétiques** : elles sont produites avec le modèle Phonon 31M de Gradium (licence Apache 2.0) et ses voix de catalogue. Les personnages, les entreprises et les faits sont fictifs. Ces exercices ne sont ni produits ni approuvés par ETS ; TOEIC est une marque d'ETS.

Chaque version est figée par une étiquette git et chargée avec une empreinte SRI : une version publiée n'est jamais modifiée. Ce dépôt ne contient aucune donnée d'élève.
