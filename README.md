# Cycle tracker

Journal de cycle sous forme de planche de stickers.

- On touche ou on fait glisser un sticker pour le coller sur la page du jour.
- La vue Cycle range tous les stickers en anneaux, jour par jour.
- Dix bandes de stickers : humeur +, humeur −, énergie, moi, appétit, peau, corps, sommeil, digestion, règles.
- Une bande « Habituels » en tête : les stickers collés chacun des 3 jours juste avant le jour affiché.

## État

Les saisies sont enregistrées sur l'appareil (stockage local du navigateur). Rien n'est envoyé ailleurs et rien n'est stocké dans ce dépôt.

- Au premier lancement, l'app demande le premier jour des dernières règles : c'est le jour 1 du cycle.
- « Changer le début du cycle », dans la vue Cycle, démarre un nouveau cycle. Les pages des cycles précédents restent enregistrées mais ne sont pas encore consultables.
- Supprimer l'app de l'écran d'accueil efface les saisies.

## Structure

- `index.html` : toute l'app (HTML, CSS et JavaScript dans un seul fichier, sans étape de build).
- `manifest.webmanifest` et `icon-*.png` : pour l'ajouter à l'écran d'accueil du téléphone.

## L'installer sur iPhone

Une fois le site en ligne, l'ouvrir dans Safari, puis Partager, puis « Sur l'écran d'accueil ».
