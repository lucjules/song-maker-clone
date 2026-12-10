# Song Maker Clone

Clone inspiré de [Chrome Music Lab – Song Maker](https://musiclab.chromeexperiments.com/Song-Maker).

## Fonctionnalités

- Grille mélodique : clic pour poser/retirer une note, glisser horizontalement pour l'allonger
- Grille de percussions (8 rangées)
- Un bouton pour changer d'instrument (Piano, Marimba, Cordes, Bois, Synthé)
- Un bouton pour changer de kit de percussions (Électronique, Blocs, Batterie, Congas)
- Paramètres : tempo, mesures, temps par mesure, division, gamme, tonique, octaves
- Lecture avec la barre d'espace

## Utilisation

Ouvrir `index.html` dans un navigateur. Aucune dépendance.

## Ajouter des sons

- Instrument : ajouter une entrée dans `INSTRUMENTS` avec une fonction `play(freq, time, dur)`.
- Percussions : ajouter un kit dans `PERCUSSIONS` avec 8 fonctions (une par rangée de `DRUM_ROWS`).

Les boutons de changement d'instrument et de percussion prennent automatiquement en compte les nouvelles entrées.
