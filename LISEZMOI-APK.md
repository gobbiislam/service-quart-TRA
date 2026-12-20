# Obtenir l'APK de Shift Planner 12H

1. Créez un compte gratuit sur github.com, puis un nouveau dépôt (par exemple `shift-planner-12h`).
2. Envoyez-y tout le contenu de ce dossier, y compris le dossier caché `.github`
   (sur le site : « Add file » > « Upload files », glissez les fichiers et dossiers).
3. Ouvrez l'onglet « Actions » du dépôt. Le travail « Construire l'APK » démarre seul
   (sinon : « Run workflow »). Il dure environ 5 à 10 minutes.
4. Quand il est vert, ouvrez-le et téléchargez `shift-planner-12h-apk` en bas de page
   (un zip qui contient `app-debug.apk`).
5. Copiez `app-debug.apk` sur le téléphone, ouvrez-le et autorisez l'installation
   depuis cette source si Android le demande.

L'application fonctionne hors connexion. Les données restent dans le téléphone.
Pour modifier l'application, remplacez `www/index.html` : l'APK se reconstruit à chaque envoi.
