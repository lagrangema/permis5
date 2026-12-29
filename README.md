# Permis 5

Application d'entraînement à l'examen pratique de conduite classe 5 (SAAQ), version web installable (PWA).

- En ligne : https://permis.tousencuisine.net/ (aussi https://tousencuisine.net/permis/)
- Déploiement : à chaque push sur `main`, GitHub Actions envoie les fichiers par FTP (compte Hostinger limité à `public_html/permis`). Ne PAS utiliser la fonction Git de Hostinger : elle vide la racine du site.
- À chaque mise à jour, changer le nom de cache dans `sw.js` (`permis5-vNN`) pour que les téléphones reçoivent la nouvelle version.

Outil personnel, non affilié à la Société de l'assurance automobile du Québec.
