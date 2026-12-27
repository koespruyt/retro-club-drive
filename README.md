# Retro Club Drive – 1.2.2 (testversie)

Een onafhankelijk hobbyproject van **vv4r3zg0d**. Suggesties, verbeterpunten en feedback zijn welkom.

Onafhankelijke Android-mediaspeler voor de officiële RetroHouse-carplayer, gericht op Android Auto. Niet uitgegeven door RetroHouse.

## Installatie
1. Kopieer het APK-bestand naar je Android-telefoon en installeer het. Geef de bestandsbeheerder tijdelijk toestemming om deze app te installeren als Android daarom vraagt. Android 9+.
2. Open de app op de telefoon. Kies Clubs A–Z → letter → club → jaar → set. Start een set om de telefoonweergave te controleren.
3. Voor een APK buiten Google Play: open de Android Auto-instellingen op de telefoon, scroll naar Versie, tik de versie/gegevens tien keer aan, bevestig ontwikkelaarsmodus. Open het menu ⋮ → Ontwikkelaarsinstellingen → Onbekende bronnen. De naam kan per toestel variëren.
4. Verbreek en herstel de Android Auto-verbinding. Controleer of Retro Club Drive in de lijst met muziekapps verschijnt (eventueel ook bij Launcher aanpassen).
5. Test geparkeerd: kies een club en jaar, speel een set, test pauze, volgende en vorige. Schakel naar de autoradio en kies daarna Retro Club Drive rechtstreeks in Android Auto. Test Hervat laatste rit. De zichtbaarheid van zoeken/doorspoelen/±30 s hangt af van de Android Auto-host.
6. Als de app niet zichtbaar is, controleer ontwikkelaarsmodus en onbekende bronnen. Deze APK is een lokaal ondertekende testversie, geen Play Store-release.

## Wat de app doet
- Laadt de openbare clubcatalogus per letter en de officiële setmetadata per club.
- Toont de jaren op basis van de door RetroHouse vermelde gegevens, met een aparte groep voor onbekend jaar.
- Speelt een losse set, het gekozen jaar of alle jaren in volgorde af via de officiële RetroHouse-webspeler.
- Registreert een Android MediaBrowserService en MediaSession voor de bediening via Android Auto. Vorige, volgende, pauze/hervat en seek/±30 seconden worden doorgegeven aan de webspeler.
- De officiële carplayer bewaart de laatste rit in zijn eigen browseropslag.
- Geen downloadfunctie, geen bundeling van audio, geen eigen streamingserver of audio-opslag. Catalogusverzoeken bevatten uitsluitend de noodzakelijke openbare webpagina's; de app bewaart alleen de zichtbare metadata in geheugen.
- Native telefooninterface. Android Auto bepaalt de interface op het autoscherm.

## Teststatus / grenzen
- APK gebouwd met Android API 35, minSDK 28, targetSDK 34 en geverifieerde APK-handtekening.
- Control bridge getest met fictieve sets en een gesimuleerde webspeler.
- HTML-catalogus gecontroleerd tegen de openbare clubindex en Globe-pagina (109 sets, twaalf jaarcategorieën).
- **Niet getest op een echte Android-telefoon, Android Auto Desktop Head Unit of auto.** De WebView moet in achtergrond audio blijven afspelen. Android Auto-versies en head units kunnen verschillen. Als de site zijn webspeler of HTML aanpast, moet de integratie worden bijgewerkt.
- De jaarindeling is gebaseerd op metadata van RetroHouse; dubbele versies kunnen in de catalogus verschijnen. Geen belofte dat elke set op de site beschikbaar blijft.
- Gebruik uitsluitend tijdens stilstand voor configuratie. Tijdens rijden uitsluitend de door Android Auto aangeboden mediafuncties gebruiken.

## Broncode bouwen
Een Linux build zonder externe AndroidX-dependencies: installeer Java JDK en Android SDK platform android-35 + build-tools 35.0.0. Zet ANDROID_HOME en voer `./build.sh` uit. Als er geen javac is, kan ECJ_JAR verwijzen naar Eclipse ECJ. De test kan met `node tests/bridge.test.js` uitgevoerd worden. Het script tekent met de lokale debug-keystore. Bij een andere ondertekeningssleutel moet de oude APK mogelijk verwijderd worden voordat je de nieuwe installeert.

## 1.0.1 – audio
- Extra Android AudioFocusRequest uit de mediaservice verwijderd. De officiële webspeler blijft de enige eigenaar van zijn audiofocus.
- WebView op normaal formaat achter de native lijst geplaatst.
- Diagnoseknop op het telefoonscherm: toont media-opdrachten, afspeelstatus en WebView-versie, zonder streamingadressen.
- De aanpassing is gebouwd en de brugtests zijn uitgevoerd, maar de audiofix moet nog op een echte telefoon worden getest.

## 1.1.0 – uitbreiding

- Nieuw origineel geel retro-smiley-logo.
- Groot afspeelscherm met de officiële clubfoto die de RetroHouse-catalogus bij de club vermeldt. Voor de tijdcapsule toont de app de beschikbare foto bij de huidige set. Artwork gaat ook naar de Android-media-informatie; Android Auto kiest de uiteindelijke weergave.
- EQ met vijf toonbanden (60 Hz, 250 Hz, 1 kHz, 4 kHz, 12 kHz), presets Vlak, Club, Bass boost, Warm retro en Vocal, plus eigen instellingen.
- EQ is standaard uit. Omdat WebView geen publiek audio-session-ID aan de host geeft, gebruikt de app optioneel Androids output-mix-effect (session 0). Dit is niet op alle telefoons of Bluetooth/Android Auto-uitgangen ondersteund. Het effect wordt bij pauze vrijgegeven en de oorspronkelijke instellingen worden hersteld. Er wordt niet in de website-audiostream ingegrepen. De gebruiker kan ook de geluidsinstellingen van het toestel openen.
- Markeer favoriete clubs en sets met een ster in de telefoonlijst; de huidige set kan ook via het afspeelscherm als favoriet gemarkeerd worden. De favorieten zijn aparte categorieën in Android Auto; de host kan de extra favoriet-actie tonen.
- Nonstop favorieten: speelt willekeurige sets uit je favoriete clubs en favoriete sets, desgewenst beperkt tot één jaar. Kies eerst favorieten op de telefoon.
- Tijdcapsule: kiest een willekeurige pagina van het officiële RetroHouse-jaarcatalogusfilter, speelt de sets van dat jaar in willekeurige volgorde en schakelt door naar andere pagina's wanneer een reeks eindigt. De jaarknoppen volgen het ten tijde van ontwikkeling aangetroffen bereik 1987–2016.
- Lokale luistergeschiedenis (100 sets) en luisterpositie per set; favorieten, EQ-keuzes en geschiedenis blijven bewaard op het toestel. De officiële site verzorgt de daadwerkelijke audio.
- Geen audio-opslag, eigen streamingserver of ingebouwde muziekbestanden. Alleen normal metadata en afbeeldingsverwijzingen worden verwerkt.

### Tests
- APK 1.1.0 gecompileerd en APK-handtekening gecontroleerd. Zelfde ondertekening als 1.0.1.
- Gesimuleerde webspeler: volgende/vorige, pauze/hervat, seek, selectie per jaar en afzonderlijke set, willekeurige tijdcapsule-afspeellijst.
- EQ-berekening: frequentietoewijzing, logaritmische interpolatie en apparaatbereik.
- **Niet getest op een echte telefoon of Android Auto.** Werkelijke EQ-ondersteuning is afhankelijk van het toestel. De nieuwe UI, clubfoto's, mix-overgangen en geschiedenis moeten op een echt toestel worden bevestigd. Gebruik alleen de door de auto ondersteunde bediening tijdens het rijden.

## 1.2.0 – meertalig en nieuwe RetroHouse-stijl

- Nederlands, Frans en Engels; kies de taal via NL ▾ / FR ▾ / EN ▾. De voorkeur blijft bewaard. De app-eigen labels, meldingen, EQ en Android Auto-catalogus worden vertaald; de oorspronkelijke setnamen en clubnamen blijven onveranderd.
- Live vernieuwing van de Android Auto-mediacatalogus bij taalwissel; indien het autoscherm de oude labels cachet, verbreek en herstel de verbinding.
- Eigen native vormgeving met het RetroHouse-kleurenpalet (donker #0d0d0f, geel #f5e528, magenta #ff1e9b), afgeronde lijsten en knoppen, geel afspeelaccent en aangepaste smiley.
- Android Auto bepaalt zelf de vormgeving op het autoscherm: de native kleur- en knopwijzigingen zijn voor de telefoon.
- De vertaaltest, EQ-test en gesimuleerde webspelercontrole zijn geslaagd. Nog niet op echte telefoon of Android Auto getest.

## 1.2.1 – neutrale projectidentiteit

- De interne Android-pakketnaam is gewijzigd naar `be.vv4r3zg0d.globedrive`. Deze versie wordt als afzonderlijke app geïnstalleerd; eerdere favorieten en instellingen worden niet automatisch overgenomen. Gebruik de oude versie niet meer voor nieuwe installaties.
- Functioneel dezelfde meertalige app als 1.2.0.

## 1.2.2 – logo

- Geel-zwart smiley-logo zonder magenta lijn. De rest van de RetroHouse-kleurstelling blijft behouden.
- Updates vanaf versie 1.2.1 behouden de appgegevens; een installatie vanaf 1.2.0 gebruikt de nieuwe pakketnaam.
