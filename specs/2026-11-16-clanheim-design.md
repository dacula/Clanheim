# Clanheim — Design-Spezifikation

- **Status:** Entwurf, wartet auf Freigabe durch David und Mitgründer
- **Datum:** 2026-11-16, aktualisiert 2026-11-27
- **Name:** Clanheim (Repo `dacula/Clanheim`; Domain noch nicht gekauft)

## 1. Ziel

Clanheim ist ein Team-Werkzeug für Counter-Strike 2. Ein Team sammelt dort
seine Granaten-Lineups und plant Taktiken auf einer 2D-Karte. Jede Taktik
zeigt für alle fünf Spieler, wer wann wohin läuft und wann welche Granate
fliegt.

**Zielgruppe:** CS2-Teams und Clans (5 bis etwa 15 Personen), dazu einzelne
Spieler, die öffentliche Lineups suchen.

**Erfolgskriterien für die erste nutzbare Version:**

1. Ein Spieler meldet sich mit Steam an und gründet ein Team.
2. Er lädt Mitspieler per Link ein.
3. Jedes Mitglied legt Lineups an (Bilder, Wurfart, `setpos`).
4. Ein Mitglied plant eine Taktik mit Phasen und hängt Lineups ein.
5. Jedes Mitglied spielt die Taktik auf der Karte ab und sieht seine Aufgaben.

## 2. Abgrenzung

**Im Umfang:** Lineup-Bibliothek, Taktik-Editor mit Zeitablauf, Teams,
öffentliche Community-Datenbank, später Gameserver mit Zuschauer-Funktion.

**Nicht im Umfang (bewusst gestrichen oder verschoben):**

- 3D-Darstellung der Maps im Browser
- Gleichzeitiges Bearbeiten einer Taktik in Echtzeit
- Discord-Bot, Rollen-Sync, Scrim-Finder
- Demo-Analyse
- Server-Buchung für ganze Trainings (erst nach Phase 4 neu bewerten)

## 3. Phasen

Jede Phase bekommt einen eigenen Umsetzungsplan. Diese Spezifikation
beschreibt Phase 1 und 2 im Detail, Phase 3 und 4 als Rahmen.

| Phase | Inhalt | Ergebnis |
|---|---|---|
| 1 | Steam-Login, Teams, Einladungen, Lineup-Bibliothek mit Radar-Pins | Team teilt Lineups |
| 2 | Taktik-Editor mit Phasen und Zeitablauf, Abspielen pro Spieler | Team plant Executes |
| 3 | Öffentliche Lineups, Votes, Favoriten, Kommentare, Moderation, Video-Clips | Community-Datenbank |
| 4 | Gameserver, Plugin, Zuschauer-Funktion, Premium-Abo | Bezahlstufe |

## 4. Technik

Der Stack folgt Codingheim und Wildmut.

| Bereich | Wahl |
|---|---|
| App | Next.js 16 (App Router), React 19, TypeScript strict |
| Styling | Tailwind 4 mit Design-Tokens |
| Datenbank | PostgreSQL 16+, Drizzle ORM, Migrationen nur über `drizzle-kit` |
| Login | Better Auth mit Plugin `better-auth-steam`, Steam als einziger Anmeldeweg |
| Validierung | Zod an allen Grenzen |
| Medien | Hetzner Object Storage (S3), lokal Garage; Bildverarbeitung mit `sharp` |
| Sprachen | Deutsch und Englisch (siehe 4.3) |
| Tests | Vitest (Unit), Playwright mit axe (E2E, a11y als Gate) |
| Betrieb | Docker (`node:22-alpine`, standalone), K3s auf Hetzner |

**Architektur:** Ein Monolith. Server Components und Server Actions.
Domänenlogik liegt in `src/lib/`, UI in `src/components/`. Der Taktik-Editor
ist die einzige große Client-Komponente.

**Übernommene Regeln:** `AGENTS.md` mit `CLAUDE.md`, die UI- und
a11y-Vorgaben aus Codingheim `CODING_GUIDELINES.md` §6, Rollen nur
serverseitig, keine Secrets im Repo, Entfernen nur über `removedAt`.

### 4.1 Steam-Login

Steam nutzt OpenID 2.0, nicht OAuth. Der Ablauf:

1. Nutzer klickt „Mit Steam anmelden". Die App leitet zu Steam weiter.
2. Steam leitet zurück. Die App prüft die Antwort serverseitig bei Steam.
3. Die App liest die SteamID64 und lädt Name und Avatar über die Steam Web API.
4. Die App legt den Nutzer an oder aktualisiert ihn und erzeugt eine Sitzung.

**Ergebnis Spike S1 (2026-11-27): machbar, mit Plugin.**

- Better Auth unterstützt Steam nicht direkt. Das Community-Plugin
  `better-auth-steam` schließt die Lücke: Version 0.3.0, MIT-Lizenz,
  Peer-Dependency `better-auth >=1.7.7 <2`, letzte Veröffentlichung
  2026-11-21. Aktuell ist `better-auth` 1.7.28; Codingheim nutzt `^1.7.2`.
- Der Code des Plugins wurde gelesen. Es prüft die Steam-Antwort
  serverseitig mit `check_authentication`, kontrolliert `op_endpoint`,
  `return_to`, `claimed_id` und `identity`, verwirft alte Nonces und
  erkennt wiederholte Nonces. Weiterleitungen gehen nur an die eigene
  Origin. Name und Avatar lädt es über `GetPlayerSummaries`.
- Es legt `steamId` am Nutzer an. Steam liefert keine E-Mail; das Plugin
  erzeugt eine synthetische Adresse (`syntheticEmailDomain`).
- **Nicht geprüft:** ein echter Lauf gegen Steam. Das geschieht als
  erster Schritt von Phase 1, mit einem Steam-Web-API-Key.
- **Risiko:** kleines Projekt mit einem Maintainer. Version fest pinnen
  und bei jedem Update den Diff lesen. Rückfallweg bleibt ein eigener
  Endpunkt mit derselben Prüflogik (rund 300 Zeilen).

### 4.2 Medien

- Phase 1: zwei Bilder pro Lineup (Position und Fixpunkt), optional ein
  drittes (Ergebnis). Upload über die App, Verkleinerung mit `sharp`,
  Ablage im S3-Speicher. Limit: 5 MB pro Bild.
- Phase 3: Clips bis 20 Sekunden und 50 MB. Ein Hintergrund-Job wandelt
  sie mit FFmpeg in H.264/MP4 um.
- Die App spricht nur die S3-Schnittstelle an. Der Speicher dahinter ist
  austauschbar.

**Entscheidung S2 (2026-11-27): Hetzner Object Storage.**

- Gründe: läuft beim selben Anbieter wie die Server, kein eigener Betrieb,
  Grundpreis 6,49 € pro Monat inklusive 1 TB Speicher und 1 TB Traffic
  (Stand laut Hetzner-Seite, vor Kauf prüfen).
- MinIO scheidet aus: Die Community-Edition ist seit Februar 2026
  archiviert und bekommt keine Sicherheitsupdates mehr.
- Lokale Entwicklung und Tests: Garage als Container (S3-kompatibel,
  Open Source).
- Medien gehen nicht durch die App an den Browser. Die App erzeugt
  signierte URLs mit kurzer Laufzeit; private Team-Medien sind nie
  öffentlich lesbar.

### 4.3 Sprachen

- Oberfläche auf Deutsch und Englisch. Die Sprache steckt im Pfad
  (`/de/…`, `/en/…`). Erster Besuch: Auswahl nach `Accept-Language`,
  danach gemerkt.
- Alle Texte liegen in Übersetzungsdateien; im Code stehen keine festen
  Texte. Ein Test schlägt fehl, wenn ein Schlüssel in einer Sprache fehlt.
- Nutzerinhalte (Titel, Beschreibungen) werden nicht übersetzt.
- Rechtstexte in beiden Sprachen; die deutsche Fassung ist maßgeblich.

## 5. Datenmodell

Alle Tabellen haben `id`, `createdAt`, `updatedAt`. Inhalte von Nutzern
haben zusätzlich `removedAt` und `removedReason`.

### 5.1 Nutzer und Teams

- **user:** `steamId64` (eindeutig), `name`, `avatarUrl`, `role`
  (`user`, `moderator`, `admin`), `tier` (`free`, `premium`).
- **team:** `name`, `slug`, `tag`, `ownerId`.
- **team_member:** `teamId`, `userId`, `role` (`owner`, `captain`, `member`).
- **team_invite:** `teamId`, `token`, `expiresAt`, `maxUses`, `uses`.

`tier` ist ab Phase 1 im Schema, wird aber erst in Phase 4 ausgewertet.

### 5.2 Lineups

- **map:** `key` (z. B. `de_mirage`), `name`, `radarImage`, `posX`, `posY`,
  `scale`, `active`. Die drei Zahlen stammen aus den Overview-Dateien des
  Spiels und rechnen Spielkoordinaten in Bildpunkte um.

  **Start-Pool (Active Duty, Stand 2026-11-27):** `de_ancient`,
  `de_anubis`, `de_cache`, `de_dust2`, `de_inferno`, `de_mirage`,
  `de_nuke`. `de_overpass` und `de_train` werden als inaktiv angelegt,
  damit Lineups erhalten bleiben, wenn Valve den Pool ändert. Ein
  Admin schaltet Maps ohne Deployment um.
- **lineup:**
  - `mapId`, `side` (`t`, `ct`, `both`)
  - `grenade` (`smoke`, `flash`, `molotov`, `he`, `decoy`)
  - `throwType` (`normal`, `jumpthrow`, `runthrow`, `walkthrow`, `crouch`)
  - `button` (`left`, `right`, `both`)
  - `title`, `description`
  - Wurfposition: `posX`, `posY`, `posZ`, `pitch`, `yaw`
  - Landepunkt: `targetX`, `targetY` (auf dem Radar gesetzt)
  - `ownerId`, `teamId` (leer bei persönlichen Lineups)
  - `visibility` (`private`, `team`, `public`)
  - `sourceLineupId` (gesetzt, wenn aus der Community übernommen)
- **lineup_media:** `lineupId`, `kind` (`position`, `aim`, `result`, `clip`),
  `storageKey`, `width`, `height`, `status`.

**`getpos`-Eingabe:** Der Nutzer fügt die Konsolenausgabe ein
(`setpos X Y Z;setang PITCH YAW ROLL`). Die App liest die Werte aus und
setzt den Pin für die Wurfposition automatisch. Umrechnung:
`pixelX = (x − posX) / scale`, `pixelY = (posY − y) / scale`. Den Landepunkt
setzt der Nutzer per Klick auf dem Radar.

**Kopieren-Button:** Erzeugt
`sv_cheats 1; setpos X Y Z; setang PITCH YAW 0`.

### 5.3 Taktiken

- **strat:** `teamId`, `mapId`, `side`, `title`, `description`, `tags`,
  `createdBy`.
- **strat_slot:** `stratId`, `index` (1 bis 5), `label` (Rolle, z. B.
  „Entry"), `assignedUserId` (optional).
- **strat_phase:** `stratId`, `index`, `name` (z. B. „Setup", „Go"),
  `roundClockSeconds` (optional, verbleibende Rundenzeit).
- **strat_action:**
  - `phaseId`, `slotId`
  - `kind` (`move`, `throw`, `hold`, `note`)
  - `offsetMs` (Abstand zum Start der Phase)
  - `path` (Punktliste in Radar-Koordinaten, nur bei `move`)
  - `lineupId` (nur bei `throw`)
  - `note`

**Zeitablauf (Variante C):** Phasen sind der Standard. Jede Aktion hat
einen Versatz zur Phase. Eine Phase darf zusätzlich eine feste Rundenzeit
tragen. Ohne Rundenzeit startet die Phase beim Abspielen auf Knopfdruck
(„Go"-Call).

**Verweis statt Kopie:** Eine `throw`-Aktion verweist auf ein Lineup. Wird
das Lineup verbessert, sehen es alle Taktiken. Wird ein Lineup entfernt,
bleibt die Aktion erhalten und zeigt „Lineup nicht mehr verfügbar".

### 5.4 Community (Phase 3)

- **vote:** `userId`, `lineupId`, `value` (+1 oder −1), eindeutig pro Paar.
- **favorite:** `userId`, `lineupId`.
- **comment:** `lineupId`, `userId`, `body`, `parentId`.
- **report:** `targetType`, `targetId`, `reporterId`, `reason`, `status`.

## 6. Rechte

| Aktion | Wer |
|---|---|
| Team-Lineup lesen | Mitglieder des Teams |
| Team-Lineup anlegen oder ändern | Mitglieder; Ändern nur Ersteller, Captain, Owner |
| Taktik anlegen oder ändern | Captain und Owner |
| Taktik lesen und abspielen | Mitglieder |
| Mitglieder einladen oder entfernen | Captain und Owner |
| Team löschen, Owner übertragen | Owner |
| Öffentliches Lineup lesen | alle, auch ohne Login |
| Voten, favorisieren, kommentieren, melden | angemeldete Nutzer |
| Inhalte entfernen | Moderator und Admin, nur über `removedAt` |

Jede Server Action prüft die Rechte serverseitig. Der Client liefert nie
Rollen oder Team-Zugehörigkeit.

## 7. Oberfläche

### 7.1 Seiten in Phase 1 und 2

- **Start:** Kurze Erklärung, Steam-Login.
- **Team-Übersicht:** Mitglieder, letzte Lineups, letzte Taktiken.
- **Lineup-Bibliothek:** Filter nach Map, Seite, Granatentyp, Wurfart.
  Textsuche. Zwei Ansichten: Liste und Radar mit Pins.
- **Lineup-Detail:** Bilder, Wurfart, Kopieren-Button, Linie von Wurf- zu
  Landepunkt auf dem Radar.
- **Lineup-Formular:** `getpos` einfügen, Landepunkt setzen, Bilder laden.
- **Taktik-Liste:** Filter nach Map und Seite.
- **Taktik-Editor und -Player:** siehe 7.2.
- **Einladung annehmen**, **Team-Einstellungen**, **Rechtstexte**.

### 7.2 Taktik-Editor

- Links die Karte (SVG über dem Radarbild). Rechts die Zeitleiste mit fünf
  Spuren, eine pro Spieler, unterteilt in Phasen.
- Der Captain zeichnet Laufwege als Punktfolge und setzt Aktionen auf die
  Zeitleiste. Für eine Granate wählt er ein Lineup aus der Bibliothek.
- **Abspielen:** Start, Pause, Phase vor und zurück. Marker bewegen sich
  entlang der Laufwege. Eine Granate erscheint zum Wurfzeitpunkt als Linie
  zum Landepunkt.
- **Meine Sicht:** Ein Schalter hebt die eigene Spur hervor und zeigt eine
  Liste „Deine Aufgaben" mit Zeitpunkt und Link zum Lineup.
- Speichern erfolgt ausdrücklich per Knopf. Bei gleichzeitiger Änderung
  durch zwei Personen gewinnt nicht stillschweigend der Letzte: Die App
  vergleicht `updatedAt` und meldet den Konflikt.
- Bei `prefers-reduced-motion` springen Marker von Schritt zu Schritt.

## 8. Free und Premium

| Funktion | Free | Premium |
|---|---|---|
| Lineups, Taktiken, Teams, Community | ja | ja |
| Kopieren-Button für `setpos` | ja | ja |
| Zuschauer-Server (Bot wirft in Schleife) | nein | ja |

Der Ein-Klick-Start des Spiels mit Koordinaten ist nicht zugesagt
(**Spike S3**). Limits für Free (z. B. Anzahl Teams) legen wir erst fest,
wenn es Nutzungsdaten gibt.

## 9. Gameserver (Phase 4, Rahmen)

- CS2-Server als Pods im K3s-Cluster. Ein kleiner vorgewärmter Pool pro
  beliebter Map, seltene Maps bei Bedarf. Spieldateien auf einem
  gemeinsamen Volume.
- Eigenes CounterStrikeSharp-Plugin (C#). Es holt das Lineup per REST von
  der App, setzt den Beitretenden in den Zuschauermodus, richtet die Kamera
  auf einen Bot und lässt den Bot den Wurf in Schleife ausführen.
- Die App erzeugt einen Link `steam://connect/IP:PORT`.
- Kostenbremse: Zeitlimit pro Sitzung, ein Server pro Nutzer gleichzeitig.
- Gameserver-Einträge im DNS immer „nur DNS", nie über einen Web-Proxy.

**Vor Phase 4 zu klären:** Spike S4 (Link, Zuschauer-Zwang und Bot-Wurf im
aktuellen CS2), Spike S5 (Startzeit eines Pods mit fertigen Spieldateien),
Valves Regeln für Community-Server, Zahlungsanbieter und Abo-Recht.

## 10. Fehlerbehandlung

- Ungültige `getpos`-Eingabe: Meldung am Feld, Formular bleibt erhalten.
- Koordinaten außerhalb der Map: Warnung, Speichern bleibt möglich.
- Upload zu groß oder falscher Typ: Ablehnung vor dem Speichern.
- Speicher nicht erreichbar: Lineup wird nicht halb angelegt (Datensatz
  und Medien in einer Transaktion mit Status `pending`).
- Abgelaufene oder aufgebrauchte Einladung: eigene Seite mit Erklärung.
- Steam nicht erreichbar: Login-Seite zeigt den Fehler, kein Endlos-Redirect.
- Fehlende Rechte: 404 für fremde private Inhalte, nicht 403.

## 11. Tests

- **Unit (Vitest):** `getpos`-Parser, Koordinaten-Umrechnung,
  Rechteprüfung, Zeitablauf-Berechnung (Reihenfolge und Zeitpunkte aller
  Aktionen einer Taktik), Zod-Schemas.
- **E2E (Playwright mit axe):** Login mit simuliertem Steam, Team gründen,
  Einladung annehmen, Lineup anlegen, Taktik anlegen und abspielen,
  Zugriff auf fremdes Team wird verweigert.
- **Gates:** `lint`, `typecheck`, Unit und E2E grün. Rechtstexte ohne
  Platzhalter.

## 12. Recht und Betrieb

- Impressum und Datenschutzerklärung vor dem ersten öffentlichen Zugang.
- Nutzungsregeln und Meldeweg vor Phase 3 (DSA Art. 16/17, wie Codingheim).
- Map-Radarbilder stammen aus dem Spiel. Die Nutzung ist bei vergleichbaren
  Seiten üblich, rechtlich aber nicht geprüft.
- Deployment wie Codingheim: Image bauen, `db:migrate` vor dem Start,
  Stage im Tailnet, Produktion hinter BunkerWeb und Caddy.

## 13. Offene Punkte

| Nr. | Frage | Stand |
|---|---|---|
| S1 | Steam OpenID 2.0 mit Better Auth | gelöst: Plugin `better-auth-steam`, Live-Test in Phase 1 |
| S2 | Wahl des S3-Speichers | entschieden: Hetzner Object Storage, lokal Garage |
| S3 | Ein-Klick-Start mit Koordinaten | offen, optional |
| S4 | Zuschauer-Ablauf im aktuellen CS2 | offen, blockiert Phase 4 |
| S5 | Startzeit der Gameserver-Pods | offen, blockiert Phase 4 |
| O1 | Domain | Name steht; Domain kauft David (blockiert Produktion, nicht Stage) |
| O2 | Sprache der Oberfläche | entschieden: Deutsch und Englisch |
| O3 | Start-Auswahl der Maps | entschieden: Active-Duty-Pool |
| O4 | Steam-Web-API-Key | David legt ihn an (steamcommunity.com/dev/apikey), Ablage in 1Password |
