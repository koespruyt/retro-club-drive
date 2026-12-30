# Retro Club Drive

Independent Android Auto media player for the official [RetroHouse](https://retrohouse.net/) car player. Hobby project by **vv4r3zg0d**. Suggestions and feedback are welcome!

**Stable v1.0.0:** [APK](https://github.com/koespruyt/retro-club-drive/releases/download/v1.0.0/Retro-Club-Drive-v1.0.0.apk) · [Source ZIP](https://github.com/koespruyt/retro-club-drive/releases/download/v1.0.0/Retro-Club-Drive-v1.0.0-source.zip)

**v1.0.1 test / pre-release:** [Test APK](https://github.com/koespruyt/retro-club-drive/releases/download/v1.0.1/Retro-Club-Drive-v1.0.1-test.apk) · [Source ZIP](https://github.com/koespruyt/retro-club-drive/releases/download/v1.0.1/Retro-Club-Drive-v1.0.1-source.zip)

## Nederlands

**Let op:** v1.0.1 is een onafhankelijk geïnstalleerde testversie, geen update over v1.0.0. Stop de oude app voordat je test. De praktijktest en de meting van het effect op de bezoekersteller moeten nog gebeuren.

Blader door clubs, jaren en sets. Speel muziek af met Android Auto-bediening, clubfoto's, favorieten, luistergeschiedenis, tijdcapsule en een optionele equalizer. Nederlands, Frans en Engels.

**Nieuw in 1.0.1:** Minder verkeer naar RetroHouse: zeven dagen lokale cataloguscache, hergebruik van de normale app-sessie, clubfoto’s lokaal gedurende 30 dagen, beperkte aanvraagfrequentie, geen onnodige pagina-herladingen en na 60 seconden pauze wordt de webpagina gesloten.

### Installeren
1. Download de APK bij de [nieuwste release](../../releases/latest) en open het bestand op je Android-telefoon (Android 9 of hoger).
2. Sta indien gevraagd tijdelijk installatie uit deze bron toe en installeer de app. Je kunt deze toestemming daarna weer intrekken.
3. Open Retro Club Drive op je telefoon en kies een club, jaar en set.
4. Open Android Auto-instellingen, tik tien keer op de versiegegevens om ontwikkelaarsmodus te activeren. Kies ⋮ → Ontwikkelaarsinstellingen → Onbekende bronnen.
5. Verbind je telefoon opnieuw met Android Auto. Kies Retro Club Drive in de lijst met muziekapps; controleer zo nodig Launcher aanpassen.
6. Test de functies terwijl je geparkeerd staat. De equalizer, artwork en afspeelbediening kunnen per apparaat verschillen.

## Français

**Attention :** v1.0.1 est une application de test installée séparément, pas une mise à jour de v1.0.0. Arrêtez l'ancienne application avant de tester. La validation sur appareil et la mesure du compteur de visiteurs restent à faire.

Parcourez les clubs, les années et les sets. Profitez des commandes Android Auto, des photos des clubs, des favoris, de l'historique, de la capsule temporelle et d'un égaliseur facultatif. Disponible en français, néerlandais et anglais.

**Version 1.0.1 :** Moins de trafic : catalogue local pendant sept jours, session ordinaire réutilisée, images en cache pendant 30 jours, requêtes espacées, pas de rechargement superflu et fermeture de la page après 60 secondes de pause.

### Installation
1. Téléchargez l'APK depuis la [dernière version](../../releases/latest) et ouvrez-le sur votre téléphone Android (Android 9 ou supérieur).
2. Autorisez temporairement l'installation depuis cette source si nécessaire. Vous pouvez retirer cette autorisation après l'installation.
3. Ouvrez Retro Club Drive et sélectionnez un club, une année et un set.
4. Dans les paramètres Android Auto, touchez dix fois les informations de version. Ouvrez le menu ⋮ → Paramètres développeur → Sources inconnues.
5. Reconnectez votre téléphone à Android Auto et sélectionnez Retro Club Drive dans les applications musicales. Si nécessaire, vérifiez la personnalisation du lanceur.
6. Testez le fonctionnement à l'arrêt. L'égaliseur, les images et les commandes disponibles dépendent de l'appareil.

## English

**Note:** v1.0.1 is a separate side-by-side test installation, not an update to v1.0.0. Stop the old app before testing. Device testing and measurement of the visitor counter impact remain pending.

Browse clubs, years and sets. Enjoy Android Auto media controls, club photos, favourites, listening history, time capsule and an optional equalizer. Available in English, Dutch and French.

**Version 1.0.1:** Reduced provider traffic: seven-day parsed catalog cache, reused first-party app session, 30-day artwork cache, paced native requests, re-use of the current player page, and idle page release after 60 seconds.

### Installation
1. Download the APK from the [latest release](../../releases/latest) and open it on your Android phone (Android 9 or later).
2. If prompted, temporarily allow installation from this source. You can revoke this permission afterwards.
3. Open Retro Club Drive and select a club, year and set.
4. In Android Auto settings, tap the version information ten times to enable developer mode. In the ⋮ menu, select Developer settings → Unknown sources.
5. Reconnect your phone to Android Auto and select Retro Club Drive in the music app list. Check Customize launcher if necessary.
6. Test the app while parked. Equalizer, artwork and playback controls depend on your device.

## Privacy & status

- Uses the official RetroHouse player; no bundled audio, audio downloads or separate streaming server.
- Preferences, favourites and listening history are stored locally. No account is required by this app.
- Independent, non-official project. APK signature and automated tests verified; not tested on a physical Android device or Android Auto. Sideloaded test build, not a Google Play release. Android Auto determines the car display and supported controls. Equalizer support varies by device.
- Configure only while parked. Use the supported media controls while driving.

## Source & build

Source: ZIP attached to each release. Install JDK and Android SDK platform android-35 + build-tools 35.0.0, set `ANDROID_HOME` and run `./build.sh`. If needed, set `ECJ_JAR` to Eclipse ECJ. Run `node tests/bridge.test.js` to test the simulated player bridge. The APK is signed with a local debug key; installation over an older build requires matching package and signing key.


### Local test build

Use the original Drive signing key for the normal package. For a separate local test installation, run `SIDE_BY_SIDE=1 ANDROID_HOME=... KEYSTORE=... ./build.sh`. This produces the test package `be.vv4r3zg0d.globedrive.test`; it will not overwrite the old app. Stop using the old app while comparing traffic. The exact effect on the provider's online-visitor counter is not established without provider logs. No internet audio was fetched for validation.
