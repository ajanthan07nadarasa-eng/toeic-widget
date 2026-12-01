# Moteur de widget TOEIC

Moteur JavaScript d'un widget d'entraînement au TOEIC (QCM, textes à trous, écoute Part 1 à 4, chronomètre, bilan).

- `moteur.min.js` : le moteur complet, styles compris. Il lit ses données dans une balise `<script type="application/json" id="tq-data">` et s'affiche dans l'élément `#tq`.
- Chaque version est figée par une étiquette git (`v7.0.0`, …) et chargée avec une empreinte SRI : une version publiée n'est jamais modifiée.

Ce dépôt ne contient que du code : aucune donnée d'élève.
