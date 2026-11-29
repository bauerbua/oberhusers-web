# PRODUCT.md – Hof Oberhusers

## 1. Product
- **Name:** Hof Oberhusers
- **Type:** Website für Familien-Bauernhof im Emmental (Nähe Langnau / Emmenmatt)
- **Location:** `/Users/jakob/Projekte/oberhusers` (ehemals chinderhof)
- **Sprache:** Deutsch (Schweiz), persönlich, bodenständig, freundlich, nicht werblich
- **Plattform:** Web, responsiv (Mobile + Desktop). Stack: Astro + Tailwind, kein CMS, PHP-Mail-Versand auf Hostfactory

## 2. Zweck
Digitales Schaufenster + offene Tür zum Hof. Kein Shop, keine Unternehmensseite.

Erfolg wenn Besucher denken:
> „Das ist ein Hof, den ich mir ansehen möchte. Die haben ein cooles, vielseitiges Angebot. Da fühlt man sich willkommen.“

Ziele:
- Bekanntheit + Vertrauen in der Region stärken
- Bestehende Kund*innen (v.a. Eier) emotional binden
- Zeigen wie / unter welchen Bedingungen produziert wird
- Interesse an Angeboten wecken
- Konkrete Anfragen + Vorbeikommen ermöglichen

## 3. Positionierung
**Vielseitiger Familienbetrieb im Emmental, der Landwirtschaft offen erlebbar macht.**

Bereiche:
- Eier (Übergabe!): bisher eigene Freilandeier (600 Hühner, mobil) → neu Produktion durch Partner-Hof. Wechsel für Bestandskunden transparent machen, Kontinuität (Kühlschrank, Abos, B2B) betonen.
- Milchvieh (40 Kühe, Freilaufstall, Weide, Emmentaler-Milch)
- Ackerbau / Futter / Saatkartoffeln (~30 ha), Wald, Obst (Apfel, Kirsche, Birne)
- Pädagogische Angebote für Kinder (Kindernachmittage)

Vertrauen / Labels (fester Home-Block):
- Stallvisite (Bauernverband), IP-Suisse, SEMAG, Emmentaler AOP – je Logo + 1 Satz + Link.

Differenzierung:
- Mobile Hühnerställe, Weide, transparente Produktion, Verwertung Hennen
- Offene Stalltüren – Besucher ausdrücklich willkommen
- Kindernachmittage als regionales Alleinstellungsmerkmal
- Menschen sichtbar, überschaubar, persönlich

## 4. Zielgruppen (priorisiert)
1. **Eierkund*innen privat (Prio 1):** Wechsel transparent kommunizieren („Was ändert sich für mich?“), Vertrauen halten, Kühlschrank/Abos als Kontinuität. Interesse-Formular weiterführen (ggf. mit Partner-Hof).
2. **Gewerbekund*innen (Prio 2):** Dorfläden, Bäckereien, Restaurants. Schnell sehen: Produkte, neue Herkunft (Partner-Hof), Kontakt.
3. **Familien mit Kindern 3-10J (Prio 3):** Kindernachmittage (1x monatlich) + Gruppen (Kindergarten, Schule). Pädagogische Qualität, Mitmachen, Jahreszyklus.
4. **Allgemein:** Menschen mit Landwirtschafts-Interesse aus Region Emmental.

## 5. Inhalte / Angebote
- **Eier (Übergabe):** bisher 300 weiss + 300 braun → neu Partner-Hof (Name TBD). Eierkühlschrank (jederzeit, bar/QR), Abos/B2B laufen weiter. Seite beantwortet: warum Wechsel, was bleibt gleich.
- **Kindernachmittage:** Konzept, Ablauf/Jahreszyklus, Anmeldung aktuell, Gruppenangebote (z.B. Vom Apfel zum Most, Kuh und Kalb)
- **Hof / Landwirtschaft:** Milchvieh, Ackerbau, Wald & Obst – kompakt, Kreislauf zeigen
- **Menschen:** Fritz (Betriebsleiter, Meisterlandwirt), Barbara (Lehrerin, Heilpädagogik, Kindernachmittage), Anne-Lea (Fachfrau Kinderbetreuung, Landwirtin) – je Foto, Funktion, Verantwortungsbereich, persönlicher Satz
- **Vorbeikommen:** Offene Stalltür CTA, Standort, ÖV, Karte, Besuchshinweise, Kontakt

## 6. Kernbotschaften (immer wieder)
1. Landwirtschaft darf erlebt werden.
2. Hinter dem Hof stehen Menschen.
3. Tiere werden sichtbar + nachvollziehbar gehalten (konkrete Fakten, keine Floskeln).
4. Der Hof ist vielseitig.
5. Regional verwurzelt (Emmental).

Tonalität: konkret statt Marketing. z.B. „Unsere 600 Hühner leben in mobilen Ställen…“ statt „nachhaltig mit höchstem Anspruch“.

## 7. UX-Prinzipien
- Gefühl: „Ich schaue auf einen echten Hof“
- Grosse authentische Bilder (Hof, Mensch, Tier, Alltag, dokumentarisch, kein Stock)
- Wenig Text auf erster Ebene, vertiefbar
- Klare Navigation, einfache Kontaktwege
- Keine Spielereien, dezente Animation max.
- Weniger ist mehr: Weissraum, klare Hierarchie, kurze Blöcke

## 8. IA (Stand SHAPE.md)
Start (inkl. Übernahme-Hinweis, Labels, Besuch-Modul) / Eier / Kindernachmittage / Milch / Ackerbau (inkl. Wald & Obst) / Über uns-Unser Hof (inkl. Besuch + Kontakt). Kein /besuch. Prominenter CTA: Offene Stalltür (Anker).

## 9. Funktionen MVP
- Eier-Übernahme-Box + Eier-Seite (Was bleibt / Was ändert sich, FAQ)
- Labels-Block Home (4 Logos + je 1 Satz + externe Links, eine Reihe)
- Eier-Interesse-Formular: Name, Kontakt, Menge/Häufigkeit, Haushalt/Geschäft, Nachricht (kein „Jetzt abonnieren“)
- Kindernachmittage Anfrage/Anmeldung (Referenz: Hof Bisibiel)
- Kontakt + Anfahrt als Besuch-Modul (gezeichnete Anfahrtsskizze, Route-Links Google/Apple Maps, ÖV Bahnhof Emmenmatt)
- PHPMailer über Infomaniak-SMTP für Formulare; Reichweite über Google Search Console
- Später: Anfrage-Management, Webshop, Milchabholung

## 10. Non-Goals (bewusst NICHT)
- Keine Kindergeburtstage erwähnen
- Kein „keine Abos frei“-Banner
- Keine Bewerbung nicht-verfügbarer Angebote
- Kein Shop zum Start, kein überladener Agrar-Content
- Kein Bauernhof-Klischee, kein Folklore, keine Hintergrundmuster, keine Stockfotos, kein knallig/verspielt

## 11. Visuelle Richtung (für DESIGN.md)
- Schlicht, warm, hochwertig, modern, ruhig & klar
- Warme natürliche herzliche Töne, nicht knallig
- Schlicht serifenlos (Arial ok), evtl. dezente Handschrift-Akzente
- Viel Weissraum, grosse Bilder, einfache Navigation
- Herzlich + vertrauenswürdig + naturverbunden + modern + hochwertig gleichzeitig

---
Quelle: User-Brief 2026-10-04 (Website-Konzept Hof Oberhusers). Nächster Schritt: DESIGN.md + Surface-Briefs.

## 12. Deployment & Hosting (Hostfactory)

Stand: November 2026. Die Website ist statisch (Astro); die Formulare laufen über zwei PHP-Endpunkte. Hostfactory erlaubt PHP per `open_basedir` nur Zugriff auf `httpdocs` und `/tmp` – deshalb liegen Konfiguration und Bibliotheken **innerhalb** des Webroots, aber in einem per `.htaccess` gesperrten Unterordner.

```
httpdocs/
├── index.html, chinderhof/, eier/, …
└── api/
    ├── forms.php
    ├── altcha-challenge.php
    └── private/              ← Require all denied
        ├── .htaccess
        ├── config.php        ← manuell hochgeladen
        └── vendor/           ← im CI gebündelt
```

Die PHP-Skripte benutzen zuerst diesen Pfad und fallen nur lokal auf das Repo-Layout (`private/config.php`, `backend/vendor/`) zurück.

### Was versioniert ist – und was nicht

| Pfad | Im Repo? | Grund |
| --- | --- | --- |
| `public/api/*.php` | ja | API-Code; landet über `dist/` in `httpdocs/api/` |
| `public/api/private/.htaccess` | ja | sperrt `config.php` und `vendor/` im Web |
| `backend/composer.json`, `composer.lock` | ja | Reproduzierbare PHP-Abhängigkeiten |
| `backend/vendor/` | nein | Wird im CI installiert und in den Build kopiert |
| `private/config.example.php` | ja | Vorlage ohne Geheimnisse |
| `httpdocs/api/private/config.php` | nein | Serverdatei mit SMTP-Passwort und Altcha-Secret |

Nur `config.php` wird manuell gepflegt. Alles andere kommt aus dem Repo.

### Repository-Secrets

GitHub → Repository → Settings → Secrets and variables → Actions.

| Secret | Pflicht | Wert |
| --- | --- | --- |
| `FTP_HOST` | ja | Host aus dem Hostfactory-Panel |
| `FTP_USERNAME` | ja | FTP-/SSH-Benutzer |
| `FTP_PASSWORD` | ja | Passwort des Accounts |

Optional als **Variable**: `SITE_URL` (Standard `https://www.oberhusers.ch`), Ziel des Smoke-Tests. SMTP- und Altcha-Werte sind keine GitHub-Secrets: Sie stehen nur in `httpdocs/api/private/config.php` auf dem Server.

### `config.php` manuell anlegen und hochladen

Einmalig lokal:

```bash
cp private/config.example.php private/config.php
```

Werte ausfüllen (dieselben Keys wie in der Vorlage):

| Schlüssel | Bedeutung |
| --- | --- |
| `recipient_email` | Empfänger der Formular-Mails |
| `sender_email`, `sender_name` | sichtbarer Absender der eigenen Domain |
| `smtp_host`, `smtp_port` | Infomaniak: `mail.infomaniak.com`, `587` |
| `smtp_secure` | `starttls` (Port 587) oder `ssl` (Port 465) |
| `smtp_username`, `smtp_password` | Mailadresse + App-Passwort |
| `altcha_secret` | `openssl rand -hex 32`, **stabil lassen** |

Dann per FTPS hochladen nach `httpdocs/api/private/config.php`. Nicht in den Account-Ordner `private/` (dort liegen die DB-Backups); PHP darf dort wegen `open_basedir` nicht lesen. Bei späteren Änderungen genügt es, nur diese eine Datei erneut hochzuladen. `altcha_secret` darf sich nicht ändern: Bereits ausgegebene Challenges werden sonst ungültig. Er dient ausserdem als Schlüssel für die Rate-Limit-Dateien.

### Ablauf des Deployments

`.github/workflows/deploy.yml` läuft bei jedem Push auf `main` und manuell über «Run workflow»:

1. prüft, ob die FTP-Secrets gesetzt sind,
2. installiert Node- und Composer-Abhängigkeiten,
3. baut die Website,
4. kopiert `backend/vendor/` nach `dist/api/private/vendor/`,
5. prüft, ob API, `vendor/` und `.htaccess` im Build liegen,
6. lädt `dist/` nach `httpdocs/`,
7. ruft `/api/altcha-challenge.php` auf und prüft die JSON-Antwort.

Der Deploy-Schritt schliesst `api/private/config.php` aus, damit die manuell gepflegte Datei nicht angefasst wird. Die früheren Ziele `~/private` und `~/backend` entfallen.

### Einmalige Einrichtung auf Hostfactory

1. **PHP-Version**: im Panel **8.1 oder neuer** wählen (empfohlen 8.3).
2. **FTPS aktivieren** und Host, Port, Benutzer und Passwort notieren.
3. **Webroot** ist `httpdocs` (bestätigt: `/srv/www/vhosts/chinderhof.ch/httpdocs`).
4. **`api/private/`**: wird durch das Deployment angelegt; `config.php` dort manuell ablegen. Das `.htaccess` kommt aus dem Build.
5. **Domain**: `oberhusers.ch` und `www.oberhusers.ch` mit gültigem SSL-Zertifikat versehen.
6. **Mail**: In Infomaniak SPF, DKIM und DMARC setzen, App-Passwort verwenden.

Die Serverordner `private/` (DB-Backups) und ein evtl. vorhandenes `backend/` neben `httpdocs` bleiben unberührt; sie werden von der Anwendung nicht mehr benutzt.

### Lokal entwickeln und testen

```bash
npm install
composer install --working-dir=backend
cp private/config.example.php private/config.php   # einmalig, danach ausfüllen
```

Zwei Terminals:

```bash
npm run dev:backend   # PHP auf http://localhost:8080
npm run dev           # Astro auf http://localhost:4321
```

Lokal greift der Fallback auf `private/config.php` und `backend/vendor/`. Der Astro-Dev-Server leitet `/api/*` an PHP weiter (`astro.config.mjs`).

API direkt prüfen:

```bash
curl -s http://localhost:8080/api/altcha-challenge.php | head -c 200
```

Erwartet: JSON mit `parameters` und `signature`. Ein `POST` ohne gültige Altcha-Lösung antwortet mit `403` – das ist korrekt.

### Fehlersuche

| Symptom | Ursache / Lösung |
| --- | --- |
| `500` bei `/api/altcha-challenge.php` | `api/private/config.php` oder `api/private/vendor/` fehlt. Error-Log nennt die geprüften Pfade. |
| `open_basedir restriction in effect` | Pfad ausserhalb `httpdocs` – Datei nach `httpdocs/api/private/` verschieben. |
| `403` «Sicherheitsprüfung fehlgeschlagen» | Challenge abgelaufen (120 s), `altcha_secret` geändert oder Serveruhr falsch. |
| `403` «Bitte schliesse die Sicherheitsprüfung ab» | Altcha-Widget hat noch nicht gelöst oder Challenge-Request schlug fehl. |
| `405` auf `/api/forms.php` | Direktaufruf per GET; das Formular sendet POST. |
| `422` Pflichtfeld | Feld leer oder E-Mail ungültig. |
| `429` | Rate-Limit: 10 Anfragen pro IP in 10 Minuten. |
| `500` beim Senden | SMTP-Login oder Verbindung fehlgeschlagen; PHP-Error-Log ansehen. |
| `535 Authentication failed` | Infomaniak verlangt ein App-Passwort, oder `smtp_username` ist nicht die vollständige Mailadresse. |
| Mail kommt nicht an | Spam-Ordner, SPF/DKIM/DMARC, `recipient_email` und `sender_email` prüfen. |
| Smoke-Test schlägt fehl, Website geht aber | `SITE_URL`-Variable, `api/private/config.php` und `api/private/vendor/` prüfen. |

### Sicherheit

- `api/private/.htaccess` sperrt den gesamten Unterordner im Web (`Require all denied`). Nicht löschen und nicht umbenennen.
- Selbst wenn eine Anfrage `config.php` erreichen sollte, führt PHP sie nur aus und gibt nichts aus – Quelltext wird nicht ausgeliefert.
- `config.php` wird nie committet; im Repository liegt nur die Vorlage.
- Formular-Schutz: Altcha-Challenge, Honeypot `website`, Rate-Limit pro IP, serverseitige Validierung und Whitelisting der Felder.
- SMTP-Zugangsdaten, die früher im Klartext in der Arbeitskopie lagen, sollten einmalig rotiert werden – besonders, wenn das Repository öffentlich ist.
- Für den Versand ein eigenes App-Passwort verwenden.

### Warum liegt `config.php` im Webroot?

Hostfactory setzt `open_basedir = /srv/www/vhosts/chinderhof.ch/httpdocs/:/tmp/`. Alles ausserhalb von `httpdocs` ist für PHP unsichtbar – auch der vom Hoster bereitgestellte `private/`-Ordner mit den DB-Backups. Ein `require` von dort schlägt fehl, egal welche Rechte die Datei hat. Die einzige praktikable Variante auf diesem Hosting ist deshalb `httpdocs/api/private/` mit `.htaccess`-Schutz. Falls Hostfactory `open_basedir` später um einen Ordner ausserhalb von `httpdocs` erweitert, kann man `config.php` und `vendor/` dorthin verschieben; der Code prüft den Deployment-Pfad zuerst.
