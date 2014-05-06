Die offizielle AOK Blade Night Applikation ist eine Neuheit der Saison 2013. Sie ist derzeit nur für Android verfügbar. Eine Version für iPhone ist zwar auch vorgesehen aber noch nicht konkret geplant.

# Feedback und Kontakt

Wenn die App Dir gefällt, freuen wir uns auf Deine positive Bewertung auf dem Play Store!

Falls Du der App nicht die beste Bewertung ("5") geben willst, informiere uns, wie wir die App verbessern können, oder über mögliche Schwierigkeiten.  Schreib dafür einfach an: app@aok-bladenight.de

# Funktionen

Die App bietet allen Blade Night Teilnehmern folgende Funktionen an:
* Übersicht über kommende und vergangene Termine
* Anzeige der Strecken auf der Karte
* Live Anzeige des Zuges während der Blade Night
* Live Anzeige der eigenen Position auf der Strecke und innerhalb des Zuges
* Freunde hinzufügen und Live verfolgen

Die App wird ehrenamtlich von Benjamin Uekermann und Olivier Croquette für Greencity, den Veranstalter der Blade Night, entwickelt. Greencity ist der Betreiber der Applikation.

# Installation

Die Applikation heißt "AOK Blade Night" und kann aus dem [Google Play Store](https://play.google.com/store/apps/details?id=de.greencity.bladenightapp.android) herunterladen werden.

# Hauptseite
Auf der Hauptseite wird beim Start der App der nächste Termin angezeigt.

![Next event](https://github.com/bladenight/global/raw/master/screenshots/selection-next-event.png)

Die erste Taste ermöglicht es, die Strecke auf der Karte anzuschauen, bzw. die Blade Night zu beobachten.

Die zweite wird kurz vor dem Start aktiv, und ermöglicht es, teilzunehmen. In diesem Fall werden die Koordinaten des Handys anonymisiert an den Server geschickt, der sie für die Lokalisierung des Zuges bewertet, und gegebenenfalls an die Freunde weiterleitet (s. unten).

Die dritte Taste wird in der Zukunft den Zugriff zu Statistiken ermöglichen.

Die Navigation zwischen den Terminen erfolgt durch wischen oder klicken auf den Pfeilen.

![Future event](https://github.com/bladenight/global/raw/master/screenshots/selection-future-event.png)

Das erste Mal, wenn eine Karte angezeigt wird, wird das Kartenmaterial heruntergeladen.

![Map download](https://github.com/bladenight/global/raw/master/screenshots/map-download.png)

Dann erscheint die Strecke auf der Karte:

![Map route](https://github.com/bladenight/global/raw/master/screenshots/map-route.png)

Während der Blade Night sieht die Anzeige dann so aus. 

![Map route](https://github.com/bladenight/global/raw/master/screenshots/map-live.png)

Der Balken oben gibt eine Übersicht über die Position des Zuges (dunkelgrün) auf der Strecke (hell grün).
Die Punkte auf der Karte und die Striche auf dem Balken stellen Freunde dar.

Freunde können auf der Freunde Seite bearbeitet werden:

![Friends overview](https://github.com/bladenight/global/raw/master/screenshots/friends-overview.png)

Freunde können mit dem "+" Taste hinzugefügt werden. Die Applikation verwendet dafür keine Benutzernamen, Passwörter oder ähnliches, sondern einen Code.

**Wichtig**: Die Namen der Freunde können beliebig ausgewählt und geändert werden, denn sie bleiben lokal auf dem Handy gespeichert. Die Identifizierung der Freunde erfolgt ausschließlich über den Code.

Wenn Andi als Blade Night Freundin Esther hinzufügen will, sehen die Schritte so aus:
* Andi klickt auf "+"
* Andi klickt auf "Freund einladen"
* Andi gibt "Esther" als Freundnamen ein (oder auch "Schatzi", "Esti"... Aus Sicht der App macht es keinen Unterschied)
* Ein Code wird angezeigt, zum Beispiel 123456
* Andi gibt den Code an Esther weiter (zum Beispiel mündlich)
* Esther klickt auf "+"
* Esther klick auf "Freund bestätigen"
* Esther gibt "Andi" als Freundnamen ein (oder auch "Schatzi", "Andreas"... Aus Sicht der App macht es keinen Unterschied)
* Esther gibt den Code ein
* Fertig !
Ab dem Zeitpunkt können sich Esther und Andi gegenseitig in der App sehen.

Achtung: die Codes fallen nach einem Tag aus. In dem Beispiel muss also Esther den Code innerhalb von einem Tag verwenden.

Unabhängig von den echten Terminen kann jederzeit jeder Freund das Tracking aktivieren mit dem "Abspielen" Dreckeck in dem Menü, oder der Inline Skater Taste auf der Hauptseite. Wenn das Tracking läuft können alle Freunde die eigene Position auf der Karte sehen (siehe Abschnitt "Tracking")

Später wird die App auch in der Lage sein, den Code komfortabler zu verschicken (per SMS...).

Die Eigenschaften der eigenen Freunde können beim klicken auf der entsprechende Zeile angepasst werden:

![Friends edit](https://github.com/bladenight/global/raw/master/screenshots/friends-edit.png)

Freunde können bei einem langen Drucken auf deren Namen entfernt werden. Wenn Esther Andi entfernt, bekommt dann Esther den Status "obsolet" bei Andi. Andi bekommt dann keine Informationen mehr über Esther, und kann sie auch entfernen.

# Tracking

Es ist wichtig, dass das "Tracking" der App läuft, wenn Du auf der Blade Night im Zug mitfährst. Nur dann wirst Du als Teilnehmer berücksichtig, und die App braucht so viele Teilnehmer wie möglich, um die Position des Zuges zuverlässig zu berechnen. Darüber hinaus wird Deine Position erst bei Deinen Freunden angezeigt, wenn das Tracking läuft.

Um das Tracking zu starten:
* klicke auf dem Inline Skater Symbol auf der Hauptseite. Diese Taste wird 30 Minuten vor dem Start aktiv
* alternativ kannst Du auch auf das Abspiel-Dreieck oben klicken

![Next event](https://github.com/bladenight/global/raw/master/screenshots/selection-next-event.png)

Wenn das Tracking läuft passiert folgendes:
* Deine Position wird für die Berechnung des Zuges berücksichtigt
* Deine Position wird an Deine Freunde weitergeleitet
* In dem globalen Status des Handys erscheint das Logo der Blade Night, mit dem Hinweis "Tracking läuft"

Um das Tracking zu stoppen braucht Du nur auf das "Stop" Rechteck oben klicken.

# Freunde Live sehen

Während der Blade Night, und wenn das Tracking läuft, werden die Live Daten der Freunde angezeigt:

![Friends overview](https://github.com/bladenight/global/raw/master/screenshots/friends-live.png)

Daraus weiss ich dass:
* ich bei ca. 4670m bin, 755m entfernt vom Zugkopf
* Klaus 72m vor mir ist
* Ulrike ca. 1280m hinter mir ist

Wenn ich jetzt anhalten würde, würde Ulrike ca. 31 Sekunden brauchen, um mich zu überholen, und das Zugende würde nach ca. 1 Minute und 22 Sekunden vorbeifahren.

Eva, Christoph und Evelyn sind gar nicht auf der Route.

# GPS (Positionierung)

Viele Funktionen erfordern die eigene Position, und zwar mit einer guten Genauigkeit. Dafür ist es  wichtig das GPS des Handys einzuschalten, und darauf zu achten, dass das Handy einen "Fix" hat. Um sich mit dem GPS System zu lokalisieren muss das Handy Signale von mehreren Satelliten empfangen. Während das Handy nach Satelliten sucht, blinkt das GPS Symbol in der Status Leiste. Hier ist ein Beispiel (Samsung Galaxy W):

![GPS, no fix](https://github.com/bladenight/global/raw/master/screenshots/gps.gif)

Wenn das Handy einen "Fix" hat, und damit die eigene Position genau ermitteln kann, leuchtet das Symbol:

![GPS, with fix](https://github.com/bladenight/global/raw/master/screenshots/gps.png)

# Probleme und Lösungen

## Keine Termine werden angezeigt, der Startbildschirm bleibt schwarz

Es liegt sehr wahrscheinlich daran, daß der Blade Night Server nicht erreichbar ist. In diesem Fall sollte die Netzwerkkonfiguration geprüft werden. Ein Wechsel zu einem (anderen) WLAN Hotspots oder dem 2G/3G Netzwerk kann auch helfen. Wenn das Problem besteht, schick uns einfach eine Email an app@aok-bladenight.de mit dem Namen des Mobilfunkanbieters.

![Netzwerkproblem](https://github.com/bladenight/global/raw/master/screenshots/netzwerk-problem.png)

# Datenschutz und Privatsphäre

Der Schutz Deiner Privatspäre ist uns sehr wichtig. Aus diesem Grund verlassen **keine** persönliche Daten Dein Handy. Telefonnummer, Namen, Email Adressen... werden von der App weder gelesen, gesendet noch gesammelt.

Um trotzdem die Funktionalitäten zu gewährleisten, werden die folgenden Daten erfasst und übertragen:
* eine zufällige Kennung, die bei der App Installation generiert wird. Sie ermöglicht den Zug zu berechnen und Freunde zu verwalten. Diese Kennung basiert **nicht** auf persönlichen Daten, wie Telefonnummer, Handykennung oder sonstiges. Sie ermöglicht deshalb nicht, den Benutzer zu identifizieren. Bei der Deinstallation der App wird diese Kennung unwiderruflich gelöscht.
* die Zuordnung zwichen Kennungen, um die Freunde Funktion zu ermöglichen

Fragen und Antworten zu diesem Thema:

## Wer kann sehen, wo ich mich befinde, und wann ?

Jemand kann Deine Position sehen, falls:
* Ihr "Freunde" seid
* Dein Tracking läuft (sieh Kapitel "Tracking")

Freunde kannst Du jederzeit löschen (siehe oben). Dann kann keiner den anderen auf der Karte mehr sehen.

## Welche Daten werden über mich gesammelt ?

Auf dem Server werden folgende Daten gespeichert:
* Beziehungen zwischen Benutzern (Freunde Funktion). Namen der Freunde werden **nicht** an den Server übertragen, sondern sind ausschliesslich auf dem eigenen Handy gespeichert. Der Administrator kann also nur sehen, dass "Benutzer 4548940" und "Benutzer 99450477" Freunde sind, hat allerdings keine Hinweise, wer diese Personen sind.
* Protokol der Positionen der Teilnehmer, um daraus Statistiken zu generieren. Allerdings wird nur die anonyme Kennung dafür verwendet. Es ist also technisch nicht möglich, einen Teilnehmer persönlich zu identifizieren. Der Administrator kann zwar das Bewegungsprofil vom "Benutzer 99450477" einsehen, wenn diese Person die App am laufen hatte, er hat allerdings keine Hinweise, wer diese Person ist.
