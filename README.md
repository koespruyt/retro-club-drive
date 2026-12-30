# Retro Club Drive

Independent Android Auto media player for the official [RetroHouse](https://retrohouse.net/) car player. Hobby project by **vv4r3zg0d**. Suggestions and feedback are welcome!

**Latest v1.0.2:** [Download APK](https://github.com/koespruyt/retro-club-drive/releases/download/v1.0.2/Retro-Club-Drive-v1.0.2.apk) · [Source ZIP](https://github.com/koespruyt/retro-club-drive/releases/download/v1.0.2/Retro-Club-Drive-v1.0.2-source.zip)

**Previous version v1.0.0:** [APK](https://github.com/koespruyt/retro-club-drive/releases/download/v1.0.0/Retro-Club-Drive-v1.0.0.apk) · [Source ZIP](https://github.com/koespruyt/retro-club-drive/releases/download/v1.0.0/Retro-Club-Drive-v1.0.0-source.zip)

## Nederlands

**Let op:** v1.0.2 is een update van v1.0.1: de app heet nu Retro Club Drive, zonder Test. De installatie van v1.0.0 blijft afzonderlijk. Stop de oude app. De beheerder heeft v1.0.1 getest en vrijgegeven. De invloed op de bezoekersteller is nog niet gemeten.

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

**Attention :** v1.0.2 met à jour v1.0.1 et retire « Test » du nom affiché. L’installation de v1.0.0 reste distincte. Arrêtez l’ancienne application. La version v1.0.1 a été testée et approuvée par le mainteneur. L’effet sur le compteur de visiteurs n’a pas encore été mesuré.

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

**Note:** v1.0.2 updates v1.0.1 and removes “Test” from the displayed app name. v1.0.0 remains a separate installation. Stop the old app. v1.0.1 was tested and approved for release by the maintainer. The impact on the visitor counter has not been measured.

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
- Independent, non-official project. APK signature and automated tests verified; the maintainer tested and approved v1.0.1. v1.0.2 changes only the displayed name and version metadata. Sideloaded build, not a Google Play release. Android Auto determines the car display and supported controls. Equalizer support varies by device.
- Configure only while parked. Use the supported media controls while driving.

## Source & build

Source: ZIP attached to each release. Install JDK and Android SDK platform android-35 + build-tools 35.0.0, set `ANDROID_HOME` and run `./build.sh`. If needed, set `ECJ_JAR` to Eclipse ECJ. Run `node tests/bridge.test.js` to test the simulated player bridge. The APK is signed with a local debug key; installation over an older build requires matching package and signing key.


### Side-by-side build

Use the original Drive signing key for the normal package. To build for the current published package, run `SIDE_BY_SIDE=1 ANDROID_HOME=... KEYSTORE=... ./build.sh`. This produces the published package `be.vv4r3zg0d.globedrive.test`; it updates v1.0.1 when signed with the same key, but will not overwrite v1.0.0. Stop using the old app while comparing traffic. The exact effect on the provider's online-visitor counter is not established without provider logs. No internet audio was fetched for validation.
