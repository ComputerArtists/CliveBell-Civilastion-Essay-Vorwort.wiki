## Widmung an Virginia Woolf – Freundschaftsnetzwerk

### Konzept
Das Skript visualisiert die enge persönliche und intellektuelle Freundschaft zwischen Clive Bell und Virginia Woolf, die im Zentrum der Widmung steht (Seiten 4–7 der PDF). Bell beschreibt Woolf als die Einzige, die „in at the birth“ seines Werks war und dessen Entwicklung von der jugendlichen Phantasie bis zur Reife miterlebt hat.

Wichtige Zitate aus der Widmung:
- „You alone of my friends were in at the birth and have followed the fortunes of this backward and ill-starred child.“
- „You alone know that it was the first conceived of all my brood.“
- „Its conception dates from our nonage. You remember, Virginia, we were mostly socialists in those days.“

Das Netzwerk symbolisiert diese lebenslange Verbindung: Woolf und Bell als zentrale Knoten, umgeben von wandernden Ideen-Fragmente („childish phantasy“, „New Renaissance“, „socialist ideals“, „modified my ideas considerably“ usw.), die sich langsam auflösen und neu formieren – wie Gedanken, die in der Freundschaft geteilt und bewahrt werden.

### Technische Highlights
- Dynamisches Netzwerk aus 7 Knoten (wenige, klein gehaltene Kreise)
- Texte werden aus `network_texts.txt` geladen:
  - Zeile 1 → Überschrift (z. B. „Widmung an Virginia Woolf“)
  - Zeile 2 → Untertitel (z. B. „Freundschaft und gemeinsame Ideen“)
  - Ab Zeile 3 → Pool für Knoten-Labels (beliebig viele Zeilen möglich, zufällige Auswahl)
- Langsames Fade-Out der Knoten (ca. 8–12 Sekunden pro Text), erst beim fast vollständigen Verschwinden wird ein neuer Text respawnt → sehr ruhige, lesbare Animation
- Grüne Farbgebung (leuchtend, aber sanft) für Knoten, Linien und Texte – symbolisiert lebendige, organische Freundschaft

### Steuerung
- **T** – Pause / Play
- **S** – Screenshot speichern (mit Timestamp)
- **R** – Reset (neue Knoten-Positionen und Texte)

### Datei: `network_texts.txt`
Beispiel (erweiterbar):
```
Widmung an Virginia Woolf
Freundschaft & gemeinsame Ideen
Dearest Virginia
childish phantasy
New Renaissance
socialist ideals
Post-Impressionist Exhibitions
modified my ideas considerably
magnum opus
concerned for the fate of humanity
```

Das Skript fängt die Essenz der Widmung ein: Eine langsame, zarte, aber dauerhafte Verbindung – Gedanken, die kommen und gehen, aber im Netzwerk der Freundschaft erhalten bleiben.

→ Eine leise Hommage an Woolf und Bell – und daran, wie Ideen in persönlicher Nähe reifen.