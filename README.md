# Neon Coast – Open World

Ein originales, spielbares 3D-Browser-Spiel: Erkunde eine große Küstenstadt
bei Sonnenuntergang – mit Stadtteilen, Highways, einer Insel mit Brücke,
vielen Autos und leuchtenden Checkpoints.

## Update: Große Karte 🗺️

Die Welt ist jetzt **viel größer** (ca. 445 × 395 Meter statt vorher
184 × 184 Meter) und hat eigene Stadtteile mit Namen:

| Stadtteil | Was dich dort erwartet |
|---|---|
| 🌆 **Downtown Neon** | Hochhäuser, Neon-Schilder, Shops, Brunnenplatz |
| 🌴 **Palmenstrand** | Strand-Boulevard, Hotels, Strandhütten, Pier, Meer |
| ⚓ **Hafen Süd** | Lagerhallen, Container, Kräne, Schiffe |
| 🏡 **Ahorn-Vorstadt** | Kleine Häuser mit Gärten und Bäumen |
| 🌳 **Sonnenpark** | Teich, Wege, Brunnen, Aussichtsturm |
| ⛰️ **Grüne Hügel** | Hügel, Wald, kleiner See |
| 🏝️ **Koralleninsel** | Strandhäuser, Hotel, Leuchtturm, Marina – über die Brücke erreichbar |

- **Highways** verbinden alle Stadtteile: Küsten-Highway, West-Highway,
  Nord- und Südstraße und die Ost-West-Achse über die **Brücke zur Insel**.
- Mit **M** öffnest du die **große Karte** mit allen Stadtteilnamen,
  deinem Standort, den fahrbaren Autos und dem Checkpoint.
  **M** oder **Esc** schließt sie wieder.
- Die **Minimap** zeigt jetzt einen Zoom-Ausschnitt um dich herum.
  Weit entfernte Checkpoints/Autos bleiben als Markierung am Kartenrand.
- Beim Betreten eines neuen Stadtteils zeigt dir das Spiel seinen Namen,
  oben links steht immer, wo du gerade bist.
- **Checkpoints** gibt es in der ganzen Welt (auch auf der Insel, im Hafen
  und in der Vorstadt). **Weite Fahrten bringen mehr Geld** – die Belohnung
  steht in der Missionsanzeige oben.
- Die **8 fahrbaren Autos** stehen in verschiedenen Stadtteilen bereit
  (u. a. Stadtfloh in der Vorstadt, Pickup im Hafen, SUV in den Grünen
  Hügeln, Insel-Van auf der Koralleninsel).
- **28 NPC-Autos** fahren auf dem großen Straßennetz, auch über die Brücke.
  Fußgänger gibt es in mehreren Stadtteilen.
- Ins **tiefe Wasser** kannst du nicht laufen oder fahren – nimm die
  Brücke, um auf die Insel zu kommen.

> Die Karte ist **komplett erfunden** und von mir selbst gebaut. Sie ist
> keine Nachbildung irgendeiner anderen Spielkarte.

## Update: Mehr Autos 🚗

- **8 fahrbare Autos** – jedes mit eigenem Namen, Aussehen und Fahrgefühl
  (siehe Tabelle unten).
- Einfach zu einem Auto laufen und mit **E** einsteigen. Der Hinweis zeigt
  dir den Namen, und beim Einsteigen steht er auch im HUD über dem Tacho.
- Aussteigen geht ebenfalls mit **E** – das Auto bleibt stehen, wo du es
  abgestellt hast, und du kannst später ein anderes nehmen.
- Auf der **Minimap** sind fahrbare Autos türkise Punkte mit weißem Ring,
  der Verkehr sind kleine helle Quadrate (Legende über der Minimap).

### Die Autos

| Name | Typ | Fährt sich so |
|---|---|---|
| Neon Flitzer | Sportwagen | Schnellster der Stadt, starker Anzug |
| Stadtfloh | Kleinwagen | Klein und super wendig |
| Sonnen-Taxi | Taxi | Ausgewogen und gemütlich |
| Strand-Pickup | Pickup | Robust, ruhige Fahrt |
| Palmen-Cabrio | Cabrio | Schnell und offen |
| Familien-SUV | SUV | Groß und bequem |
| Lila Limousine | Limousine | Lang und elegant |
| Insel-Van | Van | Viel Platz, am gemütlichsten |

Alle Namen und Formen sind erfunden – keine echten Marken.

> **Wichtig:** Dies ist ein originales Fan-/Lernprojekt. Es ist **nicht GTA**,
> enthält keine Inhalte, Figuren, Logos, Karten oder Musik aus anderen
> Spielen und hat **keine Verbindung zu Rockstar Games**. Alle Orte,
> Figuren und Autos sind erfunden.

## So spielst du

### Direkt im Browser (empfohlen)

Wenn das Spiel über GitHub Pages veröffentlicht ist, einfach die
Pages-Adresse des Repositorys öffnen – es muss nichts installiert werden.

### Lokal auf dem eigenen Computer

Das Spiel ist eine einzige HTML-Datei (`index.html`). Die 3D-Bibliothek
Three.js wird per CDN geladen, deshalb brauchst du eine Internetverbindung.

**Variante 1 – einfach öffnen:**
`index.html` doppelt anklicken und im Browser öffnen.

**Variante 2 – kleiner lokaler Server (zuverlässiger):**

```bash
cd neon-coast-open-world
python3 -m http.server 8000
```

Dann im Browser öffnen: <http://localhost:8000>

## Steuerung

| Taste | Aktion |
|---|---|
| **W A S D** / Pfeiltasten | Laufen bzw. Auto fahren |
| **Maus ziehen** | Kamera drehen |
| **Mausrad** | Kamera näher / weiter weg |
| **Shift** | Sprinten |
| **Leertaste** | Springen |
| **E** | In das nächste Auto einsteigen / aussteigen |
| **M** | Große Karte öffnen / schließen |
| **P** oder **Esc** | Pause (Esc schließt zuerst die Karte) |
| **R** | Neustart |
| **Handy/Tablet** | Touch-Buttons auf dem Bildschirm (inkl. „Karte“) |

## Spielziel

- Folge dem **leuchtenden Checkpoint** (gelbe Säule, auch auf Minimap und
  großer Karte). In der Anzeige oben steht, in welchem Stadtteil er ist,
  wie weit er weg ist und wie viel Geld er bringt.
- Jeder erreichte Checkpoint bringt **Geld** (weite Fahrten mehr) und ein
  bisschen Gesundheit.
- Auf der **Minimap** unten links siehst du einen Ausschnitt um dich herum:
  Straßen, Häuser, Verkehr (helle Quadrate), fahrbare Autos (türkise
  Punkte), den Checkpoint (gelb) und dich selbst (weißer Pfeil).
- **Unfälle** mit Häusern oder anderen Autos kosten Gesundheit und bringen
  **Fahndungssterne** (oben rechts). Fußgänger springen zur Seite –
  niemand wird verletzt.
- Alle zwei erledigten Checkpoints verschwindet ein Fahndungsstern.

## Was steckt drin?

- Große 3D-Küstenstadt (ca. 445 × 395 m) mit 7 Stadtteilen, Highways,
  Brücke mit Pylonen und Tragseilen, Insel mit Leuchtturm und Marina
- Palmen, Bäume, Straßenlaternen, Strand, Meer, Sonnenuntergang-Himmel
- Spielfigur in Third-Person mit Lauf-Animation, Sprint und Sprung
- 8 fahrbare Autos (Sportwagen, Kleinwagen, Taxi, Pickup, Cabrio, SUV,
  Limousine, Van) mit Neon-Unterbodenlicht, eigenen Fahreigenschaften,
  Tacho mit Autonamen und Folge-Kamera
- 28 NPC-Autos auf dem Straßennetz (auch über die Brücke) mit Brems- und
  Abstand-Logik, plus Fußgänger in mehreren Stadtteilen
- Minimap mit Zoom, große Karte mit **M**, Stadtteil-Anzeige, HUD
  (Geld, Gesundheit, Fahndungssterne), Missions-Checkpoints mit
  entfernungsabhängiger Belohnung
- Kollisionen mit Gebäuden, Autos, Brückengeländer und Wassergrenze
- Startbildschirm, Pause, Neustart und Touch-Steuerung

## Technik

- Eine einzige Datei: `index.html` (HTML, CSS und JavaScript)
- [Three.js](https://threejs.org/) (r128) per CDN – keine Build-Schritte nötig
- Keine externen Bilder: Alle Texturen (Häuserfassaden, Straße, Himmel)
  werden im Code per Canvas erzeugt
- Geometrien und Materialien werden wiederverwendet, die Schattenkamera
  folgt dem Spieler – so bleibt die große Welt flüssig

## Über GitHub Pages veröffentlichen

1. Repository auf GitHub erstellen und `index.html` + `README.md` hochladen.
2. Im Repository: **Settings → Pages**.
3. Unter „Build and deployment“ als Source **Deploy from a branch** wählen,
   Branch `main` und Ordner `/ (root)` auswählen und speichern.
4. Nach kurzer Zeit ist das Spiel unter der angezeigten
   `https://<name>.github.io/<repo>/`-Adresse erreichbar.

## Ideen zum Weiterbauen

- Tag-/Nachtwechsel und Regen
- Mehr Missionstypen (z. B. Zeitrennen mit mehreren Checkpoints)
- Eigenes Auto-Tuning: Farben, Spoiler, Felgen
- Sound-Effekte mit der Web-Audio-API selbst erzeugen
- Ein Flughafen oder ein Berg mit Serpentinenstraße
