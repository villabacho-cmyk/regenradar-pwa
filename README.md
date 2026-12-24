# Regenradar PWA

Werbefreie Regenradar-App für iPhone (PWA, "Zum Home-Bildschirm hinzufügen"), gebaut auf offenen Daten des Deutschen Wetterdienstes. Kein Backend, kein Tracking, keine API-Keys im Client.

Live: https://regenradar-pwa.villabacho.workers.dev/

## Architektur-Überblick

Statische Seite (`index.html` / `app.js` / `style.css`) mit Leaflet-Karte auf OSM-Basiskarte. Drei unabhängige Datenquellen, alle als vorgebackene JSON/PNG-Dateien unter `data/` ausgeliefert (Client lädt nie live bei DWD/MOSMIX, das wäre wegen DWD's Serverzeit von 3-4s pro Bild zu langsam):

### 1. Regenradar (DWD)
- **Quelle:** DWD-WMS-Layer `Radar_rv_product_1x1km_ger` ("Deutsches Radarkomposit Analyse und Vorhersage").
- **Skript:** [scripts/fetch_radar.py](scripts/fetch_radar.py) — holt 12 Vergangenheits-Frames (60 Min, 5-Min-Takt) + 24 Vorhersage-Frames (120 Min, reine Radarecho-Extrapolation, kein Modell-Nowcasting). Lädt 6 Bilder parallel, weil der DWD-Server zeitweise 10-30s pro Bild braucht; der Workflow bricht laufende Jobs deshalb auch nicht ab (`cancel-in-progress: false`).
- **Ausgabe:** `data/radar/frame-*.png` + `data/radar/manifest.json` (enthält `nowIndex`, `isForecast` pro Frame).
- **Bekannte Einschränkung:** Das DWD-Netz hat zeitlich schwankende, nicht-permanente Abdeckungslücken an den Nahtstellen zwischen Radarstationen (z.B. gelegentlich bei Berlin/Eberswalde) — siehe RainViewer-Toggle als Ausweichmöglichkeit.

### 2. Temperatur / Wolken / Regenwahrscheinlichkeit (DWD MOSMIX)
- **Quelle:** DWD MOSMIX_L Punktprognosen (`opendata.dwd.de/weather/local_forecasts/mos/`) — liefert nativ bis zu 240h (10 Tage) stündlich, empirisch verifiziert (Temperatur/Bedeckungsgrad/Regenwahrscheinlichkeit durchgehend belegt bis zum letzten Zeitschritt, kein Ausdünnen zum Ende hin).
- **Skript:** [scripts/fetch_temperature.py](scripts/fetch_temperature.py) — holt alle 281 deutschen MOSMIX-Stationen parallel (ThreadPoolExecutor, da statische Dateien ohne Server-Rendering, ~20-40s Laufzeit), je Station 168h (7 Tage) stündliche Serie (Temperatur, Bedeckungsgrad, Regenwahrscheinlichkeit `R101`, Sonnenschein `RSunD`).
- **Ausgabe:** `data/temperature/manifest.json` (~8 MB unkomprimiert bei 168h × 281 Stationen, über Cloudflare per Brotli/Gzip ausgeliefert). Jede Station hat ein `onMap`-Flag: nur ~41 kuratierte Stationen (Großstädte + flächige Verteilung) werden als Icons auf der Karte gezeigt, alle 281 fließen aber in die "nächste Station zu meinem Standort"-Suche ein (für Genauigkeit unter 65-100km Abstand).
- **Client-Anzeige:** Stunden-Leiste zeigt nur die ersten `HOURLY_STRIP_HOURS` (48h, [app.js](app.js)) einzeln an — die vollen 7 Tage wären als Einzelstunden unbrauchbar viel Scrollen. Darunter eine zweite, unabhängig scrollbare Tages-Leiste (`renderDailyForecast()`/`aggregateDailyForecast()`) mit einer Kachel pro Kalendertag inkl. heute: Min/Max-Temperatur, Regenwahrscheinlichkeit als **Tagesmaximum** (nicht Mittelwert — ein einzelner kräftiger Schauer soll nicht von ruhigen Stunden weggemittelt werden), Wolken-Icon vom Eintrag nächster an 14 Uhr lokal als Tages-Repräsentant.
- Temperatur/Wolken-Icons auf der Karte sind an die Zeit des aktuell angezeigten Radar-Frames gekoppelt (nicht an die echte Uhrzeit) — beim Scrubben in die Radar-Prognose zeigen sie den passenden Vorhersagewert.
- **Einschränkung:** Die meteorologische Vorhersagequalität sinkt bei Tag 7-10 deutlich gegenüber 48h — betrifft jedes Modell (MOSMIX/ICON), kein Datenproblem. Die Tages-Kacheln taugen eher für Tendenz/Temperaturbereich als für stundengenaue Aussagen.

### 3. RainViewer (Ergänzung, client-seitig)
- Toggle-Button oben rechts auf der Karte wechselt zwischen DWD (mit 120-Min-Prognose) und RainViewer (global aggregiertes Radarkomposit, letzte ~2h, keine Prognose).
- Komplett client-seitig, keine eigene Vorback-Pipeline — RainViewer liefert fertige Kacheln direkt (`api.rainviewer.com`).
- Gedacht als Ausweichmöglichkeit für die DWD-Netzlücken (Punkt 1), nicht als Ersatz — RainViewer hat aktuell keine Nowcast-Frames in der kostenlosen API.

## UI-Details

- **Karten-Zentrierung beim Start:** Leaflet misst die Container-Größe einmalig bei `L.map()`-Erzeugung. Unter iOS setzt sich die Höhe per CSS-Flexbox + `100dvh` aber erst *nach* diesem Zeitpunkt final — ohne Fix blieb die gecachte, zu kleine Größe stehen und `setView()` zentrierte den Standort zu weit unten. Fix: `map.invalidateSize()` einmal nach dem `load`-Event (Tile-Layer-Setup) und ein zweites Mal direkt vor `setView()` im Geolocation-Erfolgsfall.
- **Zeitanzeige am Slider:** Statt eines fixen Timestamps oben rechts zeigt eine schwebende Sprechblase direkt über dem Slider-Thumb die Uhrzeit des aktuell angezeigten Frames (`updateSliderBubble()`/`positionSliderBubble()` in [app.js](app.js)). Farbcodierung über bestehende Design-Tokens statt neuer Farben: `var(--accent)` (Ist-Wert) vs. `var(--muted)` (Prognose), zusätzlich ein zweifarbiger Gradient auf dem Slider-Track selbst (`updateSliderTrackColor()`). Die Bubble-Position wird bei jedem Frame-Wechsel und bei `resize` neu berechnet und in Viewport-Koordinaten an beide Bildschirmränder geklemmt (`edgeMargin` 6px), statt bei minimalem/maximalem Slider-Wert über den Rand hinauszulaufen.

## Update-Pipeline

Zwei GitHub-Actions-Workflows: [.github/workflows/update-radar.yml](.github/workflows/update-radar.yml) (Radar) und [.github/workflows/update-temperature.yml](.github/workflows/update-temperature.yml) (Temperatur).

**Wichtig — externer Cron-Trigger:** GitHub's eigener `schedule`-Cron hat sich in der Praxis als unzuverlässig erwiesen (hat über Stunden hinweg fast nie von selbst ausgelöst). Die tatsächliche, verlässliche Auslösung läuft daher über einen **externen Cronjob bei [cron-job.org](https://cron-job.org)**, der per HTTP POST die GitHub-API (`.../actions/workflows/<name>.yml/dispatches`) mit einem Fine-grained Personal Access Token (Repo-Scope `regenradar-pwa`, Permission `Actions: Read and write`) anstößt:
- Radar: alle 10 Minuten.
- Temperatur: alle 6h, um `:20` nach der vollen 6h-Stunde (MOSMIX braucht laut Messung 1h12m-1h17m nach der Veröffentlichung bis die Datei verfügbar ist — `:20` gibt sicheren Puffer).

Der `schedule:`-Trigger in den Workflow-Dateien bleibt als Fallback bestehen, falls GitHub's Scheduler doch mal zuverlässig greift — die Hauptlast trägt aber cron-job.org. **Falls der Token abläuft oder widerrufen wird, muss ein neuer Fine-grained Token erstellt und bei cron-job.org im Authorization-Header aktualisiert werden**, sonst bleiben die Daten dauerhaft veraltet (keine Fehlermeldung im Client, nur ein alter Zeitstempel im Header).

**Commit-Strategie:** Beide Workflows amenden ihren letzten *eigenen* Bot-Commit (Prüfung über die Commit-Message, nicht nur den Autornamen — sonst amenden sich Radar- und Temperatur-Workflow gegenseitig kaputt, ist schon passiert) statt jedes Mal einen neuen Commit anzuhängen, sonst würde das Repo bei 10-Minuten-Takt schnell auf mehrere hundert MB wachsen. `actions/checkout` läuft mit `fetch-depth: 0` (volle Historie) — ein flacher Checkout hat in Kombination mit `git commit --amend` einmal dazu geführt, dass die komplette Repo-Historie beim Push auf einen wurzellosen Einzel-Commit kollabiert ist.

## Deployment

Cloudflare Pages, deployed automatisch bei jedem Push auf `main` (Cloudflare beobachtet das GitHub-Repo direkt). Kein Build-Schritt — reine statische Dateien.

**Warum nicht mehr GitHub Pages:** Dessen CDN (Fastly) cached `data/radar/manifest.json` fix mit `Cache-Control: max-age=600` — unabhängig vom 10-Minuten-Cron-Takt, dadurch bis zu 10 Min zusätzliche, nicht vorhersehbare Verzögerung obendrauf. Lässt sich clientseitig nicht zuverlässig umgehen (empirisch getestet: Query-String-Cache-Busting und ein `Cache-Control: no-cache`-Request-Header werden beide vom Fastly-Edge ignoriert). Cloudflare Pages unterstützt dagegen eine [`_headers`](_headers)-Datei, die `Cache-Control: no-store` gezielt für die beiden Manifest-Dateien (Radar + Temperatur) setzt. Die Radar-Frame-PNGs bleiben normal gecacht — jeder Frame hat ohnehin einen eigenen, zeitstempel-basierten Dateinamen und ist damit inhaltlich stabil, Caching dort ist unproblematisch.

## Lokale Entwicklung

```bash
python3 -m http.server 8000
```

Einzelne Fetch-Skripte lokal testen:

```bash
python3 scripts/fetch_radar.py
python3 scripts/fetch_temperature.py
```

## Service Worker

[sw.js](sw.js) cached die App-Shell-Dateien network-first (nicht cache-first) — bei jedem Aufruf wird zuerst versucht, die aktuelle Version vom Netz zu laden, der Cache dient nur als Offline-Fallback. `data/radar/*` und `data/temperature/*` sind bewusst vom Service-Worker-Cache ausgenommen (würden sonst als wachsender, nie aufgeräumter Cache landen — die Zeitstempel-basierten Dateinamen sind eh schon über normales HTTP-Caching abgedeckt).

## Offene Ideen / zurückgestellte Optionen

Siehe [Parkplatz und Backlog.md](Parkplatz und Backlog.md).
