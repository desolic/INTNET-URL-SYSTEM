# INTNET-URL-SYSTEM

## Arbeitsregeln (Stand 23.12.2026)

Gilt für jede Änderung in diesem Repo. Der Block steht wortgleich in allen Repos
und wird nur zentral geändert.

- Autor und Committer: Desolic Digital Media
  <29438240+desolic-it@users.noreply.github.com>, im Klon gesetzt mit
  `git config user.name` und `git config user.email`. Commits unsigniert
  (`git config commit.gpgsign false`), Zeitzone Europe/Berlin.
- Commit-Nachricht: Betreff und Text auf Deutsch, keine weiteren Zeilen.
- Branches: `intnet/<thema>` mit sprechendem Thema, ohne Zufallsteil. Ein vom
  Inhaber oder im Auftrag genannter Branch geht vor. Nie selbst mergen. Kein
  erzwungener Push, außer der Inhaber gibt ihn frei oder ein Auftrag schreibt
  ihn vor. Auf main/master nur pushen, wenn der Inhaber es für das Repo freigibt.
- PR-Texte: Änderung, Belege, Prüfergebnis, sonst nichts. Gibt ein Auftrag den
  PR-Text vor, gilt der Auftrag.
- Pull Requests werden als Entwurf angelegt. PR-Text-Änderungen, Kommentare,
  Reviews, Releases und Tags nur auf Ansage des Inhabers.
- Commits, PR-Texte, Code und Doku enthalten nur Projektbezogenes, keine
  absoluten Pfade außerhalb des Repos.
- Projektdoku ist die Datei mit diesem Block (Websites: `.quelle/CLAUDE.md`).
  Dorthin kommt, was neben dem Code anfällt: Beschreibung, Fakten,
  Entscheidungen, Offenes, Changelog. Jede Änderung am Repo bringt ihren
  Eintrag im selben Commit mit. Fakten nur belegt, mit Quelle und Prüfdatum;
  Unbelegtes als unbelegt kennzeichnen.
- Nicht in die Doku: Zugangsdaten, personenbezogene Daten, interne Adressen,
  offene Sicherheitslücken. In öffentlichen Repos auch nichts aus privaten Repos.
- Vor jedem Push: `git fetch origin '+refs/heads/*:refs/remotes/origin/*'`,
  dann zeigt `git log --format='%an <%ae> %ad | %cn <%ce> %cd' HEAD --not --remotes`
  nur Name und Adresse oben und +0100/+0200, und keine dieser Commits trägt eine
  Signatur (`git cat-file commit <sha>` ohne Zeile `gpgsig`).

## Projekt

URL-Shortener für DESOLIC, Projekt 23E785. Ein API-Aufruf mit Token legt eine
Kurz-URL unter `link.desolic.com` an, ihr Aufruf ist öffentlich und leitet per
HTTP 303 weiter. Der Dienst ist für den Synology Container Manager gebaut und
wird nur über einen Cloudflare Tunnel veröffentlicht.

- Status: Version 3.0.0, Lizenz `UNLICENSED` (`package.json`), keine Tags.
- Netz und Tunnel kommen aus dem öffentlichen Projekt
  [INTNET-CLOUDFLARE-TUNNEL](https://github.com/desolic/INTNET-CLOUDFLARE-TUNNEL),
  früher CLOUDFLARE-TUNNEL-V1. Es muss auf demselben Host zuerst laufen.
- Einrichtung und Bedienung: `README.md` und der dort genannte Leitfaden.

## Aufbau

| Datei | Aufgabe |
| --- | --- |
| `src/index.js` | Start, geordnetes Beenden, Abbruch bei unbehandelten Fehlern |
| `src/config.js` | Liest und prüft die Umgebungsvariablen |
| `src/app.js` | Fastify-App: Routen, Header, Rate-Limit, Prüfung der Ziel-URL |
| `src/auth.js` | Vergleicht den Bearer-Token mit dem SHA-256-Hash |
| `src/db.js`, `src/slug.js` | SQLite-Schema, Anlegen, Auflösen, Trefferzähler; Erzeugen der Slugs |
| `test/app.test.js` | Zehn Tests gegen die App mit Datenbank im Speicher |
| `scripts/gen-token.js` | Erzeugt API-Token und Hash (`npm run gen-token`) |
| `scripts/backup.sh` | Stoppt den Dienst, packt `data/`, startet ihn, behält 14 Stände |
| `Dockerfile` | Zweistufiger Build, Benutzer `node`, Healthcheck auf `/healthz` |
| `docker-compose.yml`, `.env.example` | Service, Secret, Limits, externes Netz; Vorlage der Variablen |
| `DATENSCHUTZ.md`, `SECURITY.md` | Kurzdoku zur Datenverarbeitung (siehe Offen); Vorlage einer Sicherheitsrichtlinie |

Ablauf:

1. `config.js` prüft die Variablen, bei Fehlern endet der Prozess mit Code 1.
2. `db.js` öffnet die Datenbank im WAL-Modus und legt fehlende Tabellen an.
3. Die App lauscht auf `BIND_ADDRESS:PORT`, im Image auf `0.0.0.0:3000`.
4. Cloudflare leitet `link.desolic.com` über den Tunnel an
   `http://url-shortener:3000`. Ein Host-Port ist nicht veröffentlicht.
5. Bei SIGTERM oder SIGINT schließt der Dienst App und Datenbank, Frist 10 s.

| Aufruf | Antwort |
| --- | --- |
| `POST /api/shorten` | 201; Fehler 400, 401, 409 (Slug vergeben), 413 (über 8 KiB), 415, 429 |
| `GET /<slug>` | 303 zum Ziel, unbekannt: 303 auf `DEFAULT_REDIRECT` |
| `GET /healthz` | 200 mit `{"status":"ok"}`, ohne Rate-Limit |
| andere Pfade | 303 auf `DEFAULT_REDIRECT` |

Compose übernimmt aus `.env` nur `AUTH_TOKEN_HASH`, `SHORT_DOMAIN` und
`DEFAULT_REDIRECT`. `TRUST_PROXY` steht fest in `docker-compose.yml`;
`BIND_ADDRESS`, `PORT` und `DATABASE_PATH` setzt das `Dockerfile`.

## Fakten

Geprüft am 23.12.2026. „Gemessen“ heißt: mit den Versionen aus
`package-lock.json` ausgeführt.

- Versionen: Node.js [22.22.3](https://nodejs.org/en/blog/release/v22.22.3)
  (`Dockerfile`); fastify [5.12.6](https://github.com/fastify/fastify/releases/tag/v5.12.6),
  @fastify/helmet 13.0.2, @fastify/rate-limit 10.3.0 und better-sqlite3
  [12.10.0](https://github.com/WiseLibs/better-sqlite3/releases/tag/v12.10.0)
  (`package-lock.json`), darin SQLite 3.53.1 (gemessen).
- Grenzen in `src/app.js`: Ziel-URL 2048 Zeichen, Wunsch-Slug 64, je IP
  120 Aufrufe pro Minute, beim Anlegen 20. Ändern, Löschen und Auflisten kann
  die API nicht.
- Slugs unterscheiden Groß- und Kleinschreibung. Dieselbe Ziel-URL ergibt bei
  jedem Anlegen ohne Wunsch-Slug einen neuen Slug (gemessen).
- HEAD-Aufrufe zählen als Treffer (gemessen): Fastify legt zu jeder GET-Route
  eine [HEAD-Route](https://fastify.dev/docs/latest/Reference/Server/) an.
- Unbekannte Felder im JSON-Body werden entfernt statt abgelehnt (gemessen,
  [Fastify-Standard](https://fastify.dev/docs/latest/Reference/Validation-and-Serialization/)).
- GET mit mehr als 100 Zeichen im ersten Pfadteil ergibt 414, eine ungültige
  Prozentkodierung 400, beides ohne Weiterleitung (gemessen).
- Das Image enthält `scripts/` und `test/` nicht (`.dockerignore`). Den Token
  erzeugt man im Klon oder mit dem Docker-Befehl aus `README.md`.
- `npm start` braucht Node ab 22.9, seitdem gibt es [`--env-file-if-exists`](https://nodejs.org/docs/latest-v22.x/api/cli.html).
- Node 22 [endet am 30.04.2027](https://github.com/nodejs/release) (LTS).
- `disableRequestLogging` ist veraltet (FSTDEP023) und
  [entfällt in Fastify 6](https://fastify.dev/docs/latest/Reference/Server/#disablerequestlogging).
- Zu Fastify 6 gehören [@fastify/rate-limit ab 12.x](https://github.com/fastify/fastify-rate-limit)
  und [@fastify/helmet ab 14.x](https://github.com/fastify/fastify-helmet).
- Rate-Limit-Zähler liegen im Arbeitsspeicher, ein Neustart setzt sie zurück.
- SQLite im WAL-Modus [läuft nicht über Netzlaufwerke](https://www.sqlite.org/wal.html).
  Die Datei `-wal` gehört beim Kopieren zur Datenbank.
- `npm audit --audit-level=high` [schlägt fehl](https://docs.npmjs.com/cli/v10/commands/npm-audit), sobald eine
  Meldung ab „high“ vorliegt. Der Image-Build kann so ohne Codeänderung scheitern.
- Ein Netz mit `external: true` legt Compose nicht an. Fehlt es,
  [kommt ein Fehler](https://docs.docker.com/reference/compose-file/networks/). `internal: true` im Tunnel-Projekt trennt es von außen.
- Cloudflare speichert Antworten mit `no-store` nicht. Ohne diesen Header gelten
  für 303 [20 Minuten](https://developers.cloudflare.com/cache/concepts/default-cache-behavior/), aber nur bei bestimmten Endungen oder per Cache-Regel.

## Entscheidungen

- Neubau auf Node LTS, Fastify und SQLite, weil der Stand von 2017 (io.js,
  Babel 5, lowdb) nicht mehr lauffähig war (3e56079).
- Der Server kennt nur den SHA-256-Hash des Tokens und vergleicht in konstanter
  Zeit. Ohne gültige Konfiguration startet er nicht (3e56079).
- Kein Zugriffslog, damit weder IP-Adressen noch Cookies oder Auth-Header
  gespeichert werden (3e56079).
- Ziele nur mit `https://` (3e56079). Loopback-, private und Link-local-Adressen
  sind gesperrt, damit Kurzlinks nicht auf Internes zeigen (befcf9e, 135e399).
- Der Token wird vor dem Body geprüft, damit Anfragen ohne gültigen Token die
  Schema-Prüfung nicht erreichen (befcf9e).
- `cache-control: no-store` auf jeder Weiterleitung, weil Cloudflare davor
  zwischenspeichert (befcf9e).
- Bei unbehandelten Fehlern endet der Prozess, damit Docker neu startet (befcf9e).
- Der Hash ist als Secret-Datei statt als Variable vorgesehen, damit er nicht in
  `docker inspect` steht (135e399).
- Auflösen und Zählen laufen in einer SQL-Anweisung, damit beides zusammenpasst.
  Das Backup stoppt den Dienst, damit die Dateien ruhen (135e399).
- Feste Image-Version statt beweglichem Tag (135e399), Grund nicht belegt.
- Der Tunnel ist ein eigenes Projekt, damit mehrere Apps ihn nutzen (525cb1d,
  a0a9568). Der feste `container_name` gibt der App einen festen DNS-Namen.
- Der Leitfaden wird als Word-Dokument gepflegt, nicht im Repo (c459935).

## Gleichlauf

- Node-Version: `Dockerfile` (zweimal) und `README.md` (zweimal).
- Kurz-Domain und Standardziel: `Dockerfile`, `docker-compose.yml`,
  `.env.example`, Test; Domain auch in `README.md` und `DATENSCHUTZ.md`.
- Name `url-shortener` und Port 3000: `docker-compose.yml`, `Dockerfile`,
  `scripts/backup.sh` (`SERVICE`), `README.md` und die Route bei Cloudflare.
- Netzname `cloudflare-tunnel`: hier und in INTNET-CLOUDFLARE-TUNNEL.
- Neue feste Routen: auch `RESERVED_SLUGS` in `src/app.js`, Test und `README.md`.
- `package.json` und `package-lock.json`: Version und Abhängigkeiten.

## Prüfen

- `npm ci`, dann `npm test`: alle zehn Tests müssen bestehen. Nicht abgedeckt
  sind `src/config.js`, `src/index.js` und `scripts/`.
- `npm audit --omit=dev --audit-level=high`: dieselbe Prüfung wie im Build.
- `docker compose config -q`: prüft nur die Datei, nicht den Start.
- `docker compose build`: baut das Image. Eine CI gibt es im Repo nicht.

## Offen

- [Pull Request #7](https://github.com/desolic/INTNET-URL-SYSTEM/pull/7) (Entwurf)
  entfernt `DATENSCHUTZ.md`. Die Entscheidung steht aus.
- Start prüfen: `docker-compose.yml` verbindet ein Secret aus einer Variablen mit
  `read_only: true`. Aktuelles Compose lehnt das laut
  [Quelltext](https://github.com/docker/compose/blob/v5.7.1/pkg/compose/secrets.go)
  ab. Nicht nachgestellt.
- `cpus: 0.5` in `docker-compose.yml`: Im Tunnel-Projekt lehnte Docker auf der
  Synology genau dieses Limit ab, dort steht jetzt `cpu_shares`.
- README, Compose-Kommentare und `.env.example` nennen noch CLOUDFLARE-TUNNEL-V1,
  ein altes cloudflared-Image oder den entfernten Ordner `./cloudflared`.
- `SECURITY.md` ist noch unausgefüllter Vorlagentext.
- Vor Fastify 6 (bisher nur Vorabversionen): `disableRequestLogging` in
  `src/app.js` auf `logController` umstellen, @fastify/rate-limit auf 12.x und
  @fastify/helmet auf 14.x heben. Beide gab es am 23.12.2026 noch nicht auf npm.

## Changelog

Es gilt das Autordatum. Die Commits vom 29.05. bis 17.08.2026 sind seit dem
20.08.2026 auf `master` (1132ad5).

- 23.12.2026: Projektdoku und Arbeitsregeln angelegt.
- 28.10.2026: fastify 5.8.5 auf 5.12.6 (6347487), fast-uri 3.1.2 auf 3.1.9
  (6c0fd8b), find-my-way 9.6.0 auf 9.10.0 (f78fe72). `SECURITY.md` angelegt
  (192ad5b). Titel der README: INTNET-URL-SYSTEM statt URL-SYSTEM-V1 (3bf71a8).
- 17.08.2026: README nennt alle bekannten Namen der Tunnel-Route (c4d3c66).
- 10.07.2026: cloudflared aus der Compose-Datei gelöst (525cb1d) und in ein
  eigenes Projekt verlegt (a0a9568). `CF_TUNNEL_TOKEN` entfällt hier, das Netz
  `cloudflare-tunnel` muss vorher bestehen.
- 24.06.2026: `DATENSCHUTZ.md` angelegt (f6a1964).
- 29.05.2026: Token-Hash als Secret-Datei, internes Netz ohne Internetzugang,
  Limits für RAM, Prozesse und CPU, feste Image-Versionen, `npm audit` im Build,
  Backup-Skript, Token-Kennung im Log, Sperre auch für IPv4-mapped IPv6
  (135e399). README neu gegliedert (a45ec33).
- 16.05.2026, nach 3.0.0: Compose-Datei mit Tunnel, Healthcheck, Sperre interner
  Ziele, `no-store`, Frist beim Beenden (befcf9e). Anleitung im Repo angelegt
  und wieder entfernt (02eb8c6, c459935).
- 16.05.2026, Version 3.0.0 (3e56079, 93ac6a8): Neubau. Anlegen nur noch per
  `POST /api/shorten` mit Token statt über einen URL-Pfad. SQLite statt
  JSON-Dateien; ein Skript zur Übernahme alter Daten gibt es im Repo nicht.
- 16.05.2026, vor 3.0.0: Domain `link.desolic.com`, Links mit `https` (9e769a2).
- 16.06. bis 09.07.2017, Version 1.0.0: erste Fassung (f329a96, 2ab2cd5), README
  ergänzt und umbenannt (a3da1a9, 3910db2, 3e3c73d).
