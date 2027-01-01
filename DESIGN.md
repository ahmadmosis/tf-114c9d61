# Design-Regeln „Navy Gold“

Alle Werte stehen als CSS-Variablen in `index.html` unter `:root`. Neue Stile benutzen diese Variablen, keine eigenen Farben oder Größen.

## Farben

| Variable | Wert | Wofür |
|---|---|---|
| `--bg` | `#0A1428` | Seite, Eingabefelder |
| `--surface` | `#12213F` | Karten, Antworten, Menüs |
| `--raised` | `#1A2D52` | ausgewählt, Maus darüber |
| `--line` | `#2A3F6B` | Trennlinien, Balken-Hintergrund (nur Deko) |
| `--edge` | `#6680B8` | Rand von allem, was man anklicken oder ausfüllen kann (mindestens 3:1) |
| `--ink` / `--mute` | `#F3F5FA` / `#A9B5CF` | Text / Nebentext |
| `--gold`, `--gold-hi`, `--on-gold` | `#F2B630`, `#FFC94F`, `#1A1405` | goldene Flächen, Maus darüber, Text darauf |
| `--side` | `#0D1A33` | Kopfzeile und Seitenmenü am Computer |
| `--green`, `--green-bg` | `#2BD46B`, `#0F3A2A` | richtig, Fortschritt |
| `--red`, `--red-bg` | `#FF7B7B`, `#3A1A24` | falsch, Fehler |

- Gold als Fläche: aktiver Menüpunkt, gewählte Sprache, gewählter Reiter, Hauptknopf (`.b.y`) und die Kacheln Rechentrainer und Fallstudien. Diese Flächen bleiben golden (Entscheidung vom 31.12.2026).
- Grün und Rot nur für richtig und falsch (Grün auch für den Fortschritt), immer mit Wort oder Zeichen dazu.
- Keine Verläufe, keine Schatten, keine Unschärfe.

## Schrift

Plus Jakarta Sans für Deutsch und Türkisch, IBM Plex Sans Arabic für Arabisch. Zahlen haben feste Breite (`tabular-nums`).

| Variable | Größe | Wofür |
|---|---|---|
| `--fs-s` | 14 px | Nebentext, Menü |
| `--fs-m` | 17 px (arabische Oberfläche 18 px) | Text, Knöpfe, Antworten |
| `--fs-l` | 20 px | Zwischentitel, Frage |
| `--fs-xl` | 26 px | Seitentitel am Handy |
| `--fs-2xl` | 30 px | Seitentitel am Computer, große Zahl |

Arabischer Text bekommt mehr Zeilenhöhe als deutscher.

## Abstand und Form

- Abstände: `--s1` bis `--s7` = 4, 8, 12, 16, 24, 32, 48 px. Nichts dazwischen.
- Ecken: 8 px für Karten, 6 px für Knöpfe und Felder.
- Karten nur für etwas Abgeschlossenes (Aufgabe, Geschichte, Formular). Listen bekommen Trennlinien, Fächer und Prüfungsteile stehen in Tabellen.
- Icons als SVG aus `I` in `index.html`, keine Emojis.
- Klickflächen mindestens 44 × 44 px (`--tap`).
- Text höchstens 700 px breit (`--text`), Seite höchstens 1040 px (`--page`). Ab 1000 px Seitenmenü statt Leiste unten.

## Bewegung

Nur als Antwort auf eine Aktion, 120 ms (`--t`), höchstens 200 ms. `prefers-reduced-motion` schaltet alles ab.

## Sprachen

Neue Texte der Oberfläche mit `tx('…')` ausgeben und in `ui.js` auf Arabisch und Türkisch eintragen. Links und rechts mit `margin-inline`, `inset-inline` usw. angeben, damit Arabisch richtig gespiegelt ist. Prüfungsfragen, Rechtstexte und Preise bleiben Deutsch.

## Vor jedem Pull Request

320, 390, 768, 1024 und 1440 px in DE, AR und TR ansehen. Nichts läuft seitlich raus, Text mindestens 4,5:1, Ränder von Bedienelementen mindestens 3:1. Dann `VERSION` in `sw.js` erhöhen.
