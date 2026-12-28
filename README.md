# kreuzwortraetsel_screenreader

Deutschsprachige Kreuzworträtsel ohne visuelles Gitter. Zehn Rätsel mit 112 Fragen in fünf Schwierigkeitsstufen. Die Auswahl erfolgt über Links, gemeinsame Buchstaben werden beim Tippen synchronisiert. Die Antworten bleiben ausschließlich im lokalen Browserspeicher.

## Bedienung

- Tab wechselt zur nächsten Frage oder zum nächsten Bedienelement.
- Ein Antwortfeld enthält das ganze Wort. Unterstriche sind freie Stellen. Umlaute werden als AE, OE, UE, ß als SS erfasst.
- Prüfen nennt die richtigen, falschen und offenen Fragen. Die Rückmeldung ist als Live-Status und an den einzelnen Eingabefeldern verfügbar.
- Die Rätsel sind direkt über `?raetsel=ID#fragen` verlinkbar.

## Barrierefreiheit

Die Seite orientiert sich an WCAG 2.2 AAA: semantisches HTML, aussagekräftige Links und Feldbeschriftungen, sichtbarer Tastaturfokus, kontrastreiche helle und dunkle Darstellung, mindestens 44 CSS-Pixel große Bedienelemente, keine Zeitlimits und keine Pflicht zur Mausbenutzung. Eine vollständige AAA-Konformitätsprüfung einschließlich Tests mit verschiedenen Screenreadern steht aus.

## Bereitstellung

Die Website ist eine eigenständige `index.html` ohne externe Abhängigkeiten oder Build-Schritt. Für GitHub Pages im Repository unter Settings → Pages die Quelle „Deploy from a branch“ und `main` / `/(root)` auswählen.

Die Rätseldaten stehen im JavaScript-Array `puzzles`. Bestehende Rätsel-IDs bitte stabil halten, damit gespeicherte Spielstände erhalten bleiben.
