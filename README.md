# Neon Coast – Open World

Ein originales, spielbares 3D-Browser-Spiel: Erkunde eine Stadt am Meer bei
Sonnenuntergang – mit Palmen, Neon-Schildern, vielen Autos und leuchtenden
Checkpoints.

## Update: Mehr Autos 🚗

- **8 fahrbare Autos** stehen in der ganzen Stadt bereit – jedes mit eigenem
  Namen, Aussehen und Fahrgefühl (siehe Tabelle unten).
- Einfach zu einem Auto laufen und mit **E** einsteigen. Der Hinweis zeigt dir
  den Namen, und beim Einsteigen steht er auch im HUD über dem Tacho.
- Aussteigen geht ebenfalls mit **E** – das Auto bleibt stehen, wo du es
  abgestellt hast, und du kannst später ein anderes nehmen.
- **Mehr Verkehr:** 22 NPC-Autos in verschiedenen Typen und Farben fahren
  durch die Stadt. Sie bremsen für dich, halten Abstand zum Vordermann und
  warten an Kreuzungen.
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
| Hafen-Van | Van | Viel Platz, am gemütlichsten |

Alle Namen und Formen sind erfunden – keine echten Marken.

> **Wichtig:** Dies ist ein originales Fan-/Lernprojekt. Es ist **nicht GTA**,
> enthält keine Inhalte, Figuren, Logos oder Musik aus anderen Spielen und hat
> **keine Verbindung zu Rockstar Games**. Alle Orte, Figuren und Autos sind erfunden.

## So spielst du

### Direkt im Browser (empfohlen)

Wenn das Spiel über GitHub Pages veröffentlicht ist, einfach die Pages-Adresse
des Repositorys öffnen – es muss nichts installiert werden.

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
| **P** oder **Esc** | Pause |
| **R** | Neustart |
| **Handy/Tablet** | Touch-Buttons auf dem Bildschirm |

## Spielziel

- Folge dem **leuchtenden Checkpoint** (gelbe Säule, auch auf der Minimap).
- Jeder erreichte Checkpoint bringt **Geld** und ein bisschen Gesundheit.
- Auf der Minimap unten links siehst du Straßen, Häuser, den Verkehr
  (helle Quadrate), fahrbare Autos (türkise Punkte), den Checkpoint (gelb)
  und dich selbst (weißer Pfeil).
- **Unfälle** mit Häusern oder anderen Autos kosten Gesundheit und bringen
  **Fahndungssterne** (oben rechts). Fußgänger springen zur Seite –
  niemand wird verletzt.
- Alle zwei erledigten Checkpoints verschwindet ein Fahndungsstern.

## Was steckt drin?

- 3D-Stadt mit Straßenraster, Gehwegen, beleuchteten Fenstern und Neon-Schildern
- Palmen, Straßenlaternen, Strand und Meer, Sonnenuntergang-Himmel
- Spielfigur in Third-Person mit Lauf-Animation, Sprint und Sprung
- 8 fahrbare Autos (Sportwagen, Kleinwagen, Taxi, Pickup, Cabrio, SUV,
  Limousine, Van) mit Neon-Unterbodenlicht, eigenen Fahreigenschaften,
  Tacho mit Autonamen und Folge-Kamera
- 22 NPC-Autos in verschiedenen Typen/Farben mit Abstand- und
  Kreuzungs-Logik, plus Fußgänger auf den Gehwegen
- Minimap mit Legende, HUD (Geld, Gesundheit, Fahndungssterne),
  Missions-Checkpoints
- Kollisionen mit Gebäuden und Autos, plus eine Weltgrenze
- Startbildschirm, Pause, Neustart und Touch-Steuerung

## Technik

- Eine einzige Datei: `index.html` (HTML, CSS und JavaScript)
- [Three.js](https://threejs.org/) (r128) per CDN – keine Build-Schritte nötig
- Keine externen Bilder: Alle Texturen (Häuserfassaden, Straße, Himmel)
  werden im Code per Canvas erzeugt

## Über GitHub Pages veröffentlichen

1. Repository auf GitHub erstellen und `index.html` + `README.md` hochladen.
2. Im Repository: **Settings → Pages**.
3. Unter „Build and deployment“ als Source **Deploy from a branch** wählen,
   Branch `main` und Ordner `/ (root)` auswählen und speichern.
4. Nach kurzer Zeit ist das Spiel unter der angezeigten
   `https://<name>.github.io/<repo>/`-Adresse erreichbar.

## Ideen zum Weiterbauen

- Neue Stadtteile, eine Brücke oder ein Hafen
- Tag-/Nachtwechsel und Regen
- Mehr Missionstypen (z. B. Zeitrennen mit mehreren Checkpoints)
- Eigenes Auto-Tuning: Farben, Spoiler, Felgen
- Sound-Effekte mit der Web-Audio-API selbst erzeugen
