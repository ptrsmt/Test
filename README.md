# Rechentest

Eine kleine Webseite zum Üben von Kopfrechnen. Sie stellt zufällige Aufgaben mit Plus, Minus, Mal und Geteilt, die du über ein Ziffernfeld beantwortest. Die Seite ist im Stil einer modernen Android-App (Material You) gestaltet.

- **Richtige Antwort:** Herzen steigen auf.
- **Falsche Antwort:** Ein kleiner Teufel erscheint, und das richtige Ergebnis wird angezeigt.

## Starten

Die Seite besteht aus einer einzigen Datei, `index.html`. Du brauchst weder Installation noch Server: Öffne die Datei einfach im Browser, zum Beispiel per Doppelklick.

Die Schrift *Roboto Flex* wird von Google Fonts geladen. Ohne Internetverbindung nimmt die Seite eine Systemschrift, funktioniert aber trotzdem.

## Bedienung

- **Rechenarten wählen:** Die Chips `+ − × ÷` oben schalten die Rechenarten ein oder aus. Mindestens eine Rechenart bleibt immer aktiv.
- **Ergebnis eingeben:** Tippe auf das Ziffernfeld oder benutze die Tastatur. Mit den Ziffern gibst du die Zahl ein, mit der Rücktaste löschst du, und mit Enter prüfst du.
- **Nächste Aufgabe:** Sie erscheint nach der Antwort automatisch.
- **Design wählen:** Über den Button ganz rechts oben wählst du „System“, „Hell“ oder „Dunkel“. „System“ folgt der Einstellung deines Geräts.
- **Statistik:** Unten siehst du, wie viele Antworten richtig und falsch waren und wie lang deine aktuelle Serie ist. Mit „Neu starten“ setzt du alles auf null.

Die Statistik, die gewählten Rechenarten und das Design bleiben im Browser gespeichert (`localStorage`). Sie gelten also nur für diesen Browser auf diesem Gerät.

## Zahlenbereich

Die Zahlen in den Aufgaben liegen bei Plus, Minus und Geteilt zwischen 9 und 99, bei Mal zwischen 0 und 99.

| Rechenart | Regel |
|-----------|-------|
| Plus | Auch die Summe ist höchstens 99. |
| Minus | Das Ergebnis ist mindestens 0. |
| Mal | Ein Faktor liegt zwischen 0 und 99, das Ergebnis darf nicht größer als 99 sein. |
| Geteilt | Die Rechnung geht immer ohne Rest auf. |

## Technik

- Reines HTML, CSS und JavaScript, ohne Frameworks und ohne Build-Schritt.
- Herzen und Teufel sind als SVG direkt in die Seite eingebaut.
- Die Seite passt sich an Handy und Desktop an und hat einen hellen und einen dunklen Modus. Ohne Auswahl folgt sie der Systemeinstellung.
- Wer in den Systemeinstellungen reduzierte Bewegung eingestellt hat, sieht keine Animationen.

## Lizenz

Veröffentlicht unter der [MIT-Lizenz](LICENSE).
