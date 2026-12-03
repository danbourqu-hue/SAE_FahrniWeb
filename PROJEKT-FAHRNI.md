# Projekt FAHRNI_WEBSITE

Neue Website für die Fahrni Fassadensysteme AG im hellen Corporate Design, mit WordPress-Theme zur Pflege durch die eigene Redaktion. Diese Datei fasst den Stand und alle Entscheide zusammen, damit eine neue Sitzung nahtlos weitermachen kann.

Stand: 25. November 2026 · Branch `claude/quirky-volta-nmqq5p`

## Neue Sitzung: so starten

1. Diesen Branch auschecken.
2. Diese Datei, `website/README.md` und `wordpress/README.md` lesen.
3. Erst dann ändern. Jede Änderung in **beiden** Teilen nachführen: Entwurf (`website/src/`, `website/build.py`) und Theme (`wordpress/fahrni/`).

## Was es gibt

| Teil | Ort | Zweck |
| --- | --- | --- |
| Website-Entwurf | `website/` | 166 statische Seiten, per Doppelklick auf `index.html` ansehbar, ohne Server |
| Handy-Vorschau | `website/handy-vorschau.html` | Website im Handy- oder Tablet-Rahmen |
| WordPress-Rundgang | `website/wordpress-rundgang.html` | 14 Bildschirmfotos der Redaktionsoberfläche mit Erklärungen, für die GL |
| WordPress-Theme | `wordpress/fahrni/` | Theme mit Inhaltstypen, Formularen, Vorlagen, Import |
| Pakete | `python3 wordpress/package.py` → `wordpress/dist/` | `fahrni-theme.zip` und `fahrni-inhalte.zip` (Import) |
| GL-Dokument | claude.ai-Artefakt «Neue Website Fahrni: Go-live, Redaktion und Betrieb» | Empfehlung, Kosten, Fahrplan, offene Punkte |
| Alte Entwürfe | `index.html`, `variante-kacheln.html`, `referenz/` im Hauptordner | erste Startseiten-Entwürfe, nicht mehr aktuell |

Entwurf neu erzeugen: `python3 website/build.py`. Danach `website/assets/site.css` und `site.js` ins Theme übernehmen (macht `wordpress/package.py` automatisch).

## Inhalte

- Vollständiger deutscher Inhalt von fahrni.com, abgerufen am 20. und geprüft am 25. November 2026 (140 Seiten, keine Änderungen dazwischen), Abdeckung über 99 % der Texte.
- 115 Referenzen mit 643 Projektbildern, 9 News, 4 Stellen, 8 Leistungen, 14 Meilensteine, 26 Presse-PDFs (freigegeben, lokal eingebunden), 4 Standorte, Datenschutz, Beschaffungsbedingungen.
- 6 Social-Media-Beiträge sind **Beispiele** aus vorhandenen Inhalten, Videos aus Fotos erzeugt (`website/content/make_social_videos.py`).
- Quelle der Inhalte: `website/content/*.json`. Abruf-Skripte: `crawl.py`, `extract.py`, `images.py`, `presse_pdfs.py`.
- Netzwerk: Die Umgebung «SAE_FahrniWeb» erlaubt Zugriff auf www.fahrni.com.

## Entscheide (vom Auftraggeber bestätigt)

- **Nur die helle Version.** Die dunkle Version wurde gestrichen, sie wird der GL nicht vorgeschlagen.
- **Navigation:** Kopfleiste mit Menüband **und** Button «Menü», der ein grosses Menü mit Bild je Punkt öffnet (wie rothgerueste.ch). Auf dem Handy nur der Button.
- **Farben:** Fahrni-Blau #001489 nur als Akzent (Logo, Buttons, Links, aktive Zustände). Hellgrau und Anthrazit #404347 für Abwechslung. Fusszeile als Anthrazit-Band mit allen Standorten.
- **Kontraste:** nach WCAG 2.1 AA, mit axe-core geprüft (Google Lighthouse nutzt dieselbe Engine).
- **Leuchtkegel-Cursor:** gedämpft; Kachelrand beim Hovern rundum gleichmässig; Pfeil-Button beim Hovern weiss mit blauem Pfeil.
- **Fotos:** nur dort abgedunkelt, wo Text darauf steht. Leistungen: Foto und Text reagieren beim Hovern gemeinsam.
- **Entfernt:** Laufband auf der Startseite, Video-Box in der Fusszeile.
- **Geschichte:** horizontale Zeitachse, scrollgesteuert, mit Pfeil-Buttons, Pfeiltasten und Hinweis; «Mehr erfahren» öffnet pro Meilenstein eine Detailansicht mit passenden Inhalten anderer Seiten (`website/content/geschichte.json`).
- **Orientierung:** Keine Links zur alten Website. PDFs öffnen im Website-Rahmen mit «Zurück». Am Ende jeder Seite feste Wege zu Startseite, Karriere, Referenzen, Kontakt. «Jobs» heisst «Karriere».
- **Social Media:** Inhalte selbst auf der Website zeigen (Datenschutz, Gestaltung, Google), jeweils mit Link zum Originalbeitrag.
- **Betrieb:** WordPress in **Eigenleistung**, ohne Agentur, Ziel externe Kosten nahe null (bestehendes Hosting, kostenlose Plugins, freie Schrift als Ausweichlösung).

## WordPress-Theme, Stand

- Getestet lokal mit WordPress 6.4 (Ubuntu-Paket), PHP 8.3, MariaDB. Import aller Inhalte in knapp 2 Minuten.
- Inhaltstypen: News (Beiträge), Referenzen (Jahr als Taxonomie), Stellen (Ablaufdatum), Presse (PDF), Social (Video), Geschichte, Leistungen, Standorte; Status «Archiviert».
- Formularfelder ohne Plugin (`inc/fields.php`), inkl. Galerie und Datei-Auswahl. **Die Mediathek-Auswahl im Admin ist gebaut, aber noch nicht im Browser durchgeklickt.**
- Automatik: Stellen nach Ablaufdatum archiviert, News nach 2 Jahren (einstellbar). Weiterleitung alter fahrni.com-Adressen (`/de/…`, `/fr/…`).
- Customizer «FAHRNI» und «FAHRNI: Menü» für Texte, Kontakt, Social-Adressen, Menübilder.

## Offen

- **Feedback der GL** einarbeiten.
- **Testadresse** (z. B. test.fahrni.com) beim Hoster einrichten; Mail-Vorlage für die IT liegt im Chat. Alternativen: «Local» auf dem eigenen PC oder günstiges Testhosting.
- E-Mail-Adressen (auf fahrni.com durch Spamschutz verborgen), gelb als Platzhalter markiert.
- Social-Media-Kanäle und echte Beiträge.
- Französische Fassung (nicht übernommen).
- Web-Lizenz für die Schrift Frutiger, sonst freie Alternative.
- Daten der News: auf fahrni.com ohne Datum; der Import setzt nur Daten für die Reihenfolge.
- Ablaufdaten der 4 Stellen setzen.
- WordPress-Theme auf aktueller WordPress-Version testen.
