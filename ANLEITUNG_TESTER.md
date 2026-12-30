# RoadScript Fahrtenbuch – Anleitung für Tester (Beta 1)

Danke, dass du mittestest. Diese Version ist eine **Testversion**. Sie erkennt Fahrten zuverlässig genug für den Alltag, aber es kann noch Fehler geben. Führe dein offizielles Fahrtenbuch während des Tests deshalb zusätzlich wie bisher weiter.

**Getestet ab Android 14.** Ältere Geräte (Android 13) können funktionieren, sind aber nicht geprüft.

Diese Anleitung führt dich Schritt für Schritt durch Installieren und Einrichten. Du brauchst dafür kein technisches Vorwissen. Wie du im Alltag mit der App arbeitest, steht in der [Hilfe](HILFE.md); in der App öffnest du sie unter **Mehr → Hilfe**.

## 1. Installieren

Die App kommt nicht aus dem Play Store, sondern als Datei `roadscript.apk` direkt von mir. Android und vor allem Samsung sind dabei vorsichtig und fragen mehrmals nach. Das ist normal. Plane etwa 10 Minuten ein und geh die Schritte der Reihe nach durch. Die Namen der Menüpunkte können je nach Handy leicht abweichen.

### Schritt 0 (nur Samsung): Automatische Sperre ausschalten

Neuere Samsung-Handys haben die **Automatische Sperre**, oft ab Werk eingeschaltet. Sie blockiert jede App, die nicht aus einem Store kommt, und meldet dann nur „Aus Sicherheitsgründen … nicht installieren“, ohne weiterzuhelfen. Deshalb zuerst:

1. **Einstellungen** öffnen (Zahnrad).
2. **Sicherheit und Datenschutz** antippen.
3. **Automatische Sperre** antippen und ausschalten.
   - Findest du den Punkt nicht: In den Einstellungen oben auf die **Lupe** tippen und „Automatische Sperre“ eingeben. Auf manchen Geräten heißt die Einstellung **Maximale Einschränkungen**.
   - Steht dort schon „Aus“, ist alles gut.

Lässt du die Sperre nach der Installation wieder an, blockiert sie auch die Updates der App. Schalte sie dann für jedes Update kurz aus, oder lass sie während des Tests aus.

### Schritt 1: Datei herunterladen

1. Auf dem **Handy** (nicht am Computer) diesen Link antippen:
   `https://github.com/Liftkind/fahrtenbuch-pro-releases/releases/latest/download/roadscript.apk`
   Er lädt immer die neueste Version.
2. Der Browser (Chrome oder Samsung Internet) warnt, die Datei könnte schädlich sein. **Trotzdem herunterladen** antippen.
3. Unten erscheint kurz „Download abgeschlossen“. Diese Meldung brauchst du nicht, sie darf verschwinden.

### Schritt 2: Datei öffnen

Am zuverlässigsten öffnest du die Datei über die Dateien-App, nicht aus der Mail und nicht aus der Download-Meldung:

- **Samsung:** App **Eigene Dateien** öffnen (oft im Ordner „Samsung“), dann **Downloads**, dann **roadscript.apk** antippen.
- **Andere Handys:** App **Dateien** (Files by Google) öffnen, dann **Downloads**, dann **roadscript.apk** antippen.

Liegen dort mehrere Dateien wie `roadscript (1).apk`, nimm die neueste.

### Schritt 3: Installieren erlauben

Android fragt jetzt, ob die Dateien-App Apps installieren darf. Das musst du nur einmal erlauben.

1. In der Meldung „Aus Sicherheitsgründen ist die Installation unbekannter Apps aus dieser Quelle nicht zulässig“ auf **Einstellungen** tippen.
2. Den Schalter **Erlauben** bzw. **Aus dieser Quelle zulassen** einschalten.
3. Mit der Zurück-Taste (oder Wischgeste) zurückgehen.

### Schritt 4: Installieren

1. „Möchtest du diese App installieren?“ mit **Installieren** bestätigen.
2. Meldet sich **Google Play Protect** mit „App wurde zum Schutz deines Geräts blockiert“ (oder „Unbekannte App“):
   - **Nicht** auf den großen Knopf **Ok** tippen. Ok bricht die Installation ab.
   - Auf **Weitere Details** tippen.
   - Darunter erscheint die Zeile **Trotzdem installieren**, direkt über dem Ok-Knopf. Sie sieht nicht wie ein Knopf aus. Diese Zeile antippen.

   Die Warnung kommt, weil Google die App nicht kennt, nicht weil etwas mit ihr nicht stimmt.
3. Nach „App wurde installiert“ auf **Öffnen** tippen. Auf dem Startbildschirm heißt die App **RoadScript**.

Spätere Updates meldet die App selbst (siehe Abschnitt 7). Du musst die Seite nicht beobachten.

### Wenn es nicht klappt

| Meldung oder Problem | Lösung |
|---|---|
| „Aus Sicherheitsgründen …“, **ohne** Knopf Einstellungen (Samsung) | Die Automatische Sperre ist an. Schritt 0, dann die Datei noch einmal öffnen. |
| „Aus Sicherheitsgründen …“, **mit** Knopf Einstellungen | Schritt 3. |
| Die Erlaubnis von Hand setzen | Samsung: **Einstellungen → Sicherheit und Datenschutz → Weitere Sicherheitseinstellungen → Unbekannte Apps installieren**, dort **Eigene Dateien** (bzw. die App, mit der du die Datei öffnest) wählen und erlauben. Andere Handys: **Einstellungen → Apps → Spezieller App-Zugriff → Unbekannte Apps installieren**. |
| Beim Antippen der Datei passiert nichts | Die Datei über **Eigene Dateien** bzw. **Dateien** öffnen (Schritt 2), nicht aus der Mail. |
| „App wurde nicht installiert“ direkt nach der Play-Protect-Warnung | Du hast dort auf **Ok** getippt. Die Datei ist in Ordnung. Öffne sie noch einmal (Schritt 2), tippe auf **Installieren**, dann auf **Weitere Details** und **Trotzdem installieren** (Schritt 4). |
| „App nicht installiert“ oder „Paket ungültig“ **ohne** Play-Protect-Warnung vorher | Der Download ist unvollständig. Datei in Eigene Dateien löschen und Schritt 1 wiederholen, am besten im WLAN. |
| „App nicht installiert, da das Paket mit einem vorhandenen Paket in Konflikt steht“ | Eine ältere Testfassung von mir ist noch installiert. Melde dich bei mir, bevor du etwas deinstallierst, damit keine Fahrten verloren gehen. |
| „Nicht mit deinem Gerät kompatibel“ | Die App braucht Android 13 oder neuer (Einstellungen → Telefoninfo → Softwareinformationen). |
| Diensthandy oder Arbeitsprofil | Meist sperrt die IT der Firma das Installieren. Das lässt sich nur dort ändern. |
| Nichts davon hilft | Schreib mir an support@roadscript.de mit Handymodell und einem Foto oder Bildschirmfoto der Meldung. |

## 2. Erster Start: Fahrtenbuch einrichten

Beim ersten Öffnen erscheint die Seite **Fahrtenbuch einrichten**. Plane dafür 5 Minuten ein und leg dir den Fahrzeugschein und den aktuellen Tachostand bereit (am besten vorher im Auto ablesen).

1. **Land:** Deutschland oder Österreich antippen, je nachdem, wo du steuerpflichtig bist.
2. Der Kasten **Vorab mit der Steuerberatung klären** ist nur ein Hinweis. Lies ihn kurz und scroll weiter.
3. **Dein Name:** Vor- und Nachname eintragen. Du stehst dann als Fahrer in jeder Fahrt.
4. **Fahrzeug:**
   - **Bezeichnung:** zum Beispiel „VW Golf“.
   - **Kennzeichen:** so wie auf dem Nummernschild, zum Beispiel „M-AB 123“.
   - **Antriebsart:** Benzin, Diesel, Elektro usw. auswählen.
   - **Kilometerstand zu Beginn:** der Stand vom Tacho, nur ganze Kilometer. **Bitte genau eintragen.** Er lässt sich später nicht mehr ändern, sobald die erste Fahrt gespeichert ist.
   - **Fahrzeugmodus:** **Privat** für dein eigenes Auto, mit dem du auch beruflich fährst. **Firma** für einen Firmenwagen mit Fahrtenbuch. Im Zweifel **Privat**.
   - **Kilometersatz** und **Gültig ab:** sind schon vorausgefüllt, „Gültig ab“ mit dem heutigen Tag. Lass sie so, wenn du nichts anderes weißt. Willst du ältere Fahrten nachtragen, wähle bei „Gültig ab“ den Tag der ersten Fahrt.
5. Ganz unten auf **Einrichtung abschließen** tippen.
6. Es erscheint die Seite **Was darf ins Internet?** mit drei Schaltern. Die App funktioniert auch, wenn alles aus ist.
   - **Adressen über Google ermitteln:** Eingeschaltet trägt die App Straße und Ort deiner Fahrten selbst ein. Google bekommt dafür Start und Ziel. Ausgeschaltet trägst du Adressen selbst ein, außer sie stehen in deinem Adressbuch.
   - **Kartenhintergrund laden:** Eingeschaltet siehst du deine Strecken auf einer richtigen Karte, ausgeschaltet auf grauem Hintergrund.
   - **Nach Updates suchen:** Bitte während des Tests eingeschaltet lassen.
   - Dann auf **Weiter** tippen. Ändern kannst du alles später unter **Mehr → Einstellungen → Allgemein**.

Alles außer dem Kilometerstand zu Beginn kannst du später unter **Mehr** ändern.

Danach öffnet sich der Assistent **Fahrterkennung einrichten**. Er hat mit Beacon 7 Schritte, ohne Beacon nur 4 (Berechtigungen, Akku, Beacon, Datensicherung). Oben steht, bei welchem Schritt du bist. Die Zahl steigt auf 7, sobald ein Beacon eingerichtet ist. Unten sind immer drei Knöpfe: **Zurück**, **Überspringen** und **Weiter**. Geh die Schritte der Reihe nach durch, die nächsten Abschnitte erklären jeden davon.

Hast du den Assistenten aus Versehen verlassen: Du findest ihn wieder unter **Mehr → Beacon** oder über den Hinweis auf der **Übersicht**.

## 3. Assistent Schritt 1: Berechtigungen

Damit die App Fahrten selbst erkennt, muss Android ihr vier Dinge erlauben. Auf der Seite stehen dafür vier Knöpfe untereinander. Tipp sie **von oben nach unten** an. Nach jedem Knopf erscheint eine Frage von Android:

Über dem Knopf für den Standort steht in einem farbigen Kasten, wofür die App ihn braucht. Lies ihn kurz.

1. **Standort (genau) erlauben** antippen. Android fragt, ob die App den Standort verwenden darf.
   - Falls zwei Bilder **Genau** und **Ungefähr** zu sehen sind: **Genau** antippen.
   - Dann **Bei Nutzung der App** (oder **Während der App-Nutzung**) antippen. Nicht „Nur dieses Mal“.
2. **Geräte in der Nähe (Bluetooth-Suche) erlauben** antippen. Android fragt, ob die App Geräte in der Nähe finden darf: **Zulassen**.
3. **Benachrichtigungen erlauben** antippen. Android fragt, ob die App Benachrichtigungen senden darf: **Zulassen**.
4. **Standort „immer“ erlauben** antippen. Jetzt öffnet Android eine Einstellungsseite statt einer Frage. Das ist richtig so.
   - Dort **Immer zulassen** antippen.
   - Gibt es den Schalter **Genauen Standort verwenden**, muss er eingeschaltet sein.
   - Dann mit der Zurück-Taste (oder Wischgeste vom Rand) zurück in die App.

Neben jedem Punkt steht jetzt **Erledigt**. Dann unten auf **Weiter** tippen.

**Warum „immer“?** Die App muss die Strecke auch messen, wenn sie gerade nicht offen ist und das Handy in der Tasche steckt. Sie nutzt den Standort nur, solange eine Fahrt läuft oder geprüft wird.

**Wenn es nicht klappt:** Hast du aus Versehen „Nicht zulassen“ gewählt, fragt Android oft kein zweites Mal. Dann erscheint der Knopf **App-Einstellungen öffnen**. Antippen, dann **Berechtigungen**, und dort jede Berechtigung einzeln antippen und erlauben (Standort: **Immer zulassen**). Danach zurück in die App.

## 4. Assistent Schritt 2: Akku

Android legt Apps im Hintergrund gern schlafen, um Akku zu sparen. Dann verpasst die App den Anfang einer Fahrt. Deshalb:

1. **Akkuoptimierung ausschalten** antippen.
2. Android fragt, ob die App immer im Hintergrund laufen darf: **Zulassen**.
3. Neben dem Punkt steht jetzt **Von Akkuoptimierung ausgenommen**.

**Nur bei Samsung** erscheint darunter ein zweiter Punkt **„Nie schlafende Apps“ (Samsung)**. Samsung legt Apps nämlich zusätzlich schlafen. So geht es:

1. **Akku-Einstellungen öffnen** antippen. Die Seite **Akku** öffnet sich.
2. **Grenzen der Hintergrundnutzung** antippen. (Auf älteren Handys: **Hintergrundnutzungslimits**.)
3. **Apps nie automatisch in Standby** antippen. (Auf älteren Handys: **Nie schlafende Apps** oder **Nie in den Standby-Modus versetzte Apps**.)
4. Oben rechts auf **+** tippen.
5. **RoadScript** suchen, antippen (Haken setzen) und auf **Hinzufügen** tippen. Steht RoadScript schon in der Liste oder fehlt es in der Auswahl, ist die App bereits eingetragen. Das ist dann auch gut.
6. Mit der Zurück-Taste zurück in die App und dort beim Samsung-Punkt auf **Erledigt** tippen.

Dann unten auf **Weiter**.

Zusätzlich gilt auf allen Handys: Die App nicht aus der Liste der zuletzt geöffneten Apps wegwischen. Das ist nicht nötig und kann die Erkennung bis zur nächsten Fahrt unterbrechen.

## 5. Assistent Schritte 3 bis 6

### Schritt 3: Beacon

Der Beacon ist ein kleiner Bluetooth-Sender, etwa so groß wie eine Münze oder ein Schlüsselanhänger, der dauerhaft im Auto liegt. Merkt das Handy ihn, weiß die App: Du sitzt im Auto, gleich geht eine Fahrt los.

**Du hast keinen Beacon?** Dann unten auf **Überspringen** tippen. Danach kommt gleich die Datensicherung (unten „Schritt 5“); Kalibrierung, Erkennung und Probefahrt entfallen. Die App funktioniert trotzdem. Du tippst dann vor jeder Fahrt auf **Start** (siehe Abschnitt 8, „Fahrt von Hand“), den Rest macht sie genauso.

**Du hast einen Beacon:**

**Wichtig:** Die App merkt sich genau den Beacon, den du hier antippst. Die Suche findet aber auch Beacons in anderen Autos in der Nähe, zum Beispiel beim Nachbarn oder bei anderen Testern. Tippst du einen fremden Beacon an, zeichnet die App deine Fahrten nicht auf, und du merkst es erst Tage später. Deshalb diesen Schritt bitte genau so machen:

1. Beacon einschalten (meist ein Knopf oder die Batterie-Lasche herausziehen).
2. Andere Autos, in denen ein Beacon liegt, sollten **mindestens 20 m** entfernt sein. Bist du nicht sicher, geh mit Handy und Beacon ein Stück weg, zum Beispiel ins Haus.
3. Das Handy **direkt an den Beacon halten** oder den Beacon aufs Handy legen. So bleibt es während der ganzen Suche.
4. **Beacon suchen** antippen. Die App sucht 30 Sekunden.
5. In der Liste erscheinen Beacons. Neben jedem steht eine Zahl wie „−45 dBm“. Sie zeigt, wie stark das Signal ist: **je näher an null, desto stärker**. Dein Beacon liegt direkt am Handy. Er ist deshalb der oberste mit dem Zusatz **stärkster**, und seine Zahl liegt nah an null, etwa zwischen −30 und −60. Ihn antippen.
   - Haben alle Beacons eine Zahl wie −70, −80 oder noch weiter weg von null: **keinen antippen**. Dein Beacon ist dann nicht in der Liste. Prüfen, ob er eingeschaltet ist und direkt am Handy liegt, dann **Erneut suchen**.
   - Haben zwei oder mehr Beacons eine Zahl nah an null: Ein fremder Beacon ist zu nah. Weiter weggehen und **Erneut suchen**.
   - Manche Autos senden selbst ein Bluetooth-Signal, das in der Liste wie ein Beacon aussieht, oft mit einem Namen wie „XPED-…“. Solche Einträge nie antippen, auch wenn dort **stärkster** steht. Dein Beacon ist der Eintrag, der direkt am Handy eine Zahl nah an null hat.
6. Im Fenster **Beacon zuordnen** dein Fahrzeug wählen und **Zuordnen und koppeln** antippen.
7. Android fragt, ob die App mit dem Gerät verbunden werden darf: **Zulassen** (oder **Koppeln**).
8. Es erscheint „Beacon gekoppelt.“. Steht dort stattdessen die rote Karte „Beacon noch nicht gekoppelt“, halte das Handy direkt an den Beacon und tippe in der Karte auf **Koppeln**. Danach oben links auf den Pfeil **Zurück** tippen, dann bist du wieder im Assistenten.
9. Jetzt den Beacon **fest in dein Auto legen**, zum Beispiel ins Handschuhfach, nicht in die Sonne. Dort bleibt er immer, auch wenn du nicht fährst. Nicht im Haus und nicht in der Jackentasche lassen. Dann im Assistenten **Weiter**.

Findet die App nichts („Kein Beacon gefunden“): Ist Bluetooth am Handy eingeschaltet? Ist der Beacon eingeschaltet und direkt am Handy? Dann **Erneut suchen**.

**Welcher Beacon?** Du bist an keinen bestimmten Hersteller gebunden. Beim Kauf auf drei Dinge achten: Er sendet als **iBeacon**, behält immer dieselbe Bluetooth-Adresse (bei manchen Modellen einstellbar), und die Batterie lässt sich wechseln. Welches Modell ich empfehle, sage ich dir, sobald ich es selbst mit der App getestet habe.

**Beacons, die ihre Adresse wechseln, funktionieren nicht.** Manche Beacons ändern ihre Bluetooth-Adresse alle paar Minuten. Die App erkennt sie dann nicht mehr als deinen Beacon. Die Adresse steht in der Suchliste unter jedem Beacon („Adresse 00:60:37:…“). Willst du deinen Beacon prüfen: Adresse abfotografieren, 20 Minuten warten und noch einmal suchen. Steht bei deinem Beacon jetzt eine andere Adresse, nimm einen anderen Beacon oder schreib mir.

### Schritt 4: Kalibrierung (nur mit Beacon)

Die App lernt hier, wie stark der Beacon im Auto zu sehen ist und wie stark im Haus. So startet keine Fahrt, nur weil du im Haus nahe am geparkten Auto sitzt.

1. **Kalibrieren** antippen.
2. Der Beacon liegt schon an seinem festen Platz im Auto (Schritt 3, Punkt 9). Mit dem Handy ins Auto setzen und **Im Auto messen** antippen. 30 Sekunden warten. Während der Messung steht dort „Beacon wird empfangen.“. Kommt am Ende „Beacon im Auto nicht empfangen“, prüfe, ob der Beacon im Auto liegt, und tippe auf **Erneut messen**.
3. Mit dem Handy ins Haus gehen, an den Platz, der dem Auto am nächsten ist und an dem das Handy oft liegt. **Im Haus messen** antippen und warten.
4. Die App zeigt jetzt eine Meldung. Lies sie, bevor du weitertippst:
   - „Im Auto lag das Signal meist über … , im Haus meist unter …“ oder „Im Haus war der Beacon nicht zu sehen“: **Alles richtig.** **Übernehmen** antippen, dann **Weiter**.
   - „Die Werte im Auto und im Haus überschneiden sich“: **Hier stimmt etwas nicht.** Meist ist ein fremder Beacon zugeordnet, oder dein Beacon liegt nicht im Auto. Zurück zu Schritt 3 und den Beacon neu suchen, dabei genau die Punkte 2 bis 5 beachten. Danach neu kalibrieren.

Wohnst du so, dass das Auto direkt vor dem Fenster steht, kann die Überschneidung auch mit dem richtigen Beacon vorkommen. Bist du sicher, dass du den richtigen Beacon zugeordnet hast, tippe auf **Übernehmen**. Die Probefahrt (Abschnitt 5, nach Schritt 6) zeigt dann, ob alles stimmt.

### Schritt 5: Datensicherung

Das Fahrtenbuch liegt nur auf deinem Handy. Geht das Handy verloren oder kaputt, sind die Fahrten ohne Sicherung weg. Diesen Schritt bitte **nicht** überspringen.

1. **Ordner für automatische Sicherung wählen** antippen. Android zeigt eine Seite mit Ordnern.
2. Einen Ordner wählen, am besten so:
   - Steht oben schon **Documents** (oder **Dokumente**), bist du richtig. Sonst oben links auf die drei Striche **☰** tippen, den Speicher deines Handys wählen (er heißt wie dein Handy, z. B. „Galaxy A54“) und **Documents** antippen.
   - Oben auf das Symbol **Neuer Ordner** tippen (Ordner mit Plus; falls nicht zu sehen: oben rechts **⋮** und **Neuer Ordner**). **Fahrtenbuch** eintippen und **OK**. Den neuen Ordner antippen, damit du darin bist.
3. Unten auf **Diesen Ordner verwenden** tippen.
4. Android fragt, ob die App auf die Dateien in diesem Ordner zugreifen darf: **Zulassen**.
5. Die App legt sofort die erste Sicherung an und sichert ab jetzt jeden Tag selbst dorthin. Neben dem Punkt steht **Sicherung vorhanden**. Dann **Weiter**.

Meldet Android „Dieser Ordner kann nicht verwendet werden“, bist du im obersten Ordner oder im Ordner Download. Dann einen Ordner wie Documents/Fahrtenbuch wählen (Schritt 2).

Eine Sicherung im Handyspeicher hilft, wenn die App kaputtgeht, aber nicht, wenn das Handy verloren geht. Wie du zusätzlich in die Cloud oder an dich selbst sicherst, steht in Abschnitt 6.

### Schritt 6: Erkennung einschalten (nur mit Beacon)

1. **Standard (empfohlen)** ausgewählt lassen.
2. **Erkennung jetzt einschalten** antippen.

### Schritt 7: Probefahrt (nur mit Beacon, wichtig)

Diese Seite erinnert dich an die Probefahrt. Fahren kannst du später; tippe einfach weiter.

Zum Schluss zeigt die **Zusammenfassung**, was fertig ist. Steht dort ein Schritt als offen, kannst du ihn antippen und nachholen. Die Probefahrt bleibt offen, bis die App eine Fahrt selbst erkannt hat.

Mach vor dem ersten richtigen Einsatz eine kurze Probefahrt. Nur so siehst du sicher, dass die App deinen Beacon erkennt.

1. Das Handy wie im Alltag mitnehmen (Tasche, Halterung). Die App muss nicht offen sein. **Nicht** auf **Start** tippen, die App soll die Fahrt selbst erkennen.
2. Einsteigen und mindestens 5 Minuten fahren, gern eine Runde um den Block mit etwas mehr als 1 km.
3. Parken, aussteigen und ein paar Minuten warten.
4. Es kommt eine Benachrichtigung mit km und Strecke, und die Fahrt steht in der **Prüfliste** bzw. unter **Fahrten**. Dann ist alles richtig eingerichtet.

Kommt keine Fahrt:

- Liegt der Beacon im Auto und ist er eingeschaltet?
- Ist der Statusbalken auf der Übersicht grün (siehe unten)?
- Den Beacon noch einmal neu suchen und zuordnen wie in Schritt 3, mit dem Handy direkt am Beacon und ohne fremde Autos in der Nähe. Danach neu kalibrieren (Schritt 4) und die Probefahrt wiederholen.
- Klappt es dann immer noch nicht: Fehler melden (Abschnitt 9) und in die Beschreibung „Probefahrt nicht erkannt“ mit Uhrzeit schreiben.

Wiederhole die Probefahrt, wenn du den Beacon neu zugeordnet oder die Batterie gewechselt hast.

### Nach dem Assistenten: Adressen eintragen (empfohlen)

Damit die App weiß, wann du zu Hause oder in der Arbeit bist, trag deine wichtigsten Orte ein: **Mehr → Adressen**, dann **+**. Mindestens die Wohnung und die Arbeitsstelle, bei doppelter Haushaltsführung auch den Familienwohnsitz.

### Ist alles richtig eingestellt?

Oben auf der **Übersicht** steht ein schmaler **Statusbalken**. Grün heißt alles in Ordnung. Rot nennt kurz den Grund, zum Beispiel „Bluetooth aus“. Antippen führt direkt zum Beheben. Genaueres steht unter **Mehr → Diagnose**.

## 6. Datensicherung im Alltag

Die automatische Sicherung aus dem Assistenten läuft von selbst: einmal am Tag, die letzten 14 Sicherungen bleiben liegen, ältere löscht die App. Gab es 7 Tage keine Sicherung oder schlägt sie fehl, zeigt die App einen Hinweis auf der Übersicht. Du findest alles unter **Mehr → Einstellungen → Datensicherung**.

**Zusätzlich außerhalb des Handys sichern (empfohlen),** etwa einmal im Monat:

1. **Mehr → Einstellungen → Datensicherung** öffnen.
2. Unter **Von Hand sichern** auf **Jetzt sichern** tippen.
3. Android fragt, wo die Datei hin soll. Oben links auf **☰** tippen und **Google Drive** oder **Dropbox** wählen, wenn es dort steht. Dann **Speichern**. OneDrive erscheint dort nicht, weil die OneDrive-App kein Speichern aus anderen Apps zulässt.
   - In der Cloud liegt die Sicherung beim Anbieter. Damit gibst du deine Fahrten an ihn weiter. Schalte deshalb die Verschlüsselung ein (siehe unten).
   - Steht dort keine Cloud, speichere die Datei in Documents/Fahrtenbuch und schick sie dir danach per Mail an dich selbst.

**Verschlüsseln (empfohlen, wenn die Sicherung in die Cloud geht):**

1. **Mehr → Einstellungen → Datensicherung → Verschlüsselung**, Schalter **Sicherungen verschlüsseln** einschalten.
2. Ein Passwort zweimal eingeben, das Kästchen „Ich habe verstanden …“ antippen und **Einschalten**.
3. **Schreib das Passwort auf Papier.** Ohne das Passwort lässt sich eine verschlüsselte Sicherung nicht wiederherstellen. Niemand kann es zurücksetzen, auch ich nicht.

**Wiederherstellen** (zum Beispiel auf einem neuen Handy):

1. App installieren (Abschnitt 1) und öffnen.
   - Die Seite **Fahrtenbuch einrichten** kurz ausfüllen. Die Angaben ersetzt gleich die Sicherung.
   - Im Assistenten Schritt 1 und 2 erledigen (Abschnitte 3 und 4), die übrigen Schritte **überspringen**.
2. **Mehr → Einstellungen → Datensicherung → Wiederherstellen → Sicherung auswählen …**
3. Die Sicherungsdatei suchen und antippen. Sie heißt `fahrtenbuch-…` und endet auf `.zip` oder, wenn verschlüsselt, auf `.fbsich`.
4. Die App zeigt, was in der Sicherung steckt. Mit **Wiederherstellen** bestätigen. Bei einer verschlüsselten Sicherung fragt sie nach dem Passwort. Danach startet die App neu.
5. Auf dem neuen Handy danach den Sicherungsordner und gegebenenfalls die Verschlüsselung wieder einschalten.

## 7. Updates

Die App fragt einmal am Tag bei GitHub nach, ob es eine neue Version gibt. Dabei sendet sie keine Daten von dir.

**Samsung:** Hast du die Automatische Sperre nach der Installation wieder eingeschaltet (Abschnitt 1, Schritt 0), schalte sie vor dem Update kurz aus. Sonst blockiert sie das Update ohne klare Meldung.

So installierst du ein Update:

1. Es erscheint die Benachrichtigung **Update auf Version … verfügbar**. Antippen. (Hast du sie weggewischt: **Mehr → Über die App**.)
2. Auf **Herunterladen und installieren** tippen. Die App legt vorher selbst eine Sicherung an.
3. **Nur beim ersten Update:** Die App meldet, dass du die Installation einmal erlauben musst. **Installation erlauben** antippen, auf der Einstellungsseite den Schalter **Aus dieser Quelle zulassen** (oder **Erlauben**) einschalten und mit der Zurück-Taste zurück in die App. Dann noch einmal **Herunterladen und installieren**.
4. Fragt Android, ob du die App aktualisieren möchtest, tippe auf **Aktualisieren**. (Ab Version 0.15.0 entfällt diese Frage meistens.)
5. Meldet sich **Google Play Protect**, **nicht** auf Ok tippen, sondern auf **Weitere Details** und dann auf die Zeile **Trotzdem installieren** (oder **Ohne Prüfung installieren**).
6. Die App schließt sich kurz. Öffnet sie sich nicht von selbst, tippe auf die Mitteilung **RoadScript ist aktualisiert** oder auf das App-Symbol. Deine Fahrten bleiben erhalten.

Während einer laufenden Fahrt installiert die App nicht. Dann einfach nach der Fahrt.

Ohne Benachrichtigung prüfen: **Mehr → Über die App → Jetzt prüfen**. Die Update-Prüfung lässt sich dort ausschalten; bitte lass sie während des Tests an.

**Wenn es nicht klappt:**

| Meldung oder Problem | Lösung |
|---|---|
| „GitHub ist gerade nicht erreichbar“ | Internet prüfen (WLAN oder mobile Daten an) und später erneut versuchen. |
| „Die Installation wurde abgebrochen“ | Du hast bei Android auf Abbrechen getippt. Einfach noch einmal **Herunterladen und installieren**. |
| Samsung: „Aus Sicherheitsgründen …“ ohne Knopf | Die Automatische Sperre ist an. Ausschalten (Abschnitt 1, Schritt 0) und erneut versuchen. |
| Es passiert gar nichts | Neueste Version von Hand laden wie in Abschnitt 1, Schritte 1 bis 4. Du installierst einfach drüber, deine Daten bleiben erhalten. **Nicht vorher deinstallieren**, sonst sind die Fahrten weg. |

## 8. Im Alltag

- **Handy beim Fahren:** Leg das Handy am besten in eine Halterung oder offen auf eine Ablage, nicht tief in eine Tasche, ins Handschuhfach oder unter den Sitz. Dort hat es oft keinen guten GPS-Empfang. Die Fahrt wird trotzdem erkannt, aber auf der Karte fehlen Stücke (gestrichelte Linie), und die Kilometer können etwas zu kurz sein. Schalte beim Fahren auch den Energiesparmodus des Handys möglichst aus.
- Nach jeder Fahrt kommt eine Benachrichtigung mit km und Strecke. Tippe „Beruflich“ oder „Privat“, oder öffne die Fahrt zum Ergänzen.
- **„Fahrt nicht eingetragen“:** Diese Mitteilung kommt, wenn die App eine Fahrt erkannt hat, sie aber nicht eintragen konnte, zum Beispiel weil das Auto schon als zurückgegeben eingetragen ist. Tippe darauf, wähle das richtige Auto, ergänze die Orte und tippe auf **Speichern**.
- **„Fahrt noch nicht gespeichert“:** Die Fahrt geht nicht verloren, die App versucht es von selbst weiter. Bleibt der Hinweis stehen, tippe darauf und melde den Fehler.
- Offene Fahrten stehen in der **Prüfliste** (Hinweis auf der Übersicht, „… Einträge prüfen“). Bitte innerhalb weniger Tage einordnen.
- **Schnell einordnen per Wischen:** In der Fahrtenliste und der Prüfliste eine Fahrt nach rechts wischen = beruflich, nach links = privat. Fehlt danach nichts, ist die Fahrt bestätigt. Vertan? In die andere Richtung wischen. Seltene Aktionen wie Stornieren findest du in der Fahrt oben rechts im Menü ⋮.
- **Tank- und Ladestopps:** Speichere Tankstellen und Ladesäulen, die du öfter nutzt, als Adresse mit dem Typ „Tank- oder Ladestopp“. Eine Pause dort teilt die Fahrt nicht, sie erscheint als Zwischenstopp „Laden“ bzw. „Tanken“. Hast du eine Fahrt doch in zwei Teilen, kannst du sie in der Fahrtenliste zusammenführen. Hält die Fahrt an einem anderen Ort, fragt die Prüfliste „Halt zum Tanken oder Laden?“. Tippe nur dann auf „Ja“, wenn du dort wirklich getankt oder geladen hast. Warst du einkaufen oder bei einem Termin, tippe „Nein, anderer Halt: getrennt lassen“.
- **Fahrt von Hand:** Hat das Auto keinen Beacon (Mietwagen, zweites Auto) oder erkennt die App eine Fahrt nicht, tippe auf der Übersicht oben rechts in der blauen Leiste auf **▶ Start** und bestätige mit **Fahrt starten**. Die App zeichnet dann mit GPS auf. Beenden mit **■ Stopp** oben rechts oder mit „Beenden“ in der Benachrichtigung; die App fragt vorher immer nach. Eine von Hand gestartete Fahrt endet nie von selbst; steht das Auto 30 Minuten, erinnert die App.
- **Tachostand:** Wenn die App erinnert (normalerweise einmal pro Woche), den Tachostand eintragen: auf der **Übersicht** den Kilometerstand antippen. Hast du mehrere Autos, sagt die Erinnerung, welches dran ist. Kleine Abweichungen (bis 1 %, mindestens 2 km) sind normale Messabweichungen. Mit **Verteilen** rechnet die App sie anteilig auf die erkannten Fahrten seit dem letzten Abgleich um.
- **Menü „Mehr“:** Die Punkte stecken in Abschnitten. Tippe zuerst auf die Überschrift (z. B. **Einstellungen** für die Datensicherung), dann erscheint der Menüpunkt.
- **Statistik:** Unter **Mehr → Statistik** siehst du Kilometer, Fahrzeit, häufigste Ziele und Kosten, mit Vergleich zu früher. Beruflich ist überall blau, privat orange und der Arbeitsweg grün.
- **Berichte:** Unter **Mehr → Export** gibt es PDF, Excel und CSV, wählbar nach Zeitraum, Fahrzeug, Kategorien und Fahrern. Name und Anschrift für das Deckblatt trägst du unter **Mehr → Angaben für Berichte** ein.
- **Karte:** In der Fahrt siehst du die gefahrene Strecke auf einer kleinen Karte (antippen für groß, mit zwei Fingern zoomen). Das Kartensymbol im Reiter „Fahrten“ zeigt alle Fahrten eines Monats, das unter **Mehr → Adressen** deine Adressen mit Radius. Dort legt langes Drücken eine neue Adresse an. Der Kartenhintergrund kommt von OpenStreetMap; ohne Netz siehst du Ausschnitte, die du schon einmal angesehen hast. Ist die Karte grau, ist er ausgeschaltet. Einschalten: **Mehr → Einstellungen → Allgemein → Kartenhintergrund laden**.
- **Belege und Kosten:** Dafür brauchst du einen persönlichen Code, frag mich danach. Gib ihn unter **Mehr → Einstellungen → Allgemein** bei **Belege und Kosten freischalten** ein. Danach gilt: Unten im Menü unter **Belege** fotografierst du Belege fürs Laden, Tanken oder Parken und siehst, was das Auto kostet. Die App liest Betrag, Datum und Menge aus dem Foto oder PDF, du prüfst und speicherst. Die Liste zum Weitergeben findest du unter **Mehr → Export**, Auswahl **Belege und Kosten**. Brauchst du das nicht, schalte es unter **Mehr → Einstellungen → Allgemein** ab.
- Fahrten werden nie gelöscht, sondern storniert. Das ist für ein ordnungsgemäßes Fahrtenbuch nötig.

## 9. Fehler melden

Fehlt eine Fahrt, ist eine Strecke falsch oder stürzt die App ab:

1. **Mehr → Fehler melden** öffnen und auf **Fehler melden …** tippen.
2. Zeitraum wählen (z. B. „Heute“) und kurz beschreiben, was passiert ist (Datum, Uhrzeit, was du erwartet hast).
3. Auf **Erstellen und senden** tippen. Hast du mehrere E-Mail-Programme, fragt die App „Mit welchem E-Mail-Programm senden?“. Dann öffnet sich eine fertige Mail an **support@roadscript.de**, der Bericht hängt als ZIP-Datei an. Prüfe die Mail und tippe auf Senden. Danach steht auf dem Bildschirm, wie es weitergeht; die Adresse lässt sich dort auch kopieren. Ohne E-Mail-Programm hilft der Knopf **Anders teilen**.

Orte im Bericht sind standardmäßig unkenntlich gemacht. Der Bericht enthält kein Fahrtenbuch, keine Belege, keine Adressen, Namen oder Kennzeichen. Kreuzt du **Auswertung mit KI erlauben** an, darf ich den Bericht mit einer KI auswerten (Claude von Anthropic). Damit finde ich Fehler meist schneller. Ohne Haken lese ich ihn nur selbst.

Fragen und Rückmeldungen jeder Art gern ebenfalls an support@roadscript.de.

## 10. Bekannte Einschränkungen von Beta 1

- Die App zeichnet während der Testphase Erkennungssignale auf (für Fehlerberichte). Das lässt sich unter Mehr → Diagnose abschalten; alte Aufzeichnungen löscht die App nach 30 Tagen.
- Die App ersetzt keine Steuerberatung.

## 11. Datenschutz

Deine Fahrten bleiben auf deinem Handy. Was die App ins Internet schickt und wie ich mit Fehlerberichten umgehe, steht in der [Datenschutzerklärung](DATENSCHUTZ.md).
