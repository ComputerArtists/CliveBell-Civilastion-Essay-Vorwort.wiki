## Historische Zeitlinie – Interaktive Entwicklung

### Konzept
Das Skript visualisiert die historische Entwicklung von Bells Ideen und des Buches *Civilization* als interaktive Zeitlinie. Es basiert auf den Schlüssel-Ereignissen aus der Widmung (Seiten 4–6 der PDF), die Bells intellektuellen Weg von der Jugend bis 1927 nachzeichnen.

Zentrale Momente aus dem Text:
- Jugend-Idee „New Renaissance“ (~1900–1911)
- Post-Impressionistische Ausstellungen (1910–1914) → Extraktion von *Art*
- Erster Weltkrieg (1914–1918) → fundamentale Modifikation
- Russische Revolution (1917) & Italienischer Coup d’État (1922) → weitere Einflüsse
- *On British Freedom* (1920)
- Fertigstellung *Civilization* (Cassis, April 1927)

Die Zeitlinie zeigt diese Punkte als Markierungen auf einer horizontalen Achse. Ein wandernder Pointer löst bei jedem Passieren den Wechsel zu einem zugehörigen Bild aus (z. B. PDF-Seiten-Scans).

### Technische Highlights
- Daten werden aus `timeline.txt` geladen (Format: `Beschreibung / Jahr / Bildname.png`)
- Automatische Skalierung und Sortierung nach Jahr
- Pointer wandert automatisch (Geschwindigkeit per **MouseY** steuerbar: oben schnell, unten langsam)
- **Crossfade** zwischen Bildern (sanftes Überblenden mit 1/6-vor/nach-Übergang)
- Zeitlinie liegt sehr weit unten (ca. 82 % der Höhe)
- Bilder immer passend im Canvas (zentriert, skaliert, mit abgerundetem weißem Rahmen + Schatten)
- Zoom-Effekt beim Näherkommen am Event
- **Pause-Modus (T)**: Pointer folgt direkt **MouseX** → manuelle Navigation + sofortiges Bild-Update

### Steuerung
- **T** – Pause / Play (im Pause-Modus steuert MouseX den Pointer sofort)
- **S** – Screenshot speichern (mit Timestamp)
- **R** – Pointer zurücksetzen (links)
- **MouseY** – Steuert Geschwindigkeit (oben = schnell, unten = langsam)
- **MouseX** (im Pause) – Manuelle Pointer-Position

### Datei: `timeline.txt`
Beispiel (beliebig erweiterbar):
```
Frühe Zeiten / 1900 / page4.png
Post-Impressionisten / 1910 / page5.png
Krieg / 1914 / page6.png
Modifizierte Ansichten / 1918 / page7.png
On British Freedom / 1920 / page8.png
Civilization / 1927 / page11.png
```

Bilder (z. B. `page4.png` bis `page11.png`) müssen im `data`-Ordner liegen.

Das Skript macht Bells historische Entwicklung greifbar: Ein wandernder Zeiger durch die Zeit – bei jedem Ereignis wechselt das Bild und zeigt den Wandel. Eine interaktive Chronik von Utopie über Bruch zur Reife.

→ Perfekt zum Erkunden: Ziehe den Pointer langsam oder schnell – und sieh, wie Bells Gedanken sich verändern. ⏳🖼️

Zeitlinie der modernen Kunst:

[Art Movement Timeline | Practical Pages](https://practicalpages.wordpress.com/wp-content/uploads/2010/05/art-era-4timeline-modern.pdf)

[zeitfenster der - kunst - hep Verlag](https://www.hep-verlag.ch/downloads/zfk_4b_booklet.pdf)

[Art History Timeline - Moss Valley Primary Academy](https://www.mossvalleyacademy.uk/documents/teaching-and-learning/curriculum/art-history-timeline.pdf)


Post-Impressionistische Ausstellungen:

[impressionismus in russland aufbruch zur avantgarde](https://www.museum-frieder-burda.de/img/expo/MFB_PM%20Impressionismus.pdf)

[Impressionismus Bis Postimpressionismus | PDF - Scribd](https://de.scribd.com/document/624278288/Impressionismus-Bis-Postimpressionismus)

[KLASSISCHE MODERNE POST WAR & CONTEMPORARY ART](https://www.neumeister.com/fileadmin/user_upload/pdf/web_M61-1.pdf)

[The post impressionists](https://archive.org/download/postimpressionis00hind/postimpressionis00hind.pdf)

Russische Revolution:

[Die Russische Revolution und die Zeit Lenins](https://drfichtners-studienblaetter.de/wp-content/uploads/2017/04/russische_revolution_lenin.pdf)

[Zwischen Revolution und Reform Vom Zarenreich zur Sowjetunion ...](https://www.ikgn.de/_media/UM%20Russland%2001_gesamt_150%20dpi.pdf)

[Die russische Revolution als zeitgeschichtliches Problem](https://www.ifz-muenchen.de/heftarchiv/1968_1_3_geyer.pdf)


Kunstbewegungen der Moderne:

[KUNSTGESCHICHTE II - Klaus Luger](http://www.feldmoos.at/downloads/kunstgeschichte2.pdf)

[Dorothee Richter Fluxus. Kunst gleich Leben? Mythen um ...](https://www.on-curating.org/files/oc/dateiverwaltung/books/Fluxus.%20Kunst%20gleich%20Leben%3F/Fluxus._Kunst_gleich_Leben_WEB.pdf)

[Kunstströmungen der Moderne, erste Hälfte 20. Jahrhundert](https://www.literaturwelt.com/wp-content/uploads/2022/07/Kunststro%CC%88mungen-der-Moderne.pdf)

Clive Bell's Civilization Cassis:

[Twisted Love Affairs of the "Lost Generation" of English Eccentrics](https://www.messynessychic.com/2017/03/31/twisted-love-affairs-of-the-lost-generation-of-english-eccentrics/)