# Dominik Schmidt – Private Webseite

Statische Webseite mit zwei eingebetteten Vimeo-Videos.

## Videos eintragen

In `index.html` im Block `const VIDEOS = [...]` für jedes Video die Vimeo-ID eintragen:

- `id`: Zahl aus dem Link, z. B. `https://vimeo.com/123456789` → `"123456789"`
- `hash`: nur bei nicht gelisteten Videos, z. B. `https://vimeo.com/123456789/abcdef1234` → `"abcdef1234"`
- `title` / `description`: Text unter dem Video

Die Einbettung nutzt `dnt=1` (Vimeo setzt dann keine Tracking-Cookies).

## Ansehen

`index.html` einfach im Browser öffnen oder den Ordner auf einen beliebigen Webspace / GitHub Pages hochladen.
