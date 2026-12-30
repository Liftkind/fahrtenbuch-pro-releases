# RoadScript Fahrtenbuch – Hilfe

> **Neu:** Die Hilfe gibt es jetzt übersichtlicher auf unserer Webseite: **https://achimwegner.com/roadscript/hilfe/** Dort findest du auch die [Installationshilfe](https://achimwegner.com/roadscript/installation/) und [häufige Fragen](https://achimwegner.com/roadscript/faq/).

Diese Seite erklärt, wie du mit der App im Alltag arbeitest. Wie du sie installierst und einrichtest, steht in der [Installationshilfe auf der Webseite](https://achimwegner.com/roadscript/installation/). Fragen, die hier nicht beantwortet werden, gern an **support@roadscript.de**.

**Inhalt**

1. [Erste Schritte](#1-erste-schritte)
2. [Erkennung und Beacon](#2-erkennung-und-beacon)
3. [Fahrten einordnen](#3-fahrten-einordnen)
4. [Fahrt von Hand](#4-fahrt-von-hand)
5. [Laden und Tanken unterwegs](#5-laden-und-tanken-unterwegs)
6. [Tachoabgleich und Verteilen](#6-tachoabgleich-und-verteilen)
7. [Berichte und Export](#7-berichte-und-export)
8. [Karte](#8-karte)
9. [Datensicherung und Verschlüsselung](#9-datensicherung-und-verschlüsselung)
10. [Neues Fahrtenbuch beginnen](#10-neues-fahrtenbuch-beginnen)
11. [Fahrzeug wechseln oder abschließen](#11-fahrzeug-wechseln-oder-abschließen)
12. [Handy wechseln oder verkaufen](#12-handy-wechseln-oder-verkaufen)
13. [Fehler melden](#13-fehler-melden)
14. [Häufige Fragen](#14-häufige-fragen)
15. [Belege und Kosten](#15-belege-und-kosten)

## 1. Erste Schritte

Beim ersten Start trägst du Land, Namen und Fahrzeug ein. Danach fragt die App auf der Seite **Was darf ins Internet?**, welche Funktionen das Internet nutzen dürfen (siehe Abschnitt 14). Dann führt dich ein Assistent in sieben Schritten durch Berechtigungen, Akku, Beacon, Kalibrierung, Datensicherung, das Einschalten der Erkennung und eine kurze Probefahrt. Ohne Beacon sind es nur vier Schritte: Berechtigungen, Akku, Beacon (überspringen) und Datensicherung. Jeden Schritt mit den genauen Knöpfen beschreibt die [Anleitung für Tester](ANLEITUNG_TESTER.md), Abschnitte 2 bis 5.

Danach brauchst du die App im Alltag kaum zu öffnen. Sie erkennt Fahrten selbst und fragt nach jeder Fahrt per Benachrichtigung, ob sie beruflich oder privat war.

> **Wichtig:** Ob das Finanzamt ein Fahrtenbuch anerkennt, entscheidet es im Einzelfall. Kläre das bitte vorab mit deiner Steuerberatung. Die App ersetzt keine Steuerberatung, und wir können keine Anerkennung zusagen.

## 2. Erkennung und Beacon

**Statusbalken:** Oben auf der Übersicht zeigt ein schmaler Balken zwei Leuchten, eine für die Erkennung und eine für den Beacon. Grün heißt alles in Ordnung. Rot nennt kurz den Grund, etwa „Bluetooth aus“ oder „Standort nicht immer erlaubt“. Antippen führt direkt dorthin, wo du es behebst. Genauere Angaben stehen unter **Mehr → Diagnose**.

**Große rote Karte:** Ist Bluetooth oder der Standort im Handy ausgeschaltet, kann die App keine Fahrten erkennen. Dann steht auf der Übersicht eine rote Karte. Tippe auf **Einschalten** und schalte Bluetooth oder den Standort ein. Danach verschwindet die Karte von selbst.

Die rote Karte erscheint auch, wenn die Fahrterkennung selbst ausgeschaltet ist. Dann trägt die App keine Fahrten automatisch ein. Ein Tipp auf **Einschalten** genügt.

**Erkennung ausschalten:** Läuft gerade eine erkannte Fahrt, sagt die App dir das vorher. Tippst du auf **Beenden und ausschalten**, wird die Fahrt beendet und gespeichert.

**Beacon-Warnung:** Auf der Übersicht und als Benachrichtigung „Beacon prüfen“ meldet die App zwei Dinge:

- *Seit mehr als 3 Tagen nicht gesehen:* Das Handy hat den Beacon 3 Tage lang nicht empfangen. Auf der Übersicht steht dann zum Beispiel „Beacon fehlt seit 6 Tagen“. Vielleicht bist du nicht gefahren, der Beacon liegt nicht mehr im Auto oder seine Batterie ist leer. Bist du in der Zeit gefahren, fehlen diese Fahrten vermutlich. Dann bitte einen Fehler melden (Abschnitt 13).
- *Beacon mit anderer Adresse:* In der Nähe sendet ein Beacon deine Kennung, aber mit einer anderen Bluetooth-Adresse, und dein eigener war seit über einem Tag nicht zu sehen. Meist hat dein Beacon nach einem Batteriewechsel eine neue Adresse bekommen. Such ihn unter **Mehr → Beacon** neu und ordne ihn zu.

**Batterie:** Den Batteriestand des Beacons liest die App noch nicht aus. Ist die Batterie leer, merkst du es an der Warnung „nicht gesehen“. Wechsle sie am besten vorher, wie der Hersteller es empfiehlt.

Die App prüft stündlich. Fehlt der Beacon, erinnert sie dich alle 3 Tage daran, bis das Handy ihn wieder sieht. Den anderen Hinweis meldet sie nur einmal. Ist die Erkennung ausgeschaltet, sucht sie den Beacon nicht und warnt auch nicht. Ist alles wieder in Ordnung, verschwindet die Benachrichtigung von selbst.

**Samsung-Handys** beenden Apps im Hintergrund besonders gern. Trag die App unter **Einstellungen → Akku → Hintergrundnutzungslimits → Nie in den Standby-Modus versetzte Apps** ein und stell unter **Einstellungen → Apps → RoadScript → Akku** „Nicht eingeschränkt“ ein. Die Bezeichnungen weichen je nach One-UI-Version leicht ab.

**Wo das Handy beim Fahren liegt:** Für eine genaue Strecke braucht das Handy Empfang von den GPS-Satelliten. Am besten klappt das in einer Halterung an der Scheibe oder offen auf einer Ablage. Tief in einer Hand- oder Jackentasche, im Handschuhfach oder unter dem Sitz ist der Empfang oft schlecht. Die Fahrt erkennt die App trotzdem, aber auf der Karte fehlen dann Stücke der Strecke (gestrichelte Linie „GPS-Lücke“), und die Kilometer können etwas zu kurz sein. Auch der **Energiesparmodus** des Handys kann GPS einschränken, wenn der Bildschirm aus ist. Schalte ihn beim Fahren möglichst aus.

**Beacon tauschen oder neu kalibrieren:** unter **Mehr → Beacon**.

**„Beacon noch nicht gekoppelt“:** Steht diese Karte unter **Mehr → Beacon**, fehlt der letzte Schritt. Halte das Handy direkt an den Beacon, tippe auf **Koppeln** und bestätige die Frage von Android.

**Kalibrierung meldet „Beacon im Auto nicht empfangen“:** Prüfe, ob der Beacon wirklich im Auto liegt, und tippe auf **Erneut messen**. Hilft das nicht, ist vielleicht die Batterie leer oder der falsche Beacon zugeordnet. Dann tippe auf **Beacon neu suchen** und halte das Handy direkt an den Beacon.

**Kalibrierung warnt „Im Haus war der Beacon stärker als im Auto“:** Dann liegt der Beacon vermutlich nicht im Auto, oder es ist der falsche zugeordnet. Tippe **Beacon neu suchen** und such ihn mit dem Handy direkt am Beacon im Auto.

**Probefahrt:** Nach dem Zuordnen eines Beacons zeigt der Statusbalken „Probefahrt ausstehend“, bis die App eine Fahrt selbst erkannt hat. Fahr einfach ein paar Minuten, danach steht die Fahrt in der Prüfliste. Startest du vorher eine Fahrt von Hand, fragt die App nach dem Beenden, ob der Beacon im Auto lag.

**Mitteilung „Beacon nicht dabei?“:** Die App hat bemerkt, dass dein Beacon nicht mitgefahren ist, etwa weil er im Haus liegt oder der Beacon eines anderen Autos zugeordnet ist. Es gibt zwei Fälle:

- **Nach der Fahrt:** Der Beacon war nur beim Losfahren zu sehen und danach mindestens drei Minuten Fahrt nicht mehr. Die Fahrt ist aufgezeichnet.
- **Beim Losfahren:** Der Beacon verschwindet, noch bevor die Fahrt beginnt. Die App legt keine Fahrt an; starte sie bei Bedarf in der Übersicht von Hand.

Liegt der Beacon so weit weg, dass das Handy ihn gar nicht empfängt, merkt die App nichts von der Fahrt und kann auch nichts melden. Tippe auf die Mitteilung, um den Beacon zu prüfen. Sie kommt höchstens einmal am Tag.

**Fremde Beacons mit gleicher Kennung:** Viele günstige Beacons kommen mit derselben Werkskennung. Damit der Beacon im Auto neben dir keine Fahrt startet, merkt sich die App beim Zuordnen die Bluetooth-Adresse deines Beacons und zählt ab dann nur ihn. Die Suche unter **Mehr → Beacon** zeigt deshalb zu jedem Beacon auch die Adresse. Sind mehrere Beacons in der Nähe, sagt die Suche dir das. Halte das Handy direkt an deinen Beacon und tippe nur auf ihn; andere Autos mit Beacon sollten mindestens 20 m entfernt sein. Ist das Signal des angetippten Beacons dafür zu schwach (unter −65 dBm), fragt die App nach.

**Beacon wechselt seine Kennung:** Manche Beacons ändern ihre Kennung von selbst, etwa mit der Temperatur. Das ist kein Fehler. Die App erkennt deinen Beacon an seiner Bluetooth-Adresse, auch mit neuer Kennung. In der Suche steht er deshalb nur einmal, mit der Kennung, die er gerade sendet.

## 3. Fahrten einordnen

Nach jeder Fahrt kommt eine Benachrichtigung mit Kilometern und Strecke. Tippe **Beruflich** oder **Privat**. Antippen der Benachrichtigung öffnet die Fahrt, dort ergänzt du Reisezweck, Geschäftspartner oder Fahrer.

**Monate:** In der Fahrtenliste ist der laufende Monat aufgeklappt. Tippe auf eine Monatszeile, um den Monat auf- oder zuzuklappen. Hat der neue Monat noch keine Fahrt, ist der letzte Monat mit Fahrten offen.

**„Mehr“:** Die Einträge sind in Abschnitte gegliedert. Tippe auf eine Überschrift (zum Beispiel „Stammdaten“), um den Abschnitt zu öffnen. Ist eine Sicherung fällig, steht das bei „Einstellungen“.

**Info-Symbol (i):** Auf den Seiten steht nur ein kurzer Satz. Ein Tipp auf das „i“ daneben zeigt die ausführliche Erklärung.

**Per Wischen:** In der Fahrtenliste und in der Prüfliste eine Fahrt nach rechts wischen heißt beruflich, nach links privat. Fehlt danach keine Pflichtangabe, ist die Fahrt bestätigt. Vertan? In die andere Richtung wischen.

**Fahrten filtern und gemeinsam einordnen:** Tippe in der Fahrtenliste oben auf das Filtersymbol und wähle Zeitraum, Fahrttyp und Kategorie, zum Beispiel Dezember, **Privat** und **Ohne Kategorie**. Über der Liste stehen dann der Filter, die Anzahl und die Kilometer. Mit **Alle auswählen** markierst du alle Treffer; einzelne kannst du durch Antippen ab- und wieder anwählen. **Einordnen** oben rechts setzt Fahrttyp und Kategorie für alle markierten Fahrten. Nur einzelne Fahrten? Drücke lange auf die erste und tippe die anderen an.

- **Arbeitsweg** im Feld Fahrttyp zeigt alle Fahrten „Wohnung ↔ Arbeit“, mit dem Zeitraum **Jahr** also deine Arbeitswege eines Jahres. Eine Kategorie brauchen sie nicht; deshalb erscheinen sie auch nicht unter **Ohne Kategorie**.
- Fahrten aus abgeschlossenen Monaten werden angezeigt, lassen sich aber nicht mehr ändern. Ordne sie vor dem Monatsabschluss ein.
- Der Filter bleibt, bis du **Zurücksetzen** tippst oder die App neu startest.

**Prüfliste:** Fahrten, bei denen etwas fehlt oder unsicher ist, sammelt die App in der **Prüfliste**. Du öffnest sie über den Hinweis „… Einträge prüfen“ auf der Übersicht oder oben in der Fahrtenliste. Ordne Fahrten bitte innerhalb weniger Tage ein; das Finanzamt erwartet ein zeitnah geführtes Fahrtenbuch.

**Frist von 7 Tagen (Modus „Firma“):** Beim elektronischen Fahrtenbuch akzeptiert die Finanzverwaltung, wenn Fahrttyp, Reisezweck und Geschäftspartner bis 7 Tage nach der Fahrt eingetragen sind. Fehlt danach noch etwas, kennzeichnet die App die Fahrt als „verspätet ergänzt“. Damit du das nicht verpasst, kommt am Abend vorher eine Mitteilung „Morgen letzter Tag zum Eintragen“. Abschalten kannst du sie unter **Mehr → Einstellungen → Allgemein → Erinnerung vor Ablauf der Frist**.

**Vorschläge:** Nach jeder Fahrt schlägt die App vor, ob sie beruflich oder privat war und welche Kategorie passt. Ein Vorschlag ist nur ein Vorschlag; bestätigen musst du selbst. Wie der Vorschlag entsteht, steht unten unter „Einordnungsregeln“.

**Korrigieren und stornieren:** Fahrten werden nie gelöscht. Seltene Aktionen wie Stornieren oder Teilen am Zwischenstopp findest du in der Fahrt oben rechts im Menü ⋮. Mehrere Fahrten führst du zusammen, indem du in der Fahrtenliste lange auf eine Fahrt drückst und weitere antippst. Jede Änderung steht mit altem und neuem Wert im Änderungsprotokoll.

**„Fahrt nicht eingetragen“:** Die App hat eine Fahrt erkannt, konnte sie aber nicht eintragen, zum Beispiel weil das Auto schon als zurückgegeben eingetragen ist. Tippe auf die Mitteilung oder auf der Übersicht auf **Eintragen**. Datum, Uhrzeit und Kilometer sind schon ausgefüllt. Wähle das richtige Auto, ergänze die Orte und tippe auf **Speichern**.

**„Fahrt noch nicht gespeichert“:** Die Fahrt geht nicht verloren, die App versucht es von selbst weiter. Bleibt der Hinweis stehen, tippe darauf und melde den Fehler.

**Kategorie löschen:** Steht die Kategorie noch in einer Zeitregel oder bei einer Adresse, sagt die App dir das vorher und entfernt sie dort. Die Zeitregel und die Adresse bleiben.

### Einordnungsregeln

Die App fragt nacheinander drei Quellen. Die erste, die etwas weiß, gewinnt:

1. **Adresse:** Hat das Ziel (oder der Start) unter **Mehr → Adressen** eine Standard-Einordnung, gilt diese. Beispiel: Kunde Müller → beruflich, Kundenbesuch.
2. **Gleiche Strecke:** Bist du dieselbe Strecke schon einmal gefahren und hast sie bestätigt, übernimmt die App diese Einordnung, auch für den Rückweg.
3. **Zeitregel:** Nur wenn 1 und 2 nichts liefern, entscheiden Wochentag und Uhrzeit des Fahrtbeginns. Die Zeitregeln legst du unter **Mehr → Einordnungsregeln** an.

Beispiel für Zeitregeln: „Sa, So, ganzer Tag → privat“ und „Mo–Fr, 07:00–18:00 → beruflich“. Eine unbekannte Fahrt am Samstag wird dann als privat vorgeschlagen. Treffen mehrere Zeitregeln zu, gilt die oberste. Reicht ein Zeitfenster über Mitternacht, zählt der Wochentag des Fahrtbeginns. Eine Regel kannst du abschalten, ohne sie zu löschen; schon eingeordnete Fahrten ändern sich durch neue oder gelöschte Regeln nicht.

## 4. Fahrt von Hand

Hat das Auto keinen Beacon (Mietwagen, zweites Auto) oder hat die App eine Fahrt nicht erkannt:

- **Jetzt fahren:** Auf der Übersicht oben rechts in der blauen Leiste **▶ Start** antippen und mit **Fahrt starten** bestätigen. Die App zeichnet dann mit GPS auf. Beenden mit **■ Stopp** oder mit „Beenden“ in der Benachrichtigung. Eine von Hand gestartete Fahrt endet nie von selbst; steht das Auto 30 Minuten, erinnert die App.
- **Ohne die App zu öffnen:** mit dem Widget **RoadScript Fahrt** auf dem Startbildschirm oder der Kachel **Fahrt** in den Schnelleinstellungen (Anleitung unten).
- **Nachtragen:** Eine vergessene Fahrt trägst du im Reiter **Fahrten** mit **Fahrt erfassen** ein. Zeigt der Tachoabgleich fehlende Kilometer, bietet die App dort direkt „Fahrt nachtragen“ an.
- **„Fahrt schon eingetragen?“:** Steht für das Auto zur selben Zeit schon eine Fahrt im Fahrtenbuch, fragt die App nach. Ist es dieselbe Fahrt, speichere sie nicht noch einmal. Fahrten in der Zukunft nimmt die App nicht an.
- **Start und Ziel finden:** Tippe in das Feld **Startort** oder **Zielort** ein paar Buchstaben. Darunter erscheinen passende Adressen aus deinem Adressbuch (mit Ortssymbol) und Orte früherer Fahrten. Ein Tipp übernimmt sie. Ist nichts dabei, tippe auf **Online suchen**; dafür brauchst du Internet, und **Adressen über Google ermitteln** muss eingeschaltet sein (**Mehr → Einstellungen → Allgemein**). Am besten klappt es mit Straße und Ort, zum Beispiel „Hauptstraße 5 Heidelberg“. Geschäfte findet die Suche nicht immer. Sieh dann die Anschrift zum Beispiel in deiner Karten-App nach.
- **Auswahl über das Ortssymbol:** Ein Tipp auf das Symbol im Feld zeigt oben **Aktuelle Position** und darunter alle deine Adressen von A bis Z.
- **Auch in anderen Adressfeldern:** Legst du unter **Mehr → Adressen** eine neue Adresse an, zeigt die App beim Tippen, ob es sie schon gibt. Ein Tipp öffnet die vorhandene. Bei Wohn- und Firmenanschrift unter **Mehr → Angaben für Berichte** übernimmt ein Tipp die Anschrift.
- **Gefahrene Kilometer:** Bist du die Strecke schon einmal gefahren, auch in Gegenrichtung, trägt die App die Kilometer von selbst ein. Darunter steht, von welcher Fahrt sie stammen. Bei einem Umweg änderst du den Wert. Bei einer neuen Strecke trägst du die Kilometer selbst ein, zum Beispiel aus deiner Karten-App.

### Widget und Kachel

**Widget einrichten:** Auf dem Startbildschirm eine freie Stelle lange drücken, **Widgets** antippen, **RoadScript** suchen und **RoadScript Fahrt** auf den Startbildschirm ziehen. Es ist 3 Felder breit und lässt sich auf 2 Felder verkleinern.

**Kachel einrichten:** Die Schnelleinstellungen ganz herunterziehen, auf den Stift (Bearbeiten) tippen und die Kachel **Fahrt** mit dem RoadScript-Symbol in den oberen Bereich ziehen.

**So funktioniert es:**
- **Starten:** ein Tipp, die Fahrt beginnt sofort. Die App nimmt das Auto, zu dem der Beacon gehört, oder dein einziges Auto. Hast du mehrere Autos und ist kein Beacon zu sehen, öffnet sich die App, damit du eines auswählst.
- **Während der Fahrt** zeigt das Widget die Startzeit, die gefahrenen Kilometer und die Dauer, zum Beispiel „12,4 km · 23 min“.
- **Beenden:** zweimal tippen. Nach dem ersten Tipp steht 5 Sekunden lang „Wirklich beenden?“ da. So beendest du eine Fahrt nicht aus Versehen.
- **Rote Schrift** zeigt ein Problem, zum Beispiel „Standort nicht erlaubt“ oder „Erkennung aus“. Ein Tipp auf **Öffnen** oder auf das Symbol öffnet die App.
- Das Widget zeigt keine Orte und funktioniert auch, wenn die App-Sperre eingeschaltet ist.

## 5. Laden und Tanken unterwegs

Ob ein Stopp die Fahrt teilt, entscheidet die App nur über dein **Adressbuch**. Vom Auto oder aus dem Internet erfährt sie nicht, dass geladen oder getankt wird.

- **Gespeicherter Tank- oder Ladestopp** (Adresse mit dem Typ „Tank- oder Ladestopp“): Die Fahrt wird nur angehalten. Geht es innerhalb der Pause weiter (Laden Standard 90 Minuten, Tanken kürzer), bleibt es eine Fahrt mit Zwischenstopp „Laden“ oder „Tanken“.
- **Unbekannter Ort:** Nach 5 Minuten Stillstand endet die Fahrt, die Weiterfahrt ist eine neue Fahrt. Gehst du an einer unbekannten Tankstelle in den Shop, kann die Fahrt schon nach etwa 3 Minuten enden, weil das Handy den Beacon nicht mehr sieht. Kilometer und Orte stimmen trotzdem. Die Prüfliste fragt dann „Halt zum Tanken oder Laden?“. Hast du getankt oder geladen, führe beide Teile zusammen und speichere den Ort auf Wunsch als Tank- oder Ladestopp; danach kennt die App ihn. Warst du einkaufen, bei einem Termin oder zu Besuch, tippe „Nein, anderer Halt: getrennt lassen“. Dann bleiben es zwei Fahrten, und das ist richtig so.
- **Tipp:** Häufig genutzte Ladesäulen und Tankstellen gleich vor Ort unter **Mehr → Adressen** mit „Aktuelle Position“ speichern.

## 6. Tachoabgleich und Verteilen

GPS misst Strecken nie ganz genau. Deshalb gleichst du regelmäßig mit dem Tacho ab:

- Wenn die App erinnert, den Tachostand im **Kilometerabgleich** eintragen: auf der Übersicht den Kilometerstand antippen oder in der Fahrtenliste oben das Tacho-Symbol. Sie erinnert standardmäßig einmal pro Woche, das erste Mal schon 2 Tage nach der Einrichtung. Das Intervall stellst du unter **Mehr → Einstellungen** ein.
- Hast du mehrere Fahrzeuge, tippst du oben auf den Fahrzeugnamen mit dem kleinen Pfeil und wählst das Fahrzeug, dessen Tacho du abliest.
- Kleine Abweichungen bis 1 % (mindestens 2 km) sind normale Messabweichungen.
- **Verteilen** rechnet die Abweichung anteilig auf die erkannten Fahrten seit dem letzten Abgleich um. Die Kilometerkette schließt dann lückenlos an den Tacho an.
- Verteilen geht bis 3 % der Strecke dieser Fahrten, mindestens bis 1 km. Größere Abweichungen deuten auf eine fehlende oder doppelte Fahrt hin. Geht Verteilen gerade nicht, steht der Grund direkt unter der Auswahl.
- Am Monatsende schließt du den Monat unter **Mehr → Export** unter **Monate abschließen** ab. Danach lassen sich die Fahrten dieses Monats nicht mehr ändern, nur noch stornieren und neu erfassen.
- Lies den Tacho dafür am besten zwischen dem 25. und dem 7. des nächsten Monats ab. Hast du das verpasst, zählt der nächste Stand danach. Auf dem Abschlussbeleg steht dann, wann du abgelesen hast. Hast du das Auto zurückgegeben oder verkauft, zählt der Stand von diesem Tag.

## 7. Berichte und Export

Einen schnellen Überblick gibt **Mehr → Statistik**. Statistik und Export findest du unter **Mehr** im ersten Abschnitt **Statistik und Export**; tippe darauf, um ihn aufzuklappen. Hast du „Belege und Kosten“ freigeschaltet, wechselst du oben zwischen **Fahrten** und **Kosten**. Stellst du dort **Jahr** oder **Quartal** ein, zeigt ein Balken je Monat, wie viele Kilometer beruflich (blau), privat (orange) und noch nicht eingeordnet (grau) waren. Ein Tipp auf einen Monat zeigt diesen Monat.

Unter **Vergleich** steht, wie viel du im Zeitraum davor und im Vorjahr gefahren bist. Läuft der Monat noch, vergleicht die App nur bis zum gleichen Tag, also zum Beispiel 1. bis 26. Dezember mit 1. bis 26. November. Weiter unten kannst du die Fahrzeit, die längste Fahrt, die Kilometer je Wochentag und deine häufigsten Ziele aufklappen.

Unter **Mehr → Export** erstellst du PDF, Excel (XLSX) und CSV. Deine Belege exportierst du dort auch, siehe Kapitel „Belege und Kosten“. Das PDF ist zum Ausdrucken und Weitergeben, Excel zum Lesen und Rechnen. CSV ist reiner Text für andere Programme und zur Archivierung. Druckst du doch einmal aus Excel, passen alle Spalten auf eine Seitenbreite (A4 quer). Bei vielen Spalten ist die Schrift dann sehr klein. Wählbar sind Zeitraum und Fahrzeug, unter **Weitere Optionen** auch Fahrtenart, Kategorien, Fahrer und die Schalter. Name und Anschrift für das Deckblatt trägst du unter **Mehr → Angaben für Berichte** ein. Sätze und Pauschalen für die Kostenberechnung stehen unter **Mehr → Stammdaten → Pauschalen und Sätze**.

Der PDF-Bericht beginnt mit einem Deckblatt: Fahrzeug, Zeitraum, eine Zusammenfassung mit Kilometern und Beträgen je Art und die Tachoabgleiche. Danach folgen die Fahrten, nummeriert und nach Monaten mit Monatssumme. Am Ende steht das Änderungsprotokoll: Zu jeder Fahrt (gleiche Nr.) siehst du, wann was geändert wurde, mit dem Wert vorher und nachher. Den Vermerk „nachträglich geändert“ bekommt eine Fahrt nur, wenn eine schon eingetragene Angabe später anders lautet, etwa Ziel, Zweck oder Kilometer. Das erste Ausfüllen, Bestätigen oder Festschreiben zählt nicht, ebenso wenig alles, was du vor dem Bestätigen korrigierst. Verschiebt eine Korrektur die Kilometerstände der folgenden Fahrten, steht das in einer Zeile wie „Kilometerstand von 4 Fahrten (Nr. 2–5) um +2,0 km verschoben“. Ein Monatsabschluss ist ebenfalls eine Zeile. Hast du den Tacho für den letzten Monat erst danach abgelesen, etwa im Januar für den Dezember, steht dieser Tachoabgleich trotzdem im Bericht, mit dem Vermerk „schließt 12/2026 ab“. Wie eine Fahrt entstanden ist, steht in einer Zeile „Erfasst“: etwa „Fahrt · automatisch erkannt · Anschrift ergänzt · bestätigt 18.11.2026 12:10 (+ 2 Tage)“. Ein Storno, ein Tachoabgleich und das Verteilen seiner Differenz sind je eine Zeile. Abfahrt und Ankunft stehen in der Zeitzone der Fahrt. Jeden einzelnen Eintrag mit Prüfsumme findest du in der Protokolldatei (CSV) und im Excel-Blatt. Oben rechts steht auf jeder Seite das RoadScript-Logo. Der Bericht ist A4 hochkant. Fahren mehrere Personen das Auto, steht bei jeder Fahrt ein Kürzel; was es bedeutet, steht auf dem Deckblatt und über der Fahrtentabelle.

**Mehrere Fahrzeuge:** Hast du mehr als ein Fahrzeug, etwa nach einem Fahrzeugwechsel, bietet das Feld **Fahrzeug** auch **Alle Fahrzeuge**. Dann entsteht ein Bericht über alle Autos im Zeitraum. Das Deckblatt zeigt eine Tabelle der Fahrzeuge mit Gesamtsumme. Danach kommt jedes Fahrzeug mit seinen Fahrten und seiner eigenen Kilometerkette, die Nummern laufen durch. Fahrzeuge ohne Fahrt im Zeitraum fehlen. In Excel und CSV stehen die Fahrten Fahrzeug für Fahrzeug untereinander. Die **Statistiken** zeigen zuerst das Fahrzeug, das gerade gewählt ist. Die Auswahl **Alle** zeigt alle Fahrzeuge zusammen und zusätzlich die Kilometer je Fahrzeug.

**Fahrzeug wechseln:** Oben in der Übersicht, im Reiter Fahrten und im Kilometerabgleich steht das gewählte Fahrzeug. Bei mehreren Fahrzeugen tippst du auf den Namen mit dem kleinen Pfeil und wählst ein anderes. Die Wahl gilt dann überall in der App. Auf die automatische Erkennung hat sie keinen Einfluss: Welches Auto fährt, erkennt die App am Beacon.

**Aufstellung (nur Fahrten):** Ganz oben auf der Export-Seite wählst du, was entstehen soll. Standard ist **Fahrtenbuch (vollständig)**. Mit **Aufstellung (nur Fahrten)** bekommst du eine kurze Liste, etwa um einem Kunden Dienstfahrten abzurechnen. Je Fahrt stehen dort Datum, Uhrzeit, von wo nach wo, Reisezweck und Geschäftspartner, Kilometer und Betrag, darunter die Summe. Stornierte Fahrten, Korrekturen, Kilometerstände und das Änderungsprotokoll fehlen. Die Aufstellung gibt es als PDF und Excel. **Nur beruflich** ist vorgewählt, du kannst die Auswahl aber ändern. Die Aufstellung ist **kein Fahrtenbuch für das Finanzamt**, darum steht unten auf jeder Seite „Auszug aus dem Fahrtenbuch“. Für die Steuer gilt nur das vollständige Fahrtenbuch.

Den fertigen Bericht speicherst du in einem Ordner deiner Wahl oder gibst ihn über das Teilen-Menü weiter, zum Beispiel an deine Steuerberatung.

### Entfernung und Pauschalen

Unter **Mehr → Statistik** zeigt der Abschnitt „Für die Steuererklärung“ die Entfernungspauschale für Arbeitswege und die Familienheimfahrten (nur Deutschland). Die App rechnet dafür nicht mit den gefahrenen Kilometern, sondern mit der Entfernung, die du bei der Adresse einträgst. Arbeitswege zählen einmal je Arbeitstag, Familienheimfahrten einmal je Woche. Tippe auf das „i“, wenn du wissen willst, welche Tage oder Wochen gemeint sind.

- **Arbeitsweg, nur ein Weg eingetragen:** Fehlt an einem Tag der Hin- oder der Rückweg, zählt die halbe Pauschale. Hast du eine Fahrt vergessen, trage sie nach.
- **Familienheimfahrt:** Hin- und Rückfahrt zählen zusammen als eine Heimfahrt, auch wenn du erst am Montag oder im neuen Jahr zurückfährst. Sie zählt in dem Monat, in dem die Hinfahrt liegt.
- **Firmenwagen:** Für Familienheimfahrten mit dem Firmenwagen gibt es keine Pauschale. Deshalb steht dort kein Betrag.

**So trägst du die Entfernung ein:** Öffne unter **Mehr → Adressen** die Adresse und wähle den Typ **Erste Tätigkeitsstätte** oder **Familienwohnsitz**. Erst dann erscheint das Feld **Entfernung von der Wohnung**. Trage dort die einfache Strecke in vollen Kilometern ein, nicht Hin- und Rückweg.

**Welche Strecke zählt?** Die kürzeste Straßenverbindung. Eine längere kannst du nur ansetzen, wenn sie offensichtlich verkehrsgünstiger ist und du sie regelmäßig fährst. Beispiel: Du fährst meist 660 km und nur bei viel Verkehr eine andere Strecke mit 683 km. Dann trägst du 660 km ein. Im Fahrtenbuch stehen trotzdem bei jeder Fahrt die Kilometer, die du wirklich gefahren bist. Ändert sich die Strecke auf Dauer, nutze **Neue Entfernung ab …**.

**„… ohne eindeutige Adresse“:** Du hast mehrere Adressen mit verschiedenen Entfernungen, etwa nach einem Arbeitgeberwechsel, und die App weiß nicht, welche zur Fahrt gehört. Auch abgeschaltete Adressen zählen mit. Öffne die Fahrt, tippe auf **Fahrt bearbeiten** und dann auf das Ortssymbol im Feld **Startort** oder **Zielort**. Wähle dort die richtige Adresse aus; abgeschaltete stehen am Ende mit dem Zusatz „(deaktiviert)“. Den Namen nur einzutippen reicht nicht. Bei Fahrten aus abgeschlossenen Monaten geht das nicht mehr direkt, sondern nur über ein Storno.

**Ich arbeite nur im Homeoffice.** Das häusliche Arbeitszimmer ist nach Auffassung der Finanzverwaltung keine erste Tätigkeitsstätte. Hast du auch sonst keine, ordnest du Fahrten zum Arbeitgeber als **Beruflich** ein, nicht als **Wohnung ↔ Arbeit**. Schau vorher in deinen Arbeitsvertrag: Der Arbeitgeber kann dir trotzdem einen Standort zuordnen. Familienheimfahrten setzen eine doppelte Haushaltsführung voraus, also eine Zweitwohnung am Ort der ersten Tätigkeitsstätte. Sonst sind Fahrten zur Familie in der Regel privat.

**Ich bin selbständig.** Fahrten zu Kunden sind **Beruflich**. Für Fahrten zu deinem eigenen Büro oder Laden außerhalb der Wohnung nimmst du den Fahrttyp **Wohnung ↔ Arbeit** und legst den Ort als **Erste Tätigkeitsstätte** an. Bei einem Firmenwagen oder einem Auto im Betriebsvermögen gelten zusätzliche Regeln, die diese Auswertung nicht berücksichtigt.

Die Auswertung ist eine Hilfe für die Steuererklärung und ersetzt keine Steuerberatung. Kläre im Zweifel vorab, wie deine Fahrten einzuordnen sind.

## 8. Karte

- In der Fahrt siehst du die gefahrene Strecke auf einer kleinen Karte. Antippen öffnet sie groß, mit zwei Fingern zoomst du.
- Eine graue, gestrichelte Linie heißt „GPS-Lücke“: Dort hatte das Handy keinen guten GPS-Empfang, und die App verbindet die Punkte davor und danach mit einer geraden Linie. Wo das Handy beim Fahren am besten liegt, steht in Abschnitt 2.
- Das Kartensymbol im Reiter **Fahrten** zeigt alle Fahrten eines Monats: beruflich blau, privat orange, Arbeitsweg grün. Dunkelgraue Fahrten hast du noch nicht eingeordnet.
- Das Kartensymbol unter **Mehr → Adressen** zeigt deine Adressen mit ihrem Radius. Langes Drücken auf die Karte legt eine neue Adresse an.
- Der Kartenhintergrund kommt von OpenStreetMap und ist aus, bis du ihn einschaltest. Ohne ihn siehst du deine Strecken auf grauem Hintergrund. Einschalten: auf der großen Karte auf **Kartenhintergrund ist aus** tippen und **Einschalten** wählen, oder unter **Mehr → Einstellungen → Allgemein → Kartenhintergrund laden**. Ohne Netz siehst du Ausschnitte, die du schon einmal angesehen hast.

## 9. Datensicherung und Verschlüsselung

Alle Daten liegen nur auf deinem Handy. Geht es verloren, sind sie ohne Sicherung weg.

- **Automatische Sicherung:** **Mehr → Einstellungen → Datensicherung → Automatische Sicherung → Ordner wählen.** Am besten ein Ordner in Google Drive, in Dropbox oder auf einer SD-Karte. Die App sichert dann täglich und behält die letzten 14 Sicherungen (einstellbar). Gab es 7 Tage keine Sicherung oder schlägt sie fehl, meldet sie sich.
- **Von Hand sichern** legt jederzeit zusätzlich eine Sicherung an.
- **Cloud:** Getestet mit **Google Drive** und **Dropbox** auf Samsung-Handys mit Android 15. Du brauchst die App des Dienstes und ein Konto dort. In Google Drive lässt sich „Meine Ablage“ selbst nicht wählen; leg darin einen Ordner an, zum Beispiel „Fahrtenbuch“. **OneDrive** lässt kein Speichern aus anderen Apps zu; eine Sicherung aus OneDrive wiederherstellen geht.
- **Was du dabei weitergibst:** Liegt der Ordner in einer Cloud, lädt die App des Anbieters jede Sicherung auf seine Server. Damit gibst du deine Fahrten mit Orten, Namen und Kilometern und deine Belege an diesen Anbieter weiter, und es gelten seine Bedingungen. Das Hochladen macht die App des Anbieters, nicht das Fahrtenbuch. Schalte deshalb die Verschlüsselung ein: Dann kann der Anbieter den Inhalt nicht lesen.
- **Verschlüsseln:** Schalter **Sicherungen verschlüsseln**, Passwort zweimal eingeben. Die Dateien enden dann auf `.fbsich`. Ohne das Passwort lässt sich eine verschlüsselte Sicherung nicht wiederherstellen. Niemand kann es zurücksetzen.
- **Wiederherstellen:** **Mehr → Einstellungen → Datensicherung → Wiederherstellen** und die Datei (`.zip` oder `.fbsich`) wählen.

Vor jedem Update legt die App automatisch eine Sicherung an. Beim Update schließt sich die App kurz. Die Mitteilung **RoadScript ist aktualisiert** sagt dir, wann sie fertig ist.

## 10. Neues Fahrtenbuch beginnen

Hast du zuerst Probefahrten gemacht und willst jetzt richtig anfangen: **Mehr → Einstellungen → Datensicherung → Neues Fahrtenbuch beginnen**.

- Es entfernt alle Fahrten und Belege. Fahrzeuge, Fahrer, Kategorien, Adressen, feste Kosten, Einstellungen und Beacon bleiben.
- Das geht nur, solange noch kein Monat abgeschlossen ist.
- Vorher speichert die App eine Sicherung; aus ihr holst du die alten Daten jederzeit zurück.
- Danach den aktuellen Tachostand eintragen. Er ist der Startpunkt der Kilometerkette.

## 11. Fahrzeug wechseln oder abschließen

**Neues Auto, zum Beispiel beim Auto-Abo oder nach einem Kauf:** **Mehr → Fahrzeuge → Fahrzeug wechseln**. Der Assistent führt in vier Schritten durch:

1. **Altes Fahrzeug abschließen:** Datum und Uhrzeit der Rückgabe oder des Verkaufs, den Tachostand zu diesem Zeitpunkt und den Grund eintragen. Unter dem Feld zeigt die App den Stand, den sie laut Fahrtenbuch erwartet. Weicht dein Tachostand davon ab, kannst du die Differenz auf die Fahrten verteilen oder offen lassen; offene Differenzen erscheinen in der Prüfliste.
2. **Neues Fahrzeug anlegen:** Modus und Kilometersatz sind vom alten Fahrzeug übernommen und gelten ab dem Übernahmetag. Als Anfangsstand trägst du den Tachostand des neuen Autos bei der Übernahme ein.
3. **Beacon umziehen:** Der Beacon gehört danach zum neuen Fahrzeug. Nimm ihn aus dem alten Auto mit und lege ihn ins neue; neu koppeln musst du ihn nicht.
4. **Zusammenfassung prüfen und speichern.** Sie nennt auch eine Differenz beim Tachostand und ob sie verteilt wird oder offen bleibt. Erst jetzt speichert die App alles auf einmal und wählt das neue Fahrzeug aus.

**Auto verkaufen oder zurückgeben, ohne dass ein neues kommt:** Fahrzeug unter **Mehr → Fahrzeuge** öffnen und **Fahrzeug abschließen** wählen. Das geht nur, wenn ein anderes Fahrzeug in Benutzung bleibt. Ein gekoppelter Beacon wird dem anderen Fahrzeug zugeordnet.

**Auto löschen:** Das geht nur, solange es noch keine Fahrten hat und ein anderes Auto in Benutzung bleibt. Gehört ein Beacon dazu, ordne ihn zuerst unter **Mehr → Beacon** einem anderen Auto zu.

**Was danach gilt:**

- Für das alte Fahrzeug sind keine neuen Fahrten mehr möglich, auch keine erkannten. Fahrten, die du vor dem Abschluss vergessen hast, kannst du nachtragen, solange der Monat nicht abgeschlossen ist.
- Fahrten, Tachoabgleiche und Änderungsprotokoll bleiben vollständig erhalten. Abgeschlossene Fahrzeuge stehen unter **Mehr → Fahrzeuge → Frühere Fahrzeuge**; mit **Fahrten ansehen** zeigt die Fahrtenliste sie wieder an, und du kannst sie wie gewohnt exportieren, allein oder mit **Alle Fahrzeuge** zusammen mit dem neuen Auto (Abschnitt 7).
- Für das neue Fahrzeug sind keine Fahrten vor der Übernahme möglich.
- Hast du dich vertan, öffnest du das frühere Fahrzeug und wählst **Abschluss zurücknehmen**. Dafür brauchst du eine Begründung, und der Monat des Abschlusses darf noch nicht abgeschlossen sein. Der eingetragene Tachostand bleibt als normaler Kilometerabgleich stehen.
- Während einer laufenden Fahrt ist kein Wechsel möglich. Beende die Fahrt zuerst.

## 12. Handy wechseln oder verkaufen

**Neues Handy:** Auf dem alten Handy eine Sicherung anlegen (oder die letzte automatische Sicherung nehmen) und auf dem neuen Handy unter **Mehr → Einstellungen → Datensicherung → Wiederherstellen** einspielen. Liegt der Sicherungsordner in der Cloud, findest du die Datei dort direkt. Danach auf dem neuen Handy den Sicherungsordner neu wählen, gegebenenfalls die Verschlüsselung wieder einschalten und den Beacon unter **Mehr → Beacon** neu koppeln.

**Handy verkaufen oder weitergeben:**

1. Eine Sicherung anlegen und vom Handy wegkopieren, etwa auf den PC. Fahrtenbücher musst du aufbewahren, in Deutschland in der Regel 10 Jahre, in Österreich 7 Jahre.
2. Die App deinstallieren. Android löscht dabei alle Daten der App vollständig: Fahrten, Adressen, Einstellungen, Aufzeichnungen und die Beacon-Kopplung. Es gibt keine versteckte Kopie in der Google-Cloud.
3. Eigene Sicherungs- und Exportdateien löschen, die du selbst auf dem Handy abgelegt hast (zum Beispiel im Download-Ordner).
4. Das Handy auf Werkseinstellungen zurücksetzen.

## 13. Fehler melden

Fehlt eine Fahrt, ist sie geteilt, beginnt oder endet sie falsch, oder stürzt die App ab:

1. **Mehr → Fehler melden**
2. Zeitraum wählen, am besten so, dass die betroffene Fahrt drin ist, und kurz beschreiben, was passiert ist.
3. **Erstellen und senden** antippen. Hast du mehrere E-Mail-Programme, fragt die App „Mit welchem E-Mail-Programm senden?“. Dann öffnet sich eine fertige Mail an **support@roadscript.de**, der Bericht hängt als ZIP-Datei an. Prüfe die Mail und tippe auf Senden. Danach steht auf dem Bildschirm, wie es weitergeht; die Adresse lässt sich dort auch kopieren.

Hast du kein E-Mail-Programm auf dem Handy, nimm **Anders teilen** und schick den Bericht zum Beispiel per Messenger oder speichere ihn. Beide Knöpfe bleiben nach dem Erstellen stehen, falls du es noch einmal versuchen willst.

Am besten am selben Tag melden. Der Bericht enthält Gerät, App-Version, Einstellungen, das Protokoll der Erkennung und die Signalaufzeichnungen des Zeitraums. Das Fahrtenbuch selbst, Adressen, Namen und Kennzeichen sind nicht enthalten. Orte sind standardmäßig unkenntlich gemacht; Strecken und Geschwindigkeiten bleiben gleich, der Fehler lässt sich also trotzdem nachvollziehen.

**Auswertung mit KI erlauben:** Kreuzt du das Kästchen an, darf ich den Bericht mit einer KI auswerten (Claude von Anthropic). Damit finde ich Fehler meist schneller. Ohne Haken lese ich den Bericht nur selbst. Mehr dazu in der [Datenschutzerklärung](DATENSCHUTZ.md), Abschnitt 6.

## 14. Häufige Fragen

**Braucht die App Internet?** Nein. Nur drei Funktionen nutzen das Internet. Was davon erlaubt ist, bestimmst du unter **Mehr → Einstellungen → Allgemein**, Abschnitt **Was darf ins Internet?**:

- **Adressen über Google ermitteln** (anfangs aus): Die App trägt Straße und Ort von Start und Ziel selbst ein. Google bekommt dafür die Koordinaten. Ausgeschaltet erkennt die App nur Orte aus deinem Adressbuch; sonst stehen Koordinaten da, und du trägst die Adresse selbst ein.
- **Kartenhintergrund laden** (anfangs aus): OpenStreetMap sieht deine IP-Adresse und den Kartenausschnitt, nicht deine Fahrten.
- **Nach Updates suchen** (anfangs an): Die App fragt einmal am Tag bei GitHub nach einer neuen Version.

**Nach einem Update stehen plötzlich Koordinaten statt Adressen da, oder die Karte ist grau. Warum?** Seit dieser Version sind beide Funktionen aus, bis du sie erlaubst. Die App fragt dich einmal danach. Schalte sie unter **Mehr → Einstellungen → Allgemein** ein, dann ergänzt die App fehlende Adressen bei Fahrten, die du noch prüfen musst.

**Kann ich die App sperren?** Ja. Schalte unter **Mehr → Einstellungen → Allgemein → App-Sperre** den Schalter **Mit Fingerabdruck oder PIN sichern** ein. Dann fragt die App beim Öffnen und nach 1 Minute im Hintergrund nach Fingerabdruck, Gesicht oder der PIN deines Handys. Dafür braucht dein Handy eine Displaysperre. Die Fahrterkennung und die Knöpfe in den Mitteilungen funktionieren auch ohne Entsperren. Exportierte Dateien und Sicherungen schützt die Sperre nicht; für Sicherungen gibt es die Verschlüsselung (Abschnitt 9).

**Kostet die App Akku?** Wenig. Zwischen den Fahrten wartet sie, bis Android den Beacon meldet. GPS läuft nur während einer Fahrt.

**Warum kann ich eine Fahrt nicht löschen?** Ein ordnungsgemäßes Fahrtenbuch darf keine Einträge verlieren. Falsche Fahrten stornierst du; sie bleiben sichtbar markiert und zählen nicht mit.

**Die Kilometer weichen vom Tacho ab.** Das ist normal, GPS misst etwas anders als der Tacho. Trag regelmäßig den Tachostand ein und nutze **Verteilen** (Abschnitt 6).

**Was heißt „Beginn unsicher“?** Die App hat die Fahrt vermutlich zu spät bemerkt, der Anfang fehlt dann. Öffne die Fahrt und prüfe Abfahrt, Startort und Kilometer.

**Eine Fahrt fehlt.** Steht auf der Übersicht „Eine Fahrt ist noch nicht gespeichert“, ist sie nicht verloren: Die App versucht es weiter. Steht dort „Fahrt nicht eingetragen“, tippe auf **Eintragen** und wähle das richtige Auto. Sonst: Sieh im Statusbalken nach, ob die Erkennung grün ist. Trag die Fahrt nach (Abschnitt 4) und melde den Fehler am selben Tag (Abschnitt 13).

**Ich fahre einen Mietwagen.** Starte die Fahrt von Hand (Abschnitt 4) und leg das Auto unter **Mehr → Fahrzeuge** an. Tauschst du das Auto regelmäßig, etwa im Auto-Abo, nutze **Fahrzeug wechseln** (Abschnitt 11).

**Erkennt das Finanzamt das Fahrtenbuch an?** Ob das Finanzamt ein Fahrtenbuch anerkennt, entscheidet es im Einzelfall. Kläre das bitte vorab mit deiner Steuerberatung. Die App ersetzt keine Steuerberatung, und wir können keine Anerkennung zusagen. Die App hilft dir, ein Fahrtenbuch lückenlos und nachvollziehbar zu führen.

## 15. Belege und Kosten

Unten im Menü unter **Belege** sammelst du die Belege rund ums Auto. Was das Auto kostet, zeigt **Mehr → Statistik → Kosten**. Brauchst du das nicht, schalte es unter **Mehr → Einstellungen → Allgemein → Belege und Kosten** ab. Gespeicherte Belege bleiben erhalten.

**Freischalten:** Für diesen Bereich brauchst du einen persönlichen Code. Ohne Code fehlt **Belege** im Menü.

1. Öffne **Mehr → Einstellungen → Allgemein**.
2. Gehe zu **Belege und Kosten freischalten** und tippe auf **Code eingeben**.
3. Gib den Code ein. Groß- und Kleinschreibung und Striche sind egal.
4. Tippe auf **Freischalten**. Unten im Menü erscheint **Belege**.

Die App prüft den Code auf deinem Handy, ohne Internet. Er gilt dauerhaft und steckt in deiner Datensicherung. Auf einem neuen Handy ist der Bereich nach dem Zurückspielen wieder frei.

Hast du schon vor Version 0.27.0 Belege oder feste Kosten eingetragen? Die kannst du auch ohne Code ansehen, ändern, stornieren und exportieren.

**Beleg erfassen:**

1. Tippe auf **Beleg erfassen**.
2. Tippe auf **Foto** und fotografiere den Beleg. Hast du ihn schon als Bild oder PDF auf dem Handy, tippe auf **Datei**. Ohne Foto geht es auch.
3. Bei einem Foto zeigt die App einen Rahmen um den Beleg. Passt er, tippe auf **Zuschneiden**. Sonst zieh vorher die Ecken mit dem Finger zurecht. Willst du nichts abschneiden, tippe auf **Ganzes Foto behalten**.
4. Die App liest den Beleg und füllt aus, was sie sicher erkennt. Prüfe **Betrag**, **Art** und **Datum** und ergänze, was fehlt.
5. Tippe auf **Speichern**.

**Wie gut klappt das Auslesen?** Bei PDF-Rechnungen meist gut, bei Fotos hängt es vom Bild ab. Lege den Beleg flach auf einen dunklen Tisch, sorge für gutes Licht und fotografiere von oben, so nah wie möglich. Auf dunklem Untergrund findet die App auch den Rahmen am besten. Nach dem Zuschneiden liest sie schräge Fotos deutlich besser. Ist sich die App nicht sicher, lässt sie das Feld leer. Was du selbst eingetragen hast, ändert sie nicht. Auf manchen Handys mit Android 13 oder 14 kann die App PDF nicht lesen; dann trägst du die Werte selbst ein.

**Tanken, AdBlue und Cola auf einem Beleg:** Die App fragt, was zählen soll: **Nur Kraftstoff** oder **Ganzer Beleg**. Den Rest kannst du als eigenen Beleg eintragen, zum Beispiel AdBlue unter **Sonstiges**. Kann die App die Beträge nicht sicher lesen, bleibt das Feld leer und du trägst den Betrag selbst ein.

**„Diese Datei gehört schon zu einem Beleg“:** Du hast dieselbe Datei schon einmal erfasst. Schau in der Liste nach, sonst zählen die Kosten doppelt.

**Laden oder Tanken fehlt in der Auswahl?** Die App zeigt nur, was zum Antrieb deines Autos passt: beim Elektroauto Laden, beim Verbrenner Tanken, beim Plug-in-Hybrid beides. Einen Mietwagen legst du als eigenes Fahrzeug an. Liest die App einen Tankbeleg, obwohl ein Elektroauto gewählt ist, weist sie dich darauf hin. Wähle dann das richtige Fahrzeug, die Liter kommen danach von selbst dazu.

Unter **Weitere Angaben** kannst du eine Notiz und beim Tanken die Liter oder beim Laden die Kilowattstunden (kWh) eintragen.

**Parken oder Maut zu einer Fahrt:** Öffne die Fahrt und tippe dort auf **Beleg erfassen**. Datum und Fahrzeug sind schon ausgefüllt.

**Monatliche Laderechnung:** Wähle die Rechnung über **Datei** aus. Rechnungen von EnBW füllt die App ganz aus, bei anderen Anbietern sucht sie Betrag, Datum und Kilowattstunden. Fehlt der Zeitraum, wähle die Art **Laden** und schalte unter **Weitere Angaben** den Schalter **Rechnung für einen Zeitraum** ein. Trage ein, für welche Tage die Rechnung gilt. Die Kosten zählen am letzten dieser Tage. So landet die Rechnung für November im November, auch wenn sie erst im Dezember kommt.

**Leasing, Versicherung, Steuer:** Tippe auf **Feste Kosten** und dann auf **Feste Kosten eintragen**. Du trägst sie einmal ein, die App zählt sie zu jedem Termin mit. Ändert sich der Betrag, trage beim alten Eintrag ein Ende ein und lege einen neuen an.

**Auswertung:** Tippe auf **Kosten auswerten** oder öffne **Mehr → Statistik → Kosten**. Oben wählst du den Zeitraum. Du siehst die Summe, den Vergleich mit früher, wofür das Geld ausgegeben wurde, die Kosten je Monat und je Kilometer. Bei Laden und Tanken stehen dort auch der Preis je kWh oder Liter und der Verbrauch je 100 km. Dafür muss auf jedem Beleg die Menge eingetragen sein. Genau werden die Zahlen erst, wenn alle Fahrten und Belege des Zeitraums eingetragen sind. Die App teilt die Kosten außerdem nach Kilometern in einen beruflichen und einen übrigen Anteil. Das ist nur eine Orientierung.

**Zählt das zu den Fahrtkosten dazu?** Nein, die App hält beides getrennt. Der Kilometersatz soll gewöhnliche Autokosten wie Strom, Benzin und Versicherung in der Regel schon abdecken. Was du zusätzlich ansetzen kannst, klärst du am besten mit einer Steuerberatung.

**Weitergeben:** Tippe auf der Seite **Belege** auf **Belege exportieren**. Oder öffne **Mehr → Export** und wähle bei **Was exportieren?** den Eintrag **Belege und Kosten**. Die Liste gibt es als PDF und Excel. Sie zeigt alle Ausgaben nach Art, zum Beispiel Parken oder Tanken. Bei jeder Ausgabe steht, zu welcher Fahrt sie gehört und ob ein Beleg gespeichert ist. Im PDF stehen dazu Zwischensummen, in Excel stehen die Summen im zweiten Blatt. Unter **Weitere Optionen** kannst du einzelne Arten auswählen, etwa nur Parken. Oben stehen dein Name und deine Firma, wenn du sie unter **Angaben für Berichte** eingetragen hast. Die Liste kannst du auch einem Kunden geben: Wie viel beruflich war und wie viel dein Auto verbraucht, steht nur in der App.

**Belegbilder weitergeben:** **ZIP mit Belegbildern** enthält beide Listen und alle Fotos und PDF der Belege. Die Nummer in der Liste steht vorn im Namen des Belegbilds. Auf den Bildern können persönliche Angaben stehen, etwa Teile deiner Kartennummer.

**Speicherplatz sparen:** Die Zeile **Belegdateien** zeigt, wie viel Platz Fotos und PDF in der App brauchen. Du kannst sie in eine ZIP-Datei auslagern:

1. Wähle oben den Zeitraum, zum Beispiel einen Monat, und bei mehreren Autos das Fahrzeug.
2. Tippe auf die Zeile **Belegdateien** und dann auf **Belegdateien auslagern**.
3. Tippe auf **Speicherort wählen** und speichere die ZIP-Datei.
4. Die App prüft, ob alles richtig in der ZIP-Datei liegt. Tippe dann auf **Entfernen**.

Betrag, Datum und Auswertung bleiben in der App. Am Beleg steht, in welcher ZIP-Datei das Foto liegt. Bewahre diese Datei gut auf, am besten zusätzlich auf dem Computer: Geht sie verloren, sind die Fotos weg. Neue Datensicherungen enthalten ausgelagerte Fotos nicht mehr. Die ZIP-Datei ist nicht verschlüsselt.

**Ausgelagerte Fotos zurückholen:** Tippe auf die Zeile **Belegdateien**, dann auf **Aus ZIP-Datei zurückholen**, und wähle die ZIP-Datei aus.

**Falsch eingetragen?** Tippe auf den Beleg und ändere ihn, oder tippe auf **Stornieren** und gib einen Grund an. Stornierte Belege zählen nicht mehr mit. Du siehst sie, wenn du unter der Liste **Stornierte zeigen** einschaltest.

**Wo liegen die Fotos?** Nur in der App. Auch das Auslesen passiert auf deinem Handy, die App schickt nichts davon ins Internet. Wählst du ein Bild aus der Galerie, bleibt es dort zusätzlich liegen. Die Datensicherung enthält die Belege, außer du hast sie ausgelagert. Liegt dein Sicherungsordner in einer Cloud, schalte die Verschlüsselung ein (Abschnitt 9).

Hebe wichtige Belege trotzdem im Original auf. Ob ein Foto reicht, sagt dir deine Steuerberatung.
