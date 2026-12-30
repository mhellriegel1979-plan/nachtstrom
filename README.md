# NACHTSTROM • Sektor 07

Spielbare Web-Version von **NACHTSTROM** (`GPT-6.3-Astra`) auf Basis des [morphgame-benchmark](https://github.com/TheMorpheus407/morphgame-benchmark) Repositories von TheMorpheus407.

Da das Original-Repository als *source-only* Release ohne Medien-Assets veröffentlicht wurde, enthält diese Version neu erzeugte Ersatz-Assets (Titelbild, Nyx-Portrait, Deck-Textur, 18 HUD-/Shop-Icons, zwei Cyberpunk-Musikloops, 41 Soundeffekte und 12 deutsche Ansager-Sprachzeilen) sowie die lokal eingebundenen OFL-Schriften und Three.js (MIT) für reines Static-Hosting (z. B. GitHub Pages).

## Steuerung

| Eingabe | Aktion |
| --- | --- |
| Rechtsklick | Bewegen oder das angeklickte Ziel verfolgen und angreifen |
| `A` / `S` | Angriffsweg zum Zeiger / Anhalten und Uplink abbrechen |
| `Shift` halten | Eigene Angriffsreichweite anzeigen |
| `Q` / `W` / `E` | Lichtlanze / Phasensprung / Prisma |
| `R` / `F` / `D` | Drossel / Sturmfeld / Durchbruch |
| `B` | Uplink zur Basis kanalisieren |
| `P` / `C` | Laden / Werte |
| Pfeiltasten / mittlere Maustaste | Freie Kamera |
| Leertaste / Mausrad | Kamera auf Nyx zentrieren / Zoom |
| `H` / `Esc` | Spielanleitung / Pause |

## Lokal starten

```sh
node server.js
```

Danach `http://127.0.0.1:4173/` im Desktop-Browser (WebGL 2) öffnen.

## Hinweise & Lizenzen

- Spiel-Quellcode: Basis aus [TheMorpheus407/morphgame-benchmark](https://github.com/TheMorpheus407/morphgame-benchmark) (`GPT-6.3-Astra`).
- **Three.js** (`vendor/three/`): MIT-Lizenz (siehe `vendor/three/LICENSE`).
- **Schriften** (`assets/*.woff2`): Chakra Petch, Space Grotesk und IBM Plex Mono unter OFL-1.1 (Lizenztexte in `assets/*-license.txt`, siehe auch `THIRD_PARTY.csv`).
