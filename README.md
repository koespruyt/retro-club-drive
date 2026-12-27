# Retro Club Drive

Independent Android Auto media player for the official [RetroHouse](https://retrohouse.net/) car player. Hobby project by **vv4r3zg0d**. Suggestions and feedback are welcome!

**Version 1.0.0** · [Download APK](https://github.com/koespruyt/retro-club-drive/releases/download/v1.0.0/Retro-Club-Drive-v1.0.0.apk) · [Source ZIP](https://github.com/koespruyt/retro-club-drive/releases/download/v1.0.0/Retro-Club-Drive-v1.0.0-source.zip)

## Nederlands

Blader door clubs, jaren en sets. Speel muziek af met Android Auto-bediening, clubfoto's, favorieten, luistergeschiedenis, tijdcapsule en een optionele equalizer. Nederlands, Frans en Engels.

**Versie 1.0.0:** Eerste officiële release van dit onafhankelijke project.

### Installeren
1. Download de APK bij de [nieuwste release](https://github.com/koespruyt/retro-club-drive/releases/latest) en open het bestand op je Android-telefoon (Android 9 of hoger).
2. Sta indien gevraagd tijdelijk installatie uit deze bron toe en installeer de app. Je kunt deze toestemming daarna weer intrekken.
3. Open Retro Club Drive op je telefoon en kies een club, jaar en set.
4. Open Android Auto-instellingen, tik tien keer op de versiegegevens om ontwikkelaarsmodus te activeren. Kies ⋮ → Ontwikkelaarsinstellingen → Onbekende bronnen.
5. Verbind je telefoon opnieuw met Android Auto. Kies Retro Club Drive in de lijst met muziekapps; controleer zo nodig Launcher aanpassen.
6. Test de functies terwijl je geparkeerd staat. De equalizer, artwork en afspeelbediening kunnen per apparaat verschillen.

## Français

Parcourez les clubs, les années et les sets. Profitez des commandes Android Auto, des photos des clubs, des favoris, de l'historique, de la capsule temporelle et d'un égaliseur facultatif. Disponible en français, néerlandais et anglais.

**Version 1.0.0 :** Première version officielle de ce projet indépendant.

### Installation
1. Téléchargez l'APK depuis la [dernière version](https://github.com/koespruyt/retro-club-drive/releases/latest) et ouvrez-le sur votre téléphone Android (Android 9 ou supérieur).
2. Autorisez temporairement l'installation depuis cette source si nécessaire. Vous pouvez retirer cette autorisation après l'installation.
3. Ouvrez Retro Club Drive et sélectionnez un club, une année et un set.
4. Dans les paramètres Android Auto, touchez dix fois les informations de version. Ouvrez le menu ⋮ → Paramètres développeur → Sources inconnues.
5. Reconnectez votre téléphone à Android Auto et sélectionnez Retro Club Drive dans les applications musicales. Si nécessaire, vérifiez la personnalisation du lanceur.
6. Testez le fonctionnement à l'arrêt. L'égaliseur, les images et les commandes disponibles dépendent de l'appareil.

## English

Browse clubs, years and sets. Enjoy Android Auto media controls, club photos, favourites, listening history, time capsule and an optional equalizer. Available in English, Dutch and French.

**Version 1.0.0:** First official release of this independent project.

### Installation
1. Download the APK from the [latest release](https://github.com/koespruyt/retro-club-drive/releases/latest) and open it on your Android phone (Android 9 or later).
2. If prompted, temporarily allow installation from this source. You can revoke this permission afterwards.
3. Open Retro Club Drive and select a club, year and set.
4. In Android Auto settings, tap the version information ten times to enable developer mode. In the ⋮ menu, select Developer settings → Unknown sources.
5. Reconnect your phone to Android Auto and select Retro Club Drive in the music app list. Check Customize launcher if necessary.
6. Test the app while parked. Equalizer, artwork and playback controls depend on your device.

## Privacy & status

- Uses the official RetroHouse player; no bundled audio, audio downloads or separate streaming server.
- Preferences, favourites and listening history are stored locally. No account is required by this app.
- Independent project, not affiliated with RetroHouse. APK signature and automated tests verified; not tested on a physical Android device or Android Auto. Sideloaded test build, not a Google Play release. Android Auto determines the car display and supported controls. Equalizer support varies by device.
- Configure only while parked. Use the supported media controls while driving.

## Source & build

Source: ZIP attached to each release. Install JDK and Android SDK platform android-35 + build-tools 35.0.0, set `ANDROID_HOME` and run `./build.sh`. If needed, set `ECJ_JAR` to Eclipse ECJ. Run `node tests/bridge.test.js` and `node tests/icon.test.js` to test the simulated player bridge and icon references. The `LocaleTextTest.java` and `ToneCurveTest.java` tests cover translations and equalizer mapping. The APK is signed with a local debug key; installation over an older build requires matching package and signing key. Version 1.0.0 uses a higher Android versionCode than the earlier test builds, so upgrades remain possible when signed with the same key.
