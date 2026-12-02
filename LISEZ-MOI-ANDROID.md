# Cap Android - guide de compilation

Ce dossier est un projet Android qui embarque Cap V4.3 hors ligne dans une WebView.
Les donnees sont enregistrees localement dans l'application (stockage different de Chrome/Netlify).
La sauvegarde/restauration JSON est accessible via Parametres > Sauvegarder / Restaurer.

## Ajouter les fichiers au depot GitHub

Dans le depot `cap` : Add file > Upload files, puis glisser les fichiers ET dossiers de ce paquet a la racine.
IMPORTANT : conserver les chemins `.github/workflows/android-apk.yml` et `app/src/main/...`.
Les fichiers deja presents a la racine (index.html, etc.) peuvent rester inchanges.

## Compiler

GitHub > Actions > Compiler Cap Android > Run workflow > Run workflow.
Attendre la fin de l'execution (coche verte). Ouvrir l'execution puis telecharger l'artefact `Cap-Android-APK`.
Dezipper l'artefact, puis installer `app-debug.apk` sur Android.

## Avertissement sur la signature

Il s'agit d'un APK de TEST signe avec une cle de debogage creee sur le serveur GitHub a chaque execution.
La signature peut changer entre compilations : une future mise a jour peut necessiter une desinstallation
(et donc une perte des donnees locales si elles ne sont pas sauvegardees). Exporter les donnees AVANT toute desinstallation.
Pour les versions durables, il faudra configurer une signature de release stable, dont la cle reste privee.

## Technologies

- Android Java, Android Gradle Plugin 8.7.3, Gradle 8.9, JDK 17, compileSdk 35.
- AndroidX WebViewAssetLoader, contenu local sans serveur ni permission Internet.
- Ne pas commiter de mot de passe, cle de signature ou donnees personnelles.
