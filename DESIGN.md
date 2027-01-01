# Design-Regeln „Die Liste“

Ausgewählt von Ahmad am 01.01.2027 (Richtung B). Alle Werte stehen als CSS-Variablen in `index.html` unter `:root`.

## Grundsatz

Jede Seite ist eine Liste oder eine Frage. Gelb zeigt den einen nächsten Schritt. Kommt etwas dazu, fällt etwas anderes weg oder es wird eine weitere Zeile.

- Start: oben gelb das Fach, mit dem es weitergeht, darunter die übrigen Fächer.
- Fach: Kapitel als Liste zum Aufklappen, unten fest der Knopf zu den Fragen.
- Quiz: nur Frage, Antworten, „Prüfen“. Am Handy ist das Menü ausgeblendet, zurück geht es mit „Beenden“.
- Menü: Start, Videos, Üben, Prüfung, Konto. Nur Wörter, keine Icons.
- Keine Karten für Listen, keine Kacheln, Kreise, Schatten oder Verläufe.

## Farben

| Variable | Wert | Wofür |
|---|---|---|
| `--bg`, `--ink` | `#FFF`, `#000` | Seite und Schrift |
| `--mute` | `#555` | Nebentext, Nummern |
| `--yel`, `--yel-hi` | `#FFC81E`, `#FFB800` | aktives Menü, gewählte Sprache, nächstes Fach, Hauptknopf; Maus darüber |
| `--raised` | `#FFF0B8` | gewählte Antwort |
| `--line` | `#CFCFCF` | Trennlinien |
| `--edge` | `#767676` | Rand von Feldern und Nebenknöpfen |
| `--green`, `--red` mit `-bg` | | richtig, falsch, immer mit Wort oder Zeichen |

Gelb ist auf Weiß nie Schrift oder Rand, dafür ist der Kontrast zu klein. Auf Gelb steht immer Schwarz.

## Schrift und Maße

Source Sans 3 für Deutsch und Türkisch, IBM Plex Sans Arabic für Arabisch. Größen `--fs-s` bis `--fs-xl`: 16, 19, 22, 30 px. Text höchstens 680 px breit, Klickflächen mindestens 44 px, Ecken 4 px. Ab 1000 px steht das Menü links.

## Sprachen

Neue Texte mit `tx('…')` ausgeben und in `ui.js` auf Arabisch und Türkisch eintragen. Auf Start und bei den Videos stehen die Fachnamen in der gewählten Sprache, im Fach selbst deutsch mit Übersetzung. Prüfungsfragen, Rechtstexte und Preise bleiben Deutsch. Seitenangaben mit `margin-inline` usw., damit Arabisch richtig gespiegelt ist.

## Vor jedem Pull Request

320, 390, 768, 1024 und 1440 px in DE, AR und TR ansehen, dann `VERSION` in `sw.js` erhöhen. Designänderungen erst als Bild zeigen.
