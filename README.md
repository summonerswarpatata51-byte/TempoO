# Temp’O

Lecteur mobile de fichiers audio MP3 et de vidéos MP4, construit avec Expo et React Native.

## Fonctionnalités

- Import de plusieurs fichiers depuis l’appareil
- Ajout des fichiers audio et vidéo uniquement via le bouton d’import
- Bibliothèque avec filtres audio et vidéo
- Tri par date d’ajout, titre ou nombre d’écoutes
- Compteur d’écoutes par morceau, conservé sur l’appareil et incrémenté au démarrage d’une lecture
- Création, modification et suppression de playlists conservées sur l’appareil
- Pochettes intégrées des MP3, avec visuel de remplacement si aucune image n’est présente
- Lecture des tags MP3 à l’import et recherche de l’artiste manquant dans LRCLIB, MusicBrainz, Deezer et Apple Music, avec comparaison du titre, de l’album et de la durée lorsqu’ils sont disponibles
- Les numéros de piste au début des tags ou noms de fichiers, comme « 009 - Titre », sont retirés du titre utilisé pour la recherche et ne sont pas pris pour le nom de l’artiste
- Les valeurs d’artiste de remplacement comme « NA » ou « Unknown » sont considérées comme manquantes et déclenchent la recherche automatique
- Lecture audio avec pause, reprise, avance/recul de 15 secondes et recherche
- Navigation vers le morceau précédent ou suivant
- Lecture successive des pistes d’une playlist, audio ou vidéo
- Boucle du morceau en cours ou boucle complète de la playlist
- Visualiseur audio en temps réel à partir du signal du morceau
- Recherche facultative de pochettes sur MusicBrainz, Cover Art Archive, Deezer, Apple Music, YouTube et YouTube Music avec plusieurs variantes de recherche, prise en charge des titres japonais et récupération directe des miniatures YouTube
- Identification facultative des morceaux sans pochette à l’import, via AudD après l’échec des recherches habituelles
- Vérification à la demande des pochettes existantes; seules les correspondances fiables remplacent les images actuelles
- Pochettes trouvées téléchargées dans le stockage privé pour rester visibles hors ligne
- Lecture audio en arrière-plan et commandes précédent/suivant sur l’écran de verrouillage Android
- Lecture vidéo avec commandes natives
- Recherche des paroles dans LRCLIB; si l’artiste manque dans les tags, identification du morceau via MusicBrainz et comparaison de la durée pour éviter les homonymes
- Affichage des paroles synchronisées lorsque LRCLIB en fournit
- Mise en cache locale des paroles recherchées
- Les fichiers audio ne sont jamais envoyés; seuls les titres, artistes, albums et durées peuvent être recherchés auprès des catalogues musicaux ou du service de paroles

## Démarrer

```sh
npm install
npx expo start
```

Ouvrez ensuite le projet sur un appareil ou un émulateur via Expo. Les fichiers
audio et vidéo sont ajoutés à la bibliothèque depuis le bouton d’import.
Le visualiseur Android demande l’autorisation audio uniquement lorsqu’il est activé;
il analyse le signal lu et n’enregistre pas le microphone.
La recherche de pochettes en ligne ne démarre qu’après confirmation lors de l’import,
ou lorsque l’utilisateur appuie sur « Rechercher les pochettes manquantes ».
« Corriger les pochettes existantes » relance une recherche précise et conserve l’image
actuelle si les catalogues ne confirment pas le titre.

## Identification audio facultative

La fonction est désactivée par défaut. Après avoir déployé le Worker ci-dessous,
saisissez son URL HTTPS sur l’écran principal puis activez « Identification audio ».
À l’import, seuls les MP3 sans pochette pour lesquels la recherche habituelle échoue
sont transmis au Worker, qui les relaie à AudD sans les enregistrer. L’identification
met à jour les métadonnées et relance la recherche de pochette. Les fichiers de plus
de 20 Mo ne sont pas acceptés; le Worker limite aussi les demandes à 10 par adresse IP
et par minute.

1. Créez un compte AudD et récupérez un jeton API.
2. Depuis le dépôt, exécutez `npx wrangler login`.
3. Enregistrez le jeton avec `npx wrangler secret put AUDD_API_TOKEN`.
4. Déployez le Worker avec `npx wrangler deploy`.
5. Copiez l’URL `https://…workers.dev` affichée dans le champ de l’application.

Le jeton AudD reste un secret Cloudflare et n’est jamais inclus dans l’APK.
Vérifiez les quotas et éventuels tarifs de votre compte AudD avant de l’activer.
Les tests du Worker se lancent avec `npm run test:worker`.
