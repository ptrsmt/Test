# CLAUDE.md

Rechentest: Kopfrechen-Webseite im Material-You-Stil. Details zu Bedienung und Zahlenbereich stehen in [README.md](README.md).

## Aufbau

- Aktuell steckt alles in einer einzigen Datei: [index.html](index.html) (CSS im `<style>`, JavaScript im `<script>`). Bei wachsender Größe darf in eigene Dateien (CSS/JS) aufgeteilt werden.
- Kein Build-Schritt, keine Frameworks, keine Abhängigkeiten. Zum Testen die Datei im Browser öffnen.
- Herzen und Teufel sind inline als SVG eingebaut.

## Konventionen

- Sprache: Deutsch (UI-Texte, README, Commit-Nachrichten).
- Die Seite muss ohne Internet funktionieren (Google Fonts nur optional, mit Systemschrift als Fallback).
- Zustand liegt in `localStorage` unter den Schlüsseln `rechentest` (Statistik, Rechenarten) und `rechentest-theme` (Design). Zugriffe immer in `try/catch`.
- Zielbrowser: aktuelle Versionen von Chrome, Edge, Firefox und Safari; moderne CSS-/JS-Features sind okay.
- Hell/Dunkel/System-Design und `prefers-reduced-motion` müssen weiter funktionieren.
- Ändert sich Verhalten oder Zahlenbereich, die README mitpflegen.

## Zusammenarbeit

- Antworten auf Deutsch, kurz und knapp, ohne lange Erklärungen.
- Keine automatische Prüfung und keine Tests: Änderungen sorgfältig durch Code-Lesen prüfen, der Nutzer testet selbst im Browser.

## Git

- Hauptbranch: `main`.
- Nichts committen oder pushen, ohne dass es ausdrücklich verlangt wird.
