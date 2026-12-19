# Lichtweite Fotografie – lichtweite.photos

Fotografie-Website von Ronny Kretzschmar (Hobby: Astro-, Natur- und Landschaftsfotografie, Wittenberg/Mochau).
Galerie, Bilddaten, Likes, Teilen. **Kein Shop** – Drucke nur auf Anfrage per E-Mail.
Mit Ronny wird **Deutsch** gesprochen, er ist kein Programmierer: Anleitungen Schritt für Schritt, kurze Erklärungen.

## Aufbau und Hosting
- **Repo:** `moonlink82/fotografie-homepage` (öffentlich), Branch `main`.
- **Hosting:** Cloudflare Workers mit statischen Assets (Worker `fotografie-homepage`, Deploy automatisch bei jedem Commit über Workers Builds, `npx wrangler deploy`).
- **Domain:** `lichtweite.photos` und `www.` als Custom Domains (siehe `wrangler.jsonc`).
- **Statische Seite ohne Build-Schritt:** alles steckt in `index.html` (HTML, CSS und JavaScript inline, Hash-Routing).
- **Ronny lädt Dateien selbst hoch:** über GitHub im Browser („Add file → Upload files“). Claude kann nicht pushen. Geänderte Dateien immer **komplett** liefern, nie als Ausschnitt.
- **Vor jeder Änderung den aktuellen Stand aus dem Repo holen** (`git clone --depth 1 https://github.com/moonlink82/fotografie-homepage`). Ronny pflegt Inhalte über das CMS, also nie auf alte lokale Kopien bauen.

## Dateien
| Datei | Inhalt |
|---|---|
| `index.html` | Die ganze Website |
| `worker.js` | `/api/likes` (Likes, D1-Datenbank) und `/foto/<id>` (Teilen-Link mit Vorschau-Metadaten per HTMLRewriter); alles andere geht an `env.ASSETS` |
| `wrangler.jsonc` | Cloudflare-Konfiguration; enthält die echte D1-`database_id` – **nicht überschreiben** |
| `admin/index.html`, `admin/config.yml` | Sveltia CMS unter `/admin` |
| `admin/exif.html` | Hilfsseite: liest EXIF-Daten aus Fotos im Browser aus |
| `daten/fotos.json` | Alle Fotos `{fotos:[…]}` – wird vom CMS geschrieben |
| `daten/einstellungen.json` | Texte, Kontakt, Ausrüstung, Impressum, Datenschutz – vom CMS geschrieben |
| `bilder/` | Fotos (WebP, vom CMS auf max. 2560 px umgewandelt) |
| `fonts/fonts/` | Schriften (liegen im Repo im Unterordner `fonts/fonts/`; das CSS lädt `fonts/x.woff` und ersatzweise `fonts/fonts/x.woff`) |
| `robots.txt`, `sitemap.xml`, `google…html` | SEO / Google Search Console |

## CMS (Sveltia)
- **Anmeldung:** `/admin`, „Mit Zugriffstoken anmelden“ (Fine-grained GitHub-Token, Contents: Lesen/Schreiben). „Mit GitHub anmelden“ funktioniert nicht.
- **Fotos-Liste:** Typen `astro` / `natur` (`typeKey: kategorie`). Neue Einträge landen oben (`add_to_top`). Die **Reihenfolge der Liste = Upload-Reihenfolge**; daraus ergeben sich „neueste Bilder“, die Diashow und das große Bild oben auf den Kategorieseiten.
- **Gemeinsame Felder:** `bild`, `titel`, `datum`, `ort`, `beschreibung`, `titel_en`, `beschreibung_en`.
- **Astro:** `teleskop`, `kamera`, `entfernung` (Zahl in Lichtjahren, z. B. `2500000`), Filter-Objekte `ha`, `oiii`, `duo`, `rgb` mit je `anzahl`, `sekunden`, `gain`, dazu `sonstiges`.
- **Natur:** `kamera`, `objektiv`, `brennweite`, `blende`, `verschlusszeit`, `iso`, `sonstiges`.
- **Einstellungen:** `name` + `zusatz` (ergibt den Schriftzug „Lichtweite Fotografie“), `email`, `instagram`, SEO-Texte, Startseiten-, Astro- und Natur-Text, Über-mich-Bild/-Titel/-Text, vier Ausrüstungslisten (`astro_ausruestung`, `astro_software`, `natur_ausruestung`, `natur_software`), `druck_hinweis`, `impressum`, `datenschutz`. Jedes Textfeld gibt es zusätzlich mit `_en`.
- **Textformat in Beschreibungen:** Leerzeile = neuer Absatz; eine kurze erste Zeile ohne Satzzeichen wird zur Zwischenüberschrift; `#` erzwingt eine Überschrift.

## Funktionen (müssen bei Änderungen erhalten bleiben)
- **Ansichten:** `#start`, `#astro`, `#natur`, `#ueber`, `#impressum`.
- **Startseite:** bildschirmfüllende Diashow aus den neuesten Astro- und Naturbildern im Wechsel.
  - Langsamer Zoom, Übergang mit Unschärfe. Im Hochformat gleitet das Bild seitlich.
  - Groß darüber der Bildtitel; bei Astrobildern mit `entfernung` der Satz „Dieses Licht war … Jahre unterwegs.“
  - Darunter Einleitungstext und Druck-Hinweis.
- **Kategorieseiten:** Das neueste Bild füllt fast den ganzen Bildschirm, darauf eine Infokarte.
  - Astro: Lichtlaufzeit (oder Gesamtbelichtung) und Belichtungsbalken pro Filter.
  - Natur: Brennweite, Blende, Belichtungszeit.
  - Galerie im echten Bildformat, Zeile für Zeile. Filter: Jahre bei Astro, Jahreszeiten bei Natur.
  - Nach ca. 3,5 s ohne Bewegung blenden Titel und Bilddaten aus (`body.calm`).
- **Bildansicht (Lightbox):**
  - Wischen und Pfeile mit Überblendung, Zoom, Vollbild.
  - Details-Fenster mit allen Aufnahmedaten.
  - Likes, Teilen (am Handy das Teilen-Menü des Geräts, am PC ein Menü mit Link kopieren, Instagram, WhatsApp, Facebook, Pinterest, E-Mail).
  - Druck-Anfrage per Mailto.
  - Bedienelemente blenden ohne Mausbewegung aus.
  - Eigene Anordnung für das flach quer gehaltene Handy.
- **Likes:** Cloudflare D1 `lichtweite-likes`. Die Like-ID ist ein FNV-Hash vom Bildpfad (Fallback: `titel|datum`), gemerkt in `localStorage` (`lw-liked`).
- **Deutsch/Englisch:** `T`-Wörterbuch im Skript, `data-i18n`-Attribute; Inhaltsfelder mit `_en`. Sprache in `localStorage` (`lw-lang`).
- **Bildschutz:** Rechtsklick auf Bilder gesperrt (zeigt einen Hinweis).

## Design (Stand Dezember 2026)
- **Eine Farbwelt:** Nachttinte `#0F141E`, Flächen `#161D2A`, Text papierweiß `#ECE7DE`, gedämpft `#9AA3B2`. Einziger Akzent: Abendrot `#E39B5B`. Filterfarben nur für Astrodaten: Hα `#E0607A`, OIII `#56C2C6`.
- **Schriften** (lokal, OFL, keine Google-Verbindung):
  - Bricolage Grotesque: Überschriften und Schriftzug
  - Instrument Sans: Text
  - Jura: Lichtjahre und Messwerte
- **Ronny mag:**
  - dass die Bilder im Mittelpunkt stehen,
  - einen dezenten Schriftzug,
  - edle, ruhige Übergänge ohne Ruckeln,
  - nicht zu runde Ecken,
  - kein Grün als Hintergrund.
- **Abgelehnt:**
  - drei verschiedene Hintergründe je Seite,
  - der „Horizont“ mit geteilter Startseite,
  - Bilder in der E-Mail-Signatur.
- **Typische KI-Muster vermeiden:** keine gesperrten Großbuchstaben-Labels über Überschriften, keine `·`-Ketten, kein `→` an Links.

## Testen
- **Lokal:** `python3 -m http.server` im Repo-Ordner. Mit Playwright und Chrome Screenshots machen:
  - Desktop 1440×900
  - Handy hochkant 390×844
  - Handy quer z. B. 740×360
- **Prüfen:** Konsole ohne Fehler, Lightbox öffnen, Diashow-Wechsel. `/api/likes` gibt lokal 404 – das ist normal.
- **Vor dem Ausliefern:** Ronny einen Screenshot zeigen, wenn sich etwas sichtbar ändert.

## Datenschutz
- Keine Cookies, keine externen Schriften oder Tracker.
- Likes und Spracheinstellung liegen in `localStorage` (§ 25 Abs. 2 Nr. 2 TDDDG); das steht so in der Datenschutzerklärung.
- Hosting bei Cloudflare (EU-US Data Privacy Framework).
- Wird etwas Neues eingebunden (z. B. Cloudflare Web Analytics), muss der Text im CMS-Feld `datenschutz` ergänzt werden.

## E-Mail
- `contact@lichtweite.photos` wird per Cloudflare Email Routing an Ronnys WEB.DE-Postfach weitergeleitet.
- **Versand** über Brevo SMTP (`smtp-relay.brevo.com:587`, STARTTLS). Die Domain ist bei Brevo authentifiziert (Brevo-Code, DKIM, DMARC). **Keinen zweiten SPF-Eintrag anlegen.**
- **Thunderbird am PC:** Identität im WEB.DE-Konto mit eigenem SMTP-Server.
- **Thunderbird am Android-Handy:** eigenes Konto (IMAP `imap.web.de` + Brevo-SMTP).
- Zugangsdaten und SMTP-Schlüssel stehen **nicht** in diesem Repo.

## Bildbeschreibungen für neue Fotos
- Feld für Feld passend zur CMS-Maske liefern: Titel, Aufnahmedatum, Ort, Entfernung (nur Zahl in Lichtjahren), Beschreibung, Titel/Beschreibung Englisch, Teleskop/Objektiv, Kamera.
- Bei jedem Filter (H-Alpha, OIII, Duo-Narrowband, RGB) drei getrennte Werte: Anzahl, Sekunden pro Aufnahme, Gain.
- Englische Fassung immer gleich mitliefern.
- Vorher in `daten/fotos.json` prüfen, ob das Bild schon hochgeladen ist, und ggf. warnen.
