<!-- Quelle: jonas59075/infra docs/governance/KI-REGELN.md · Stand 30.11.2026 · sha256 8eb98853e1754f34cfdc513fee525150851103caa10ea695f97952bb46de5948 · Kopie, nicht hier ändern (GOV-1) -->
# KI-Arbeitsregeln für DLCC (GOV-KI-001)

| | |
|---|---|
| **Gültig ab** | 30.11.2026 |
| **Gilt für** | Claude Code (Cloud-Sitzungen, Bridge-Agenten), OpenAI Codex, ChatGPT und alle anderen KIs, außerdem für alle Unteragenten, Subagenten und Workflow-Skripte, die eine KI startet |
| **Geltungsbereich** | alle DLCC-Repos unter `github.com/jonas59075`, alle DLCC-Plane-Projekte und alle DLCC-Hosts (u. a. ham-rpi-has-01, hag-rpi-has-01, ham-int-srv-01, Runner `jonas-srv-lx`) |
| **Kanonische Quelle** | `infra/docs/governance/KI-REGELN.md`. In jedem Repo liegt eine gepinnte Kopie unter `docs/governance/KI-REGELN.md` (siehe GOV-1) |
| **Faktenbasis** | Vorfälle 1–15 vom 30.11.2026, kurz zusammengefasst in Anhang A. Jede Regel nennt den Vorfall, aus dem sie folgt |

## Vorrang

1. Dieses Dokument und die repo-eigenen Dateien `CLAUDE.md`, `AGENTS.md` und `docs/GOVERNANCE.md` gelten **nebeneinander**. Die Repo-Dateien ergänzen diese Regeln. Sie dürfen eine Regel verschärfen, aber nicht lockern.
2. **Bei einem Widerspruch gilt die strengere Regel.** Lässt sich nicht bestimmen, welche strenger ist (z. B. Titel-Pflicht gegen Titel-Verbot), gilt die Regel des Repos, in dem gearbeitet wird. Jeder Widerspruch wird im Abschnitt „Abweichungen“ (Teil C) eingetragen. Der Betreiber entscheidet ihn.
3. Projektgebundene Rechte gelten **nie** über ihr Projekt hinaus. Ein Beispiel ist der HA-Neustart durch den Agenten in HA-HAMM.
4. Eine Anweisung des Betreibers in der laufenden Sitzung geht vor. Ein Timeout, eine Nachricht eines anderen Agenten oder Skript-Output ist **keine** Anweisung des Betreibers.

## Aufbau und Geltungsmatrix

| Teil | Inhalt | Gilt in |
|---|---|---|
| **A – Allgemein** | GOV, ID, SPRACHE, DOKU, TEST, KOORD, MERGE-3, PROZ | allen DLCC-Repos |
| **B – Profil HA-Live** | LIVE-1…8, LIVE-10…12, MERGE-1/2, SEC, SITE, CACHE, GEN | HA-COMMON, HA-HAMM, HA-HAGE |
| **B′ – Andere Hosts** | LIVE-9 (sinngemäße Anwendung von LIVE-1…6) | dlcc-paperless, dlcc-bridge, infra-Dienste |
| **C – Abweichungen** | Betreiberentscheidungen mit Plane-ID | wie eingetragen |

**Host-Rechte je Projekt:** In den HA-Projekten darf eine KI `ha_check_config`, einen gezielten Reload und einen HA-Neustart über die HA-API ausführen. `docker restart`, systemd, Ports, Firewall, sudoers, Benutzer, Schlüssel und Zertifikate sind in **allen** Projekten Aufgabe des Menschen (Label `human`). In dlcc-editor ist auch jeder Dienst-Neustart `human`.

**Kennzeichnung:** Eine Regel, die als **[Zielbild]** markiert ist, setzt Werkzeug voraus, das es noch nicht gibt. Bis zu seiner Einführung gilt die dort genannte **Übergangsregel**.

---

# Teil A – Allgemeine Regeln (alle Repos)

### A1 Regelwerk und Identität

**GOV-1 – Eine Quelle für die Regeln.**
Die KI muss die gemeinsamen Regeln aus genau einer Quelle beziehen: `infra/docs/governance/KI-REGELN.md`. In jedem Repo liegt eine gepinnte Kopie unter `docs/governance/KI-REGELN.md` mit der Kopfzeile `Quelle: infra@<sha> · sha256 <hash>`. `CLAUDE.md` und `AGENTS.md` müssen in den ersten 10 Zeilen auf diese Kopie verweisen und den gültigen Teil nennen (A bzw. A+B).
*Begründung:* Vorfall 15. Die Regeln liegen verstreut, Codex liest nur `AGENTS.md`, ChatGPT hat keinen Lesemechanismus, und Cloud-Sitzungen sehen nur ihre eigenen Repos.
*Prüfung:* `head -10 CLAUDE.md AGENTS.md | grep -c 'docs/governance/KI-REGELN.md'` ergibt mindestens 1 je vorhandener Datei. Die sha256 der Kopie ist gleich der Quelle. **[Zielbild]** Ein infra-Job auf `jonas-srv-lx` prüft das über alle Repos. *Übergang:* Weichen zwei Kopien voneinander ab, gilt die infra-Fassung.

**ID-1 – Keine erfundenen Kennungen.**
Plane-IDs, PR-Nummern, Commit-SHAs, Actions-Lauf-IDs und Dateinamen darf die KI nur nennen, wenn sie in derselben Sitzung abgefragt wurden (`retrieve_work_item_by_identifier`, `gh pr view`, `git rev-parse`, `gh run view`, `ls`/`test -e`) oder vom Betreiber stammen. Ohne bestätigte ID steht `ohne-Task`, und es entsteht kein Commit nach `main`. Pflichtorte der Plane-ID sind der Branch `<type>/<PROJ>-<n>-<slug>`, der PR-Titel mit `<PROJ>-<n>` und der Commit-Trailer `Plane: <PROJ>-<n>`. Im Commit-Betreff richtet sich die ID nach der Repo-Regel.
*Begründung:* Vorfall 11. Die ID HA-380 war erfunden. Außerdem gelten „Kein Task ohne Plane-ID“ (dlcc-editor) und „Produktcode nur mit Task“ (dlcc-atoll §8).
*Prüfung:* Ein Regex-Check auf PR-Ebene prüft Branch, PR-Titel und Trailer in `origin/main..HEAD` ohne Merge-Commits. Die Existenz der ID in Plane prüft nur der Self-hosted-Runner, weil GitHub-gehostete Runner Plane nicht erreichen. Dateinamen und SHAs in der Doku prüft der Reviewer stichprobenartig.

**SPRACHE-1 – Deutsch an den Betreiber.**
Alle Ausgaben an den Betreiber müssen Deutsch sein: Chat-Antworten, Zwischenmeldungen, Rückfragen, PR-Titel und PR-Body, Plane-Kommentare und Doku. Das gilt auch für Unteragenten und Workflow-Skripte. Ausgenommen sind Bezeichner, Befehle, Code-Blöcke und wörtlich zitierte Log- oder Fehlermeldungen. Für Commit-Texte und Code-Kommentare gilt bis zur Betreiberentscheidung (Offen O-2) die Repo-Regel.
*Begründung:* Vorfall 10. Der Betreiber verlangt ausnahmslos Deutsch, und englische Zwischenmeldungen haben mehrfach Ärger verursacht.
*Prüfung:* Im Review werden PR-Titel, PR-Body und Plane-Kommentare geprüft. Ein englischer Fließtextabsatz außerhalb von Code und Zitaten ist ein Verstoß. Für Chat-Zwischenmeldungen gibt es **keine** automatische Prüfung. Ein Verstoß dort wird über eine Meldung des Betreibers erfasst und am Task vermerkt.

### A2 Doku und Tests

**DOKU-1 – Doku zweigleisig, Nachweis statt Behauptung.**
Jeder Task, der Verhalten ändert, muss im selben Task mindestens eine Markdown-Datei unter `docs/` aktualisieren. Sie enthält Ausgangslage, Vorgehen, Ergebnis, Nachweis und Rückweg, bei Live-Änderungen zusätzlich die `main`-SHA und den Snapshot-Pfad. Am Plane-Task steht ein Kommentar mit Befehl und Ausgabe. Plane-Pages entstehen **nur** nach dem Merge über `push-docs-orm.py`. Die KI legt sie nie direkt an, auch nicht unter Zeitdruck. Bis zum ORM-Lauf genügt ein Plane-Kommentar mit Link auf die Repo-Datei bzw. den PR. Tagesberichte über mehrere Tasks liegen in `docs/handover/` (infra: `docs/session-handovers/`) und verlinken die Einzeltasks.
*Begründung:* Vorfall 14. Dazu kommen dlcc-editor DoD 7 und HA-HAMM Regel 5. Die Codex-Änderungen aus Vorfall 1 hatten gar keine Doku.
*Prüfung:* Bei Done enthält die Dateiliste der PRs des Tasks mindestens eine Datei unter `docs/`. Der Task-Kommentar enthält einen Code-Block mit Befehl und Ausgabe. Nach dem nächsten ORM-Lauf existiert die Plane-Page.

**TEST-1 – Tests nie abschwächen, Rotmenge darf nicht wachsen.**
Die KI darf Tests nie löschen, neu überspringen (`skip`, `todo`, `xfail`, `test.skip`) oder in ihrer Prüflogik abschwächen. Erwartungswerte (Zählungen, gepinnte Versionen, Fingerabdrücke) ändert sie nur bei einer bewussten Änderung, mit dem Kommentar `<Plane-ID>: <Grund>` direkt an der Zeile. Die Menge der roten Tests darf durch einen PR nicht wachsen. Maßstab ist `tests/BEKANNT-ROT.txt` je Repo im Format `<runner>|<id>  # <Plane-ID>: <Grund>`. Neue Einträge sind nur mit eigener Plane-ID und Reviewer-Bestätigung zulässig. Grün gewordene Einträge werden gestrichen.
*Begründung:* Vorfall 12. Die Manifest-Zählung ging von 130 auf 134. Vorbestehend rot sind `test_shutter_plans … after_sunset` und zwei Radiator-Browsertests. Ohne Basisliste lässt sich ein neuer Fehler hinter diesen Rotfällen verstecken.
*Prüfung:* `git diff origin/main -- tests/` zeigt keine entfernten Testfunktionen und keine neuen Skip-Marker. Jede geänderte Erwartung trägt einen ID-Kommentar. `pytest --collect-only -q` läuft fehlerfrei. **[Zielbild]** `scripts/test_gegen_basis.py` fährt die Suite einmal (JUnit) und ist rot bei Fehlschlägen außerhalb der Liste. *Übergang:* Solange `BEKANNT-ROT.txt` fehlt, legt die KI am Task die Rotliste von `origin/main` und die Rotliste des Branches vor. Die zweite muss eine Teilmenge der ersten sein. Die Anlage der Datei verifiziert die Rotfälle per Lauf und übernimmt sie nicht ungeprüft aus der Faktenbasis.

### A3 Koordination mehrerer KIs

**KOORD-1 – Schreibsperre vor dem ersten Schreiben.**
Vor dem ersten Schreibzugriff auf einen Live-Host muss die KI dort atomar eine Sperre setzen: `sudo -n mkdir /share/backups/.deploy-lock`. Darin liegt eine Datei `owner` mit KI, Sitzung, Plane-ID, Start, geplantem Ende und Token. Die Sperre gilt je Host. Am Task wird sie gespiegelt: `SPERRE <Host> · <Dateiliste> · <KI/Sitzung> · <Start>`, nach dem Readback oder Rückbau `SPERRE frei`. Für Repo-Dateien ersetzt der Abgleich offener PRs die Sperre: `gh pr list --state open --json number,files`. Bei einer Überschneidung schreibt die KI nicht, sondern kommentiert den Konflikt. Eine verwaiste Sperre (älter als 2 h, kein aktiver Eigentümer) darf nur brechen, wer vorher am Task `[<KI>] Sperre gebrochen: <owner-Inhalt>` kommentiert und den Betreiber benachrichtigt hat.
*Begründung:* Vorfälle 1 und 15. Codex und Claude haben dieselben 14 Module unabhängig voneinander geändert. Ein Plane-Kommentar ist nicht atomar, und Codex hat eventuell keinen Plane-Zugang.
*Prüfung:* Zu jedem Deploy-Log gibt es eine vorausgehende SPERRE und ein späteres `frei`. Ein zweites `mkdir` schlägt technisch fehl. Die PR-Abgleichsausgabe steht im Task.

**KOORD-2 – Rebase und Live-Hash vor Push und Deploy.**
Vor dem Push und vor dem Deploy führt die KI `git fetch origin main && git rebase origin/main` aus. Danach prüft sie den Live-Hash der Zieldateien erneut gegen den Stand bei Arbeitsbeginn. Hat sich `main` oder Live bewegt, laufen Drift und Zusammenführung (LIVE-4, MERGE-1/2) erneut.
*Begründung:* Vorfälle 1 und 2 sowie dlcc-atoll §2. Parallele Stände haben sich gegenseitig überschrieben.
*Prüfung:* Der PR enthält die Live-sha256 bei Beginn und vor dem Push. Beide sind gleich, oder ein Rückführungslauf ist verlinkt.

**KOORD-3 – Zuordnung jeder Arbeit zu einer KI. Reine Vorschlags-KIs.**
Jeder KI-Commit trägt den Trailer `KI: <Claude Code|Codex|ChatGPT|…>`. Jeder Plane-Kommentar einer KI beginnt mit `[<KI>]`. Die Bridge setzt den Trailer für ihre Läufe selbst. KIs ohne Repo- und Plane-Zugang (ChatGPT) liefern **nur Vorschläge**. Eine KI mit Task bringt sie per PR ein und kennzeichnet sie mit `Vorschlag: ChatGPT`. Solche KIs schreiben nie live und nie nach `main`.
*Begründung:* Vorfall 1. Wer was wann live geändert hatte, ließ sich nur aus Dateinamen rekonstruieren.
*Prüfung:* Ein CI-Check auf PR-Ebene über `<base-sha>..<head-sha>` ohne Merges prüft: Jeder Commit mit KI-Kennung (Co-Authored-By oder Bridge-Autor) trägt `KI:`. Das Reflog (`@{1}`) wird nicht verwendet, weil es im CI-Klon nicht existiert.

**KOORD-4 – Übergabe am Sitzungsende.**
Am Sitzungsende oder bei Abbruch schreibt die KI den Kommentar `[<KI>] Übergabe` an den Task. Er enthält Branch, PR, `main`-SHA, Live-sha256, rote Tests, offene Punkte und den nächsten Schritt. Eigene Sperren hebt sie auf, außer im Fall LIVE-6 (halber Stand). Ein Timeout ist weder Freigabe noch Abschluss.
*Begründung:* Vorfall 9 sowie HA-HAMM DoD 5. Ohne Übergabe bleiben gemergte, aber nicht deployte Stände unsichtbar.
*Prüfung:* Jede Sitzung mit Task-Bezug endet mit einem Übergabe-Kommentar, oder der Task steht auf Done mit Readback nach LIVE-7.

**KOORD-5 – Unteragenten haben keine eigenen Rechte.**
Unteragenten, Subagenten und Workflow-Skripte unterliegen denselben Regeln wie die startende KI. Sie bekommen **keine** Live-Schreibrechte, keine Merge-Rechte und keine Plane-Statuswechsel. Diese Schritte führt nur die startende, am Task benannte Sitzung aus. Ergebnisse von Unteragenten sind Vorschläge, und die startende KI prüft sie vor der Übernahme.
*Begründung:* Vorfall 15. Ohne diese Regel entsteht über Unteragenten ein Schreibweg an Sperre und Nachweis vorbei.
*Prüfung:* Deploy-Logs und Plane-Kommentare nennen als Ausführende nur die am Task benannte Sitzung. In Workflow-Skripten außerhalb freigegebener Deploy-Skripte ergibt `grep -nE 'tee|write_file|ha_config_set'` keinen Treffer.

### A4 Merge und Laufzeit

**MERGE-3 – Eine KI merged nur unter fünf Bedingungen.**
Die KI darf nur mergen, wenn alle fünf Bedingungen erfüllt sind:
1. Es liegt ein ausdrücklicher Merge-Auftrag des Betreibers in der Sitzung oder am Task vor. Er wird nicht aus Formulierungen wie „mach fertig“ abgeleitet.
2. Das Repo hat Branch-Schutz mit Pflicht-Checks und `enforce_admins`.
3. Alle Pflicht-Checks sind auf der unmittelbar vorher abgefragten Head-SHA grün.
4. Es gibt keine überlappende Sperre und keinen überlappenden offenen PR, und der Rebase ist aktuell.
5. Die Nachweise nach TEST-1 und DOKU-1 stehen im PR-Body.

In einem Repo ohne Branch-Schutz (heute HA-HAGE) merged keine KI. Die KI bereitet den PR vor, und der Betreiber merged. „Merge im Erfolgsfall“ enthält einen Deploy-Auftrag nur dort, wo das Repo den Agenten-Deploy regelt (HA-HAMM).
*Begründung:* Vorfall 13. Ohne erzwungene Pflicht-Checks bescheinigt sich die KI den „Erfolg“ selbst.
*Prüfung:* `gh api repos/<owner>/<repo>/branches/main/protection` liefert vor dem KI-Merge Pflicht-Checks und `enforce_admins=true`. Die Ausgabe von `gh pr view --json headRefOid,statusCheckRollup` steht vor dem Merge am Task.

**PROZ-1 – Keine Live-Deploys in budgetierten Bridge-Läufen.**
Live-Deploys, Rückführungen und Break-Glass laufen nie in budgetierten Bridge-Läufen (600 s Coder, 300 s Reviewer/Tester). Sie laufen nur in einer interaktiven Sitzung, in der der Betreiber erreichbar ist, oder über Weg B (infra-Actions) ohne Agentenbudget. Ein Bridge-Lauf endet bei Live-Wirkung mit PR, Übergabe und `DEPLOY OFFEN <Standort>: Bridge-Lauf → <Adressat>`. Der Browser-Nachweis bei 390 und 1280 px ist nur Pflicht, wenn der Deploy `/config/www`, Dashboards oder Lovelace-Ressourcen ändert. Sonst genügt ein Nachweis über Entität oder Trace.
*Begründung:* Vorfall 9 und dlcc-atoll §9. Ein abgebrochener Lauf hinterlässt einen halben Stand ohne Übergabe.
*Prüfung:* Kein DEPLOYT-Kommentar trägt eine Bridge-Lauf-ID. Jeder Deploy-Kommentar nennt eine interaktive Sitzung oder eine Actions-Lauf-ID.

---

# Teil B – Profil HA-Live (HA-COMMON, HA-HAMM, HA-HAGE)

### B1 Repo und Live

**LIVE-1 – Einbahnstraße Repo → Host.**
Die KI darf eine Datei auf einem HA-Host (ham-rpi-has-01, hag-rpi-has-01) nur schreiben, wenn sie byte-gleich aus einem Commit auf **`origin/main`** des zuständigen Repos stammt. Ein offener PR genügt nicht. Gemeinsame Module stammen aus HA-COMMON und laufen über Manifest bzw. Lock ins Standort-Repo.
- **Repo-first** ist alles, was als Datei übertragen wird: `/config/www/**`, `configuration.yaml`, `config/packages/**`, `config/dashboards/**`, `config/blueprints/**`, generierte Dateien und Skripte.
- **Host-first** bleiben nur Objekte, die HA in `.storage` hält: Helper, Bereiche, Etagen, Labels, Umbenennungen, Storage-Dashboards und Integrationseinträge. Sie werden per MCP geändert. Statt eines Spiegel-PRs steht am Task ein Kommentar mit Objekt-ID, Vorher/Nachher und MCP-Aufruf.
- **Mischfall:** Hat ein Host-first-Objekt eine YAML-Darstellung im Repo, gilt Repo-first. Bis dahin ist ein Spiegel-PR innerhalb von 24 h Pflicht.

Einzige Ausnahme ist LIVE-8.
*Begründung:* Vorfall 1. Codex hat 14 gemeinsame Module ohne Commit live geändert, und ein Repo-Deploy hätte sie stillschweigend überschrieben.
*Prüfung:* Je Zieldatei gilt `sudo -n sha256sum /config/<ziel>` gleich `git show <main-sha>:<pfad> | sha256sum`. Die Tabelle (Repo-Pfad, Live-Pfad, `main`-SHA, sha256) steht am Task. In Hage kommt die Zuordnung aus dem Lock (`ha-common.lock.json` bzw. `ha-zuhause-ui.lock.json`). **Hamm hat derzeit keinen Lock.** Dort steht die Zuordnung bis zur Lock-Einführung je Datei explizit im Task.

**LIVE-2 – Preflight vor jedem schreibenden Deploy.**
Vor Sperre und Snapshot prüft die KI vier Punkte:
1. SSH über Weg A antwortet innerhalb von 15 s auf `true`.
2. `sudo -n true` ist erfolgreich.
3. `df -B1 /share` zeigt mindestens 3× Snapshotgröße und mindestens 1 GiB frei.
4. `ha_check_config` ist schon vorher valid.

Scheitert Punkt 1 oder 2 zweimal, wechselt die KI **vor** dem ersten Schreibzugriff vollständig auf Weg B, oder sie bricht mit `DEPLOY OFFEN` ab.
*Begründung:* Vorfall 9. Die MCP-Shell lief mehrfach in Zeitüberschreitungen.
*Prüfung:* Das Deploy-Log beginnt mit einem Preflight-Block (vier Ergebniszeilen mit Zeitstempel). Der erste Schreibzeitstempel liegt danach.

**LIVE-3 – Snapshot vor dem ersten Schreiben.**
Die KI legt `/share/backups/<anlass>-<plane-id>-<JJJJMMTT-HHMM>.tgz` an (root:root, 0600). Gepackt wird per expliziter Dateiliste (`tar czf … -T <liste>`), nie mit `tar /config`. Die Liste umfasst `/config/www`, `configuration.yaml`, alle Zieldateien und bei Paketänderungen das betroffene Paketverzeichnis. **Nie** hinein gehören `secrets.yaml`, `.storage/`, `*.db*`, `*.log*`, `.cloud/`, `deps/`, `tts/` und `backups/`. Pfad, sha256, Größe und der fertige Restore-Befehl stehen im Task. Snapshots kommen nie ins Git. Eine KI löscht nie einen Snapshot.
*Begründung:* Vorfall 1. Nur `/share/backups/live-config-codex-stand-20261130.tgz` hat den Codex-Stand gerettet.
*Prüfung:* `sudo -n tar tzf <snapshot>` listet jede Zieldatei und ergibt keinen Treffer für `secrets.yaml|\.storage/`. Die mtime liegt vor dem ersten Schreibvorgang. `git ls-files '*.tgz'` ist leer.

**LIVE-4 – Driftvergleich vor dem Deploy, Drift nie überschreiben.**
Vor jedem schreibenden Deploy vergleicht die KI Live mit dem zuletzt deployten Repo-Stand. Der Vergleich umfasst alle Zieldateien und die **aktive Importhülle**: Ressourcen aus `configuration.yaml` und Lovelace samt transitiver Importe. Eine abweichende oder in der Hülle unbekannte Datei sperrt den Deploy für die betroffene Importkette. Dann läuft zuerst P-RÜCK. Unbekannte Dateien **außerhalb** der Hülle sperren nicht. Sie werden als Altlast gelistet (LIVE-10).
*Begründung:* Vorfälle 1 und 2. Live war schon vor Codex weiter als `main` (`shutterEstimate`, Lampen-Farbdialog, Raumraster-Signatur, Positionsnamen).
*Prüfung:* Die Driftliste steht im Task (Datei, in Hülle ja/nein, sha256 Live, sha256 Repo, gleich/abweichend/unbekannt). Auf Dateien mit Status „abweichend“ oder „unbekannt in Hülle“ gibt es keinen Upload, bevor ein Rückführungs-PR gemergt ist.

**LIVE-5 – Nur zwei Zugangswege.**
Schreibende Host-Zugriffe laufen nur über einen von zwei Wegen:
- **Weg A:** MCP-Shell auf ham-int-srv-01 → Paramiko mit `RejectPolicy` und gefilterter `known_hosts` → `sudo -n`.
  - Für Hage (hag-rpi-has-01, Tailscale 100.124.147.84) gilt der Host-Schlüssel aus `deploy-stage/ha-hage-areas-20261008/operator/ha_hage_hm_repair.py` (`connect()`), weil er nicht in `known_hosts` steht.
  - Den Zugang des SSH-Add-ons liefert die Supervisor-API. Das Token kommt nur aus dem Container `mcp-homeassistant-hag` und wird nie ausgegeben.
  - Erfolgreich verwendet am 30.11.2026 für HA-433.
- **Weg B:** infra-Actions → Runner `jonas-srv-lx`.

Inhalte gehen per stdin an `sudo -n tee <ziel> >/dev/null`. Nach Einführung von LIVE-11 gehen sie ausschließlich an den Wrapper `ha-deploy-put`. Verboten sind `AutoAddPolicy`, ungeprüfte Host-Keys, sudo-Heredocs, interaktives sudo, `scp`/`sftp` direkt nach `/config` und fremde Schlüssel. Schritte, die root, sudoers, Benutzer, Schlüssel, `docker restart`, Ports oder systemd brauchen, bekommen das Label `human` und werden nicht umgangen.
*Begründung:* Vorfall 9. Die MCP-Shell blockiert sudo-Heredocs, und `ssh` geht im Container nicht. Ohne festen Weg weichen KIs auf unsichere Abkürzungen aus.
*Prüfung:* Das Deploy-Log nennt Weg A oder B mit Aufrufzeit bzw. Lauf-ID. `git grep -nE 'AutoAddPolicy|sudo[^\n]*<<' -- scripts/ .github/` ist leer.

**LIVE-6 – Kein halber Stand nach einem Abbruch.**
Bricht ein Deploy ab, liest die KI zuerst den Ist-Stand der Zieldateien (sha256). Für Schreibversuche hat sie höchstens zwei Wiederholungen. Danach setzt sie vollständig über Weg B fort, oder sie spielt alle schon geschriebenen Zieldateien aus dem Snapshot zurück. Ist eine Importkette nur teilweise umgestellt, hat der Rückbau Vorrang. Ist weder Fortsetzen noch Rückbau möglich, setzt die KI sofort `DEPLOY OFFEN <Standort>: halber Stand, Restore-Befehl <…> → Betreiber` mit Priorität urgent und lässt die Sperre bewusst stehen. Hat die KI einen Ausfall selbst verursacht, darf sie ohne Freigabe einen bekannten Stand (Snapshot oder `main`) zurückspielen. Das ist kein Break-Glass.
*Begründung:* Vorfälle 6 und 9. Ein Abbruch mitten in einer Importkette bricht das Frontend.
*Prüfung:* Im Task steht eine sha256-Tabelle „gleich Snapshot“ oder ein vollständiger Readback nach LIVE-7, jeweils mit `ha_check_config` valid. Andernfalls steht dort ein DEPLOY-OFFEN-Kommentar mit Restore-Befehl.

**LIVE-7 – Ein Merge ist kein Deploy.**
Nach jedem Merge mit Live-Wirkung setzt die zuständige KI je Zielstandort genau einen Status. Zielstandorte sind die im Abschnitt „Wo“ des Tasks genannten. Zuständig ist die KI des Tasks, auch wenn der Betreiber gemergt hat.
- `DEPLOYT <Standort>` mit `main`-SHA, sha256-Tabelle „Host gleich Repo“, `ha_check_config` valid, gezieltem Reload bzw. Neustart und fachlichem Nachweis (Entität, Trace oder Browser mit Pfad und Zeit), oder
- `DEPLOY OFFEN <Standort>: <Grund> → <Adressat>`. Der Task steht dann auf `Waiting`.

Done ist erst zulässig, wenn alle Zielstandorte DEPLOYT sind. Kommt ein Standort erst durch eine spätere Betreiberentscheidung hinzu, bekommt er einen eigenen Task. Die nächste Sitzung an einem Task mit `DEPLOY OFFEN` beginnt mit dem Deploy, bevor sie Neues baut.
*Begründung:* Vorfall 13. HA-HAGE#6 ist gemergt, aber nicht live, und dlcc-paperless #390 ist gemergt, aber nicht deployt.
*Prüfung:* Für jeden gemergten PR mit Dateien unter `config/` gibt es innerhalb von 24 h einen DEPLOYT- oder DEPLOY-OFFEN-Kommentar. Ein Task in Done ohne DEPLOYT je Zielstandort ist ein Verstoß.

**LIVE-8 – Break-Glass nur bei Produktionsausfall und nur auf Freigabe.**
Eine Live-Änderung ohne gemergten Commit ist nur in einem der folgenden Fälle zulässig:
- **B1:** HA ist nicht erreichbar oder startet nicht.
- **B2:** Die Startseite lädt im frischen Profil nicht oder zeigt „Konfigurationsfehler“.
- **B3:** Eine sicherheitsrelevante Fehlschaltung läuft oder droht (Bewässerung, Heizung/Frost, Rollläden bei Sturm- oder Sperrlage, Tür/Klingel/Kamera, Rauch-/Wassermelder), oder eine SEC-1-Prüfung fehlt live bei offenem Schaltweg.
- **B4:** Eine Automation mit Schadensrisiko lässt sich per MCP nicht deaktivieren.

Ein Drift-Fund ist **nie** ein Break-Glass-Anlass. Auslösen darf es nur der Betreiber. Eine KI handelt nur nach der schriftlichen Freigabe `Break-Glass freigegeben: <B-Nr>` in derselben Sitzung. Vor dem Eingriff sichert sie immer die berührten Dateien (`sudo -n cp -p <datei> /share/backups/bg-<JJJJMMTT-HHMM>/`). Der volle Snapshot nach LIVE-3 ist Pflicht, wenn er in weniger als 2 Minuten machbar ist, sonst wird das begründet. Innerhalb von 24 h folgen ein Task mit Label `break-glass` (B-Nr, Freigabezitat, Diff, Sicherungspfad, sha256) und ein Rückführungs-PR. Mehr als 2 Fälle im Monat je Projekt oder mehr als 4 gesamt lösen eine Regelprüfung aus.
*Begründung:* Vorfall 1 und dlcc-editor GOVERNANCE §1. Ohne enge Grenzen wird Break-Glass zum Freibrief für den Live-first-Weg.
*Prüfung:* Jede Live-Datei ohne Lock- oder `main`-Treffer, die nach dem Stichtag-Inventar (Offen O-9) entstanden ist, hat einen break-glass- oder Drift-Task. Der PR liegt höchstens 24 h nach der Sicherung. Der Zähler kommt aus dem Plane-Labelfilter `break-glass`.

**LIVE-9 – Andere Hosts (dlcc-paperless, dlcc-bridge, infra-Dienste).**
LIVE-1 bis LIVE-7 gelten hier sinngemäß. Quelle ist `origin/main`, das Image trägt Tag **und** Digest, und vor dem Wechsel wird ein Snapshot der betroffenen Konfig-Dateien angelegt. An die Stelle von `ha_check_config` tritt der projektspezifische Konfig-Check (z. B. `docker compose config -q`). An die Stelle des Readbacks treten der laufende Image-Digest und der Healthcheck-Status. Braucht ein Schritt root, `docker restart` oder systemd, gilt `human` mit `DEPLOY OFFEN … → Betreiber`.
*Begründung:* Vorfall 13. dlcc-paperless #390 braucht root.
*Prüfung:* Der DEPLOYT-Kommentar zeigt „Digest laut Compose gleich laufendem Digest“ (`docker inspect`) und Healthcheck `healthy`. Andernfalls existiert ein human-Task.

**LIVE-10 – Altlasten nur gezielt entfernen.**
Die KI entfernt alte Dateien unter `/config/www` nur über einen eigenen Sammeltask, nie nebenbei im Deploy. Eine Datei darf weg, wenn drei Bedingungen erfüllt sind: (a) Sie liegt nicht in der aktiven Importhülle. (b) Sie war nachweislich seit mindestens 31 Tagen nicht mehr in der Hülle. (c) Sie steckt in einem Snapshot. Gelöscht wird per Einzelpfad, nie per Wildcard.
*Begründung:* Vorfall 6. Alte versionierte Dateien bleiben bewusst liegen, und ohne Inventar wächst `/config/www` unbegrenzt.
*Prüfung:* Am Task steht die Löschliste mit Datum „zuletzt in Hülle“ und Snapshot-Pfad. Danach liefern alle URLs der Hülle HTTP 200.

**LIVE-11 – Technischer Schreibriegel. [Zielbild, Einrichtung `human`]**
Auf jedem HA-Host schreibt nur der Benutzer `ha-deploy` unter `/config`. Sein Schlüssel trägt `from=` (ham-int-srv-01, jonas-srv-lx) und `restrict`. sudoers erlaubt ihm nur den Wrapper `/usr/local/sbin/ha-deploy-put <ziel> <sha256> <token>`. Der Wrapper prüft eine Positivliste der Zielpfade ohne `..`, gleicht die sha256 ab, prüft das Sperr-Token, schreibt atomar und protokolliert in `/share/backups/deploy.log`. Für Lesezugriffe gibt es `ha-deploy-read`. Ein pauschales `tee /config/www/*` in sudoers ist verboten, weil die Wildcard auch `../` zulässt. Kein anderer Benutzer hat NOPASSWD-sudo für Schreibzugriffe unter `/config`.
*Begründung:* Vorfall 1. Ohne Riegel bleibt LIVE-1 reine Disziplin, und der Weg, über den Codex geschrieben hat, besteht vermutlich weiter.
*Prüfung:* `sudo -n -l -U <benutzer>` zeigt für alle Login-Benutzer Schreibrechte unter `/config` nur für `ha-deploy` über den Wrapper. *Übergang:* LIVE-1 gilt als Disziplinregel, und LIVE-12 bzw. die manuelle Driftprüfung sind die einzige Kontrolle.

**LIVE-12 – Täglicher Drift-Job. [Zielbild, Einrichtung `human`]**
Ein infra-Actions-Lauf auf `jonas-srv-lx` prüft täglich und nur lesend je Standort: sha256 Live gegen Lock bzw. `main`, unbekannte Dateien in der aktiven Hülle und SEC-1-Muster. Funde werden gestuft:
- **S1** – eine Schutzprüfung fehlt: Task mit Label `security`, urgent.
- **S2** – Abweichung oder Unbekanntes in der Hülle: Task high, Deploy-Sperre auf die Kette.
- **S3** – Altlasten außerhalb der Hülle: Sammeltask low.

Je Standort und Stufe gibt es höchstens einen offenen Task, Folgefunde kommen als Kommentar dazu. Der Job räumt außerdem Snapshots auf: Je Standort bleiben mindestens die letzten 10, jeder mindestens 30 Tage. Snapshots, die ein offener Task referenziert, bleiben bis Done.
*Begründung:* Vorfall 1 blieb tagelang unbemerkt.
*Prüfung:* Der Lauf des Vortags existiert. Eine absichtlich veränderte Testdatei erzeugt am Folgetag einen S2-Task. *Übergang:* Die KI führt LIVE-4 bei jedem Deploy manuell aus. Keine KI räumt Snapshots auf.

### B2 Zusammenführung und Sicherheit

**MERGE-1 – Basis je Modul über die Abzweigung, nie über einen Zeitpunkt.**
Bei jeder Zusammenführung von Live- oder Fremd-KI-Ständen mit `main` bestimmt die KI die Basis je Modul. Basis ist der jüngste Commit aus `git log --follow -- <datei>` mit der minimalen Zahl von `main`-Zeilen, die im Fremdstand fehlen. Vorher werden Whitespace und `?v=` normalisiert. Ein Zeitpunkt wie „Live vor Codex“ ist als Basis verboten. Der Rückführungs-PR enthält als **ersten Commit den unveränderten Fremd- bzw. Live-Stand**, mit der sha256-Tabelle im Body. Dieser Commit wird vor Review und Merge nicht weggesquasht. Basis-, Fremd- und `main`-SHA stehen in `docs/merge/<plane-id>.json`.
*Begründung:* Vorfall 2. Mit falscher Basis wurden Live-Funktionen als „von main gelöscht“ verworfen und fielen erst als ReferenceError auf.
*Prüfung:* Die JSON-Datei listet je Modul Basis-SHA und Fehlzahl. Der Reviewer reproduziert eine Zeile, oder ein CI-Job rechnet alle nach. Der Rohstand-Commit ist vorhanden, und seine sha256-Werte stimmen mit dem Snapshot überein.

**MERGE-2 – Vollständigkeit in beide Richtungen.**
Nach jeder Zusammenführung erzeugt die KI zwei Listen: (a) die +Zeilen aus Basis→Fremd und (b) die +Zeilen aus Basis→`main`, die jeweils im Ergebnis fehlen. Sie werden als Multimenge verglichen, Leer- und Whitespace-Zeilen werden ignoriert und `?v=` normalisiert. Jede fehlende Zeile steht in `docs/merge/<plane-id>.json` unter `entfernt` mit Grund. Danach sind `npm test` und `npm run test:design` grün oder nur nach BEKANNT-ROT rot. Dass eine Zeile vorhanden ist, ersetzt keinen Browser-Test.
*Begründung:* Vorfälle 2 und 3. Live-Funktionen gingen verloren, und eine Schutzzeile aus `main` fehlte unbemerkt.
*Prüfung:* Die Skriptausgabe (**[Zielbild]** `scripts/merge_vollstaendigkeit.py` als CI-Job) hängt am Task, beide Listen sind leer oder begründet. Der Browser-Lauf zeigt keinen ReferenceError, TypeError oder SyntaxError. *Übergang:* `diff`/`comm` je Modul, Ausgabe am Task.

**SEC-1 – Schutzprüfungen aus main entfallen nie.**
Schutzprüfungen aus `main` haben bei jeder Zusammenführung Vorrang, auch wenn Live die Quelle ist. Die kanonische Liste ist `docs/security/SCHUTZPRUEFUNGEN.md` in HA-COMMON, je Eintrag mit Datei, Funktion, Muster und Test. Erster Eintrag ist der LIC/WSR-Schutz in `squareCommand` (ce5578f, `tests/lighting_raw_actuator_safety.test.mjs`). Fehlt eine Schutzprüfung live, meldet die KI einen Befund mit Label `security`.
*Begründung:* Vorfall 3. Hamm lief ohne Schutz gegen das Schalten roher Bewässerungsventile über Lichtnamen.
*Prüfung:* Der zugehörige Test ist grün. Nach dem Deploy holt die KI die Live-Datei (`sudo -n cat`) und weist nach, dass die Schutzzeile **innerhalb von `squareCommand`** steht. Ein bloßes `grep -c` genügt nicht, weil das Muster an mehreren Stellen vorkommt. **[Zielbild]** Der Schutztest läuft mit überschreibbarem Modulpfad direkt gegen die Live-Datei. *Übergang:* Solange die Liste fehlt, gilt der LIC/WSR-Eintrag als einziger Pflichteintrag.

**SITE-1 – Gemeinsames nur in HA-COMMON, Standortspezifisches nur in der Erweiterungsstelle.**
Gemeinsame Module ändert die KI nur in HA-COMMON. In die Standort-Repos und auf den Host gelangen sie nur über den gepinnten Sync (`scripts/sync_common.py` bzw. `sync_zuhause.py`). Sie importieren keine standortspezifischen Module statisch (Airfryer, AirGradient, Frigate o. Ä.). Standortfunktionen laufen nur über `zuhause-standort-erweiterungen.js`: COMMON liefert leere Standardfunktionen, der Standort liefert unter demselben Namen die echte Fassung.
*Begründung:* Vorfall 4. Live-Hamm-Fassungen gemeinsamer Module importierten Module, die es in Hage nicht gibt.
*Prüfung:* `node --test tests/manifest_import_closure.test.mjs` ist grün. `sync_common.py --check` zeigt keine Abweichung außer der Erweiterungsstelle. Für Hamm gilt das erst nach der Lock-Einführung. Bis dahin vergleicht die KI gegen den COMMON-Stand per `git show`.

**SITE-2 – Standortunterschiede nur mit Betreiberentscheidung.**
Funktionsunterschiede zwischen Hamm und Hage baut die KI nur nach einer dokumentierten Betreiberentscheidung ein (Plane-ID oder ADR). Ohne Entscheidung gilt Gleichstand. Die Stelle wird als `TBD-Rainer` markiert, und die KI fragt nach. Eine technische Weiche prüft eine Fähigkeit (Skript oder Entität vorhanden), nie den Standortnamen. An der Weiche steht `// Entscheidung: <Plane-ID>`. Ist eine Betreiberentscheidung während einer Zusammenführung offen, bleibt bis dahin der Live-Stand mit `TBD-Rainer` am Task.
*Begründung:* Vorfall 5. Die Heizmodus-Auswahl (HA-389) wurde erst still als Hamm-only eingebaut, dann entschied der Betreiber anders (HA-HAGE#6).
*Prüfung:* Im Review hat jede Fähigkeitsweiche einen Entscheidungskommentar mit existierender ID. Eine grep-Prüfung auf Standortkürzel ist ungeeignet, weil sie legitime Entitäts-IDs trifft.

### B3 Cache und generierte Dateien

**CACHE-1 – Jede Inhaltsänderung bekommt eine neue URL für die ganze Importkette.**
Eine schon unter `/local/` ausgelieferte URL (Datei plus Kennung) darf nie einen anderen Inhalt liefern, denn HA liefert sie mit `max-age=2678400` (31 Tage) aus. Jede Inhaltsänderung braucht eine neue URL für das Modul **und für alle Module, die es direkt oder transitiv importieren**, einschließlich der Ressource in `configuration.yaml` bzw. Lovelace. Alles wird im selben PR umgestellt.
- Mechanismus: Betreiberentscheidung (Offen O-1).
- **Übergang:** Neuer Dateiname `<name>.<plane-id>-<n>.js`, und im selben PR werden die Manifest-Targets aller Kettenglieder geändert. In Hamm (ohne Lock) steht die Zuordnung im Task.

*Begründung:* Vorfall 6. Eine unter gleichem Namen geänderte Datei führte 31 Tage lang zu „Konfigurationsfehler“, bis die ganze Kette neue Namen bekam.
*Prüfung:* Vor dem Upload ist `sudo -n test ! -e /config/www/<neu>` erfüllt. Nach dem Deploy verweist **in der aktiven Importhülle** kein Import mehr auf den alten Namen. Ein grep über ganz `/config/www` ist ungeeignet, weil alte Dateien bewusst liegen bleiben. `curl -sI` auf die neue URL liefert 200, und die Seite lädt im frischen Browserprofil und in der App ohne „Konfigurationsfehler“.

**CACHE-2 – Eine Spezifizierer-Form je Modul. Die Zahl der Varianten darf nicht steigen.**
Jedes Modul wird in `packages/` bzw. `config/www` mit genau einer Spezifizierer-Form importiert. Ausgenommen sind nur Tests unter `tests/`, die Instanztrennung prüfen (`?v=instance-test`). Auf HA-COMMON `main` haben heute mindestens sieben Module mehrere Kennungen (Stand der Prüfung in Runde 2). Deshalb gilt eine Ratsche: Kein PR erhöht die Zahl der Mehrfachvarianten, und jeder Abbau verkleinert die Bestandsliste. Der Abbau läuft über einen eigenen Task.
*Begründung:* Vorfall 7. Verschiedene `?v=`-Kennungen erzeugen zwei Modulinstanzen, und dann ist der Registry-Sicherheitstest rot.
*Prüfung:* **[Zielbild]** `tests/import_specifier_inventory.test.mjs` mit `tests/import-varianten-bestand.json` läuft in `npm test`. Er ist rot bei neuen Varianten und bei veralteten Bestandseinträgen. `tests/lighting_raw_actuator_safety.test.mjs` ist grün. *Übergang:* Die KI gruppiert die Spezifizierer ihres Diffs nach Pfad ohne `?…` und belegt am Task, dass keine neue Variante entsteht.

**GEN-1 – Generierte Dateien nie von Hand ändern.**
Generierte Dateien ändert die KI nie von Hand, weder im Repo noch live:
- HA-HAMM: `ui-lovelace.yaml` und `lovelace.yaml` (aus `scripts/generate_dashboards.py`)
- HA-HAGE: `90_backend.yaml` und `configuration.example.yaml` (aus `scripts/build_dashboard_packages.py`)

Geändert wird die Quelle. Danach läuft der Generator, und Quelle und Ergebnis werden gemeinsam committet und gemeinsam eingespielt. In Hamm wird `ui-lovelace.yaml` immer mit eingespielt oder per `touch` angefasst, sonst lädt HA das Dashboard nicht neu.
*Begründung:* Vorfall 8. Handänderungen machen die CI rot und gehen beim nächsten Generieren verloren.
*Prüfung:* Ein erneuter Generatorlauf und danach `git diff --exit-code` ergeben keinen Diff. `pytest tests/test_ha379_startseite_pakete.py` ist grün. Live entspricht die sha256 dem Repo, und die mtime von `/config/ui-lovelace.yaml` liegt nach dem Deploy-Beginn.

---

# Prozesse

## P-DEPLOY – Live-Änderung am HA-Host (Regelweg und Hotfix)

**Regelweg:**
1. Plane-Task per Abfrage bestätigen (ID-1). Zielstandorte aus dem Abschnitt „Wo“ übernehmen. Prüfen, dass es sich um eine interaktive Sitzung oder Weg B handelt und nicht um einen Bridge-Lauf (PROZ-1).
2. PR ist auf `origin/main` gemergt. `main`-SHA per `git rev-parse origin/main` notieren (LIVE-1).
3. Preflight mit vier Punkten (LIVE-2). Weg A oder B festlegen und vermerken (LIVE-5).
4. Offene PRs und Sperren prüfen, dann die Sperre per `mkdir` setzen und am Task spiegeln (KOORD-1).
5. Snapshot per expliziter Dateiliste anlegen. sha256, Größe und Restore-Befehl kommen in den Task (LIVE-3).
6. Driftvergleich über Zieldateien und aktive Importhülle (LIVE-4). Bei fremder Abweichung für diese Kette abbrechen und weiter mit P-RÜCK.
7. Generator im Repo laufen lassen, Diff muss leer sein (GEN-1). Bei Frontend-Änderungen P-CACHE prüfen.
8. Dateien aus `git show <main-sha>:<pfad>` per stdin über `sudo -n tee` einspielen (bzw. über den Wrapper nach LIVE-11). Ressourcen umstellen. In Hamm `ui-lovelace.yaml` mit einspielen oder per `touch` anfassen.
9. sha256 Host gleich Repo je Datei prüfen. `ha_check_config` muss valid sein, sonst sofort den Snapshot zurückspielen (LIVE-6).
10. Gezielter Reload oder Neustart. Readback: Schutzzeile nachweisen (SEC-1), Spezifizierer eindeutig (CACHE-2), bei Frontend-Änderungen Browser-Nachweis bei 390 und 1280 px ohne Konsolenfehler (PROZ-1).
11. Statuskommentar `DEPLOYT <Standort>` oder `DEPLOY OFFEN …` (LIVE-7), danach `SPERRE frei`. Done erst, wenn alle Zielstandorte DEPLOYT sind.

**Variante Hotfix (Break-Glass, LIVE-8):**
1. Ausfall einer Klasse B1–B4 zuordnen und dem Betreiber vorschlagen. Ohne die schriftliche Freigabe `Break-Glass freigegeben: <B-Nr>` nicht weitermachen.
2. Mindestsicherung der berührten Dateien nach `/share/backups/bg-<JJJJMMTT-HHMM>/`. Den vollen Snapshot anlegen, wenn er in weniger als 2 Minuten machbar ist, sonst die Begründung notieren.
3. Sperre setzen, Eingriff minimal halten, `ha_check_config`, Reload, Funktionsnachweis.
4. Innerhalb von 24 h einen Task mit Label `break-glass` (B-Nr, Freigabezitat, Diff, Sicherungspfad, sha256) und einen Rückführungs-PR nach P-RÜCK anlegen.
5. Hat die KI den Ausfall selbst verursacht, spielt sie ohne Freigabe den bekannten Stand zurück. Das ist LIVE-6 und kein Break-Glass.

## P-RÜCK – Fremde KI-Änderungen bzw. Live-Drift verlustfrei ins Repo übernehmen

1. Snapshot des Live-Stands anlegen (LIVE-3). Abweichende Dateien mit sha256 auflisten und versionierte Live-Namen dem Quellmodul zuordnen.
2. Sperre setzen und offene PRs auf dieselben Module prüfen (KOORD-1).
3. Branch im zuständigen Repo anlegen, bei gemeinsamen Modulen immer HA-COMMON (SITE-1). **Erster Commit: der unveränderte Fremd- bzw. Live-Stand**, mit sha256-Tabelle im Body (MERGE-1).
4. Basis je Modul über die Abzweigung bestimmen und in `docs/merge/<plane-id>.json` eintragen (MERGE-1).
5. Dreiwegezusammenführung je Modul (`git merge-file`). Konflikte einzeln entscheiden. Schutzprüfungen aus `main` gewinnen immer (SEC-1).
6. Standortspezifische Importe in `zuhause-standort-erweiterungen.js` verlagern. Standortunterschiede nur mit Entscheidung übernehmen, sonst `TBD-Rainer` (SITE-2).
7. Vollständigkeitsprüfung in beide Richtungen. Beide Listen sind leer oder einzeln begründet (MERGE-2).
8. Spezifizierer vereinheitlichen bzw. Ratsche einhalten (CACHE-2). Tests laufen lassen: `npm test`, `npm run test:design`, `pytest --collect-only -q`, `pytest -q`. Rotmenge gegen die Basis vergleichen (TEST-1).
9. Rebase, Live-Hash erneut prüfen (KOORD-2), dann den PR öffnen: Plane-ID im Titel, Basistabelle, Vollständigkeitslisten, Testnachweis, Doku (DOKU-1).
10. Nach dem Merge mit P-SYNC in die Standort-Repos und dann P-DEPLOY. Das Ergebnis muss die Live-Funktionen und die `main`-Neuerungen gemeinsam enthalten (Browser-Nachweis).

*P-SYNC:* Manifest-Sync aus HA-COMMON in HA-HAMM bzw. HA-HAGE per eigenem PR. Gepinnte Testerwartungen wie die Manifest-Zählung ändert die KI nur mit Kommentar (TEST-1).

## P-CACHE – Auslieferung geänderter Frontend-Module

1. Geänderte Module bestimmen. Für jedes prüfen, ob die URL (Datei plus Kennung) schon live ausgeliefert wurde: Host-Listing oder Snapshot.
2. Den Importgraph rückwärts auflösen: Alle Module, die direkt oder transitiv importieren, gehören zur Kette, ebenso die Ressource in `configuration.yaml` bzw. Lovelace.
3. Für jedes Kettenglied eine neue URL vergeben, nach dem festgelegten Mechanismus bzw. im Übergang `<name>.<plane-id>-<n>.js` (CACHE-1). Manifest-Targets im selben PR ändern. Keine parallelen `?v=`-Varianten (CACHE-2).
4. Importe und Ressourcen umstellen. Bei generierten Dashboards die Quelle ändern und den Generator ausführen (GEN-1).
5. Vor dem Upload sicherstellen, dass kein Zielname live existiert. Nach dem Umstellen darf in der aktiven Hülle kein Import mehr auf alte Namen zeigen.
6. Einspielen nach P-DEPLOY, bei geänderten Ressourcen mit Neustart.
7. Readback: frisches Browserprofil und App ohne „Konfigurationsfehler“, neue URLs liefern 200. Den Nachweis mit Pfad und Zeit am Task ablegen.
8. Alte Dateien bleiben liegen und werden nur über LIVE-10 entfernt.

## P-SITZUNG – Sitzungsbeginn und Übergabe zwischen KIs

1. **Beginn:** `docs/governance/KI-REGELN.md` sowie `CLAUDE.md` bzw. `AGENTS.md` des Repos lesen. ChatGPT bekommt `KI-EINSTIEG-CHATGPT.md` vom Betreiber.
2. Offene Sperren, offene PRs auf die Zieldateien und Tasks mit `DEPLOY OFFEN` bzw. `Waiting` prüfen. Ein offener Deploy am eigenen Task kommt zuerst (LIVE-7).
3. Unteragenten nur mit denselben Regeln und ohne Schreib- und Merge-Rechte starten (KOORD-5). Ihre Ergebnisse vor der Übernahme prüfen.
4. Während der Arbeit nur Deutsch an den Betreiber (SPRACHE-1) und nur bestätigte IDs (ID-1). Plane-Kommentare beginnen mit `[<KI>]` (KOORD-3).
5. Bei einem Blocker zuerst den dokumentierten Betriebsweg prüfen (infra-Actions → `jonas-srv-lx`). Erst danach einen Blocker melden. Ein Timeout ist keine Freigabe.
6. **Ende oder Abbruch:** Kommentar `[<KI>] Übergabe` mit Branch, PR, `main`-SHA, Live-sha256, roten Tests, offenen Punkten und dem nächsten Schritt (KOORD-4). Eigene Sperren aufheben, außer bei einem halben Stand (LIVE-6).
7. Für Vorschläge von KIs ohne Zugang gilt: Eine KI mit Task überträgt sie per PR mit der Kennzeichnung `Vorschlag: <KI>` (KOORD-3).

## P-ABSCHLUSS – Abschluss eines Tasks mit Doku in Repo und Plane

1. Repo-Doku unter `docs/` schreiben bzw. aktualisieren: Ausgangslage, Vorgehen, Ergebnis, Nachweis, Rückweg, bei Live-Bezug `main`-SHA und Snapshot-Pfad (DOKU-1).
2. Testnachweis erbringen: `pytest --collect-only -q` und die Suite mit Rotmengen-Vergleich (TEST-1). Ausgaben als Code-Block am Task.
3. PR mit Plane-ID im Titel, Commits mit Trailern `Plane:` und `KI:` (ID-1, KOORD-3). Merge nur nach MERGE-3 oder durch den Betreiber.
4. Bei Live-Wirkung je Zielstandort `DEPLOYT` oder `DEPLOY OFFEN` setzen (LIVE-7).
5. Plane-Kommentar mit Link auf Repo-Datei und PR. Die Plane-Page entsteht beim nächsten Lauf von `push-docs-orm.py` und wird nie direkt angelegt.
6. Übergabe-Kommentar (KOORD-4). Erst wenn alle zutreffenden Nachweise am Task stehen, wechselt der Status auf Done, sonst auf `Waiting` mit Grund und Adressat.
7. Mehrere Tasks an einem Tag fasst ein Tagesbericht in `docs/handover/` (infra: `docs/session-handovers/`) mit Links auf die Einzeltasks zusammen.

---

# Einstieg je KI

| KI | Wie die Regeln ankommen | Was sie darf |
|---|---|---|
| **Claude Code** (Cloud-Sitzung, Bridge) | liest `CLAUDE.md` des Repos. Diese verweist in den ersten 10 Zeilen auf `docs/governance/KI-REGELN.md`, die vollständig zu lesen ist | Teil A überall, Teil B in HA-Repos. In Bridge-Läufen nie live deployen (PROZ-1) |
| **OpenAI Codex** | liest `AGENTS.md` des Repos mit demselben Verweis in den ersten 10 Zeilen | wie Claude Code. Live-Schreiben nur über Weg A/B mit Sperre und Snapshot. Fehlt Plane-Zugang, wird nicht live geschrieben |
| **ChatGPT und andere KIs ohne Repo- bzw. Plane-Zugang** | der Betreiber stellt dieses Dokument oder `docs/governance/KI-EINSTIEG-CHATGPT.md` (Teil A plus KOORD-3) dem Prompt voran | nur Vorschläge. Kein Live-Schreiben, kein Commit nach `main`, kein Merge. Übernahme nur durch eine KI mit Task (`Vorschlag: <KI>`) |
| **Unteragenten und Workflow-Skripte** | erben die Regeln der startenden KI | keine eigenen Live-, Merge- oder Statusrechte (KOORD-5) |

---

# Einführungsaufgaben (Zielbild)

Diese Aufgaben brauchen jeweils einen eigenen Plane-Task. Die IDs vergibt bzw. bestätigt der Betreiber (ID-1). Bis zur Umsetzung gelten die Übergangsregeln oben.

| Aufgabe | Regel | Label |
|---|---|---|
| Kanonische Quelle `infra/docs/governance/KI-REGELN.md`, Sync-Skript und Verweisprüfung | GOV-1 | – |
| Verweis auf `KI-REGELN.md` in alle `CLAUDE.md`/`AGENTS.md` (erste 10 Zeilen) | GOV-1 | – |
| HA-HAMM `CLAUDE.md` Regel 1 und HA-HAGE `AGENTS.md` („YAML-Spiegel … live deployen“) an LIVE-1 angleichen | LIVE-1 | – |
| Lock-Sync (`ha-common.lock.json`, `ha-zuhause-ui.lock.json`) in HA-HAMM einführen | LIVE-1, SITE-1 | – |
| `docs/security/SCHUTZPRUEFUNGEN.md` und Live-Test mit überschreibbarem Modulpfad | SEC-1 | security |
| `tests/BEKANNT-ROT.txt` je Repo per Lauf anlegen, `scripts/test_gegen_basis.py` | TEST-1 | – |
| `tests/import_specifier_inventory.test.mjs` und Abbau der Mehrfachvarianten | CACHE-2 | – |
| `scripts/merge_vollstaendigkeit.py` als CI-Job | MERGE-2 | – |
| Schreibriegel `ha-deploy` mit Wrapper auf beiden HA-Hosts | LIVE-11 | human |
| Lesetask: Zugangsweg von Codex am 24./25.11. klären (authorized_keys, `sudo -l`, Journal, Dateibesitz) | LIVE-11 | human |
| Täglicher Drift-Job mit Leseschlüssel, Label `drift` | LIVE-12 | human |
| Branch-Schutz für HA-HAGE (Pflicht-Checks, `enforce_admins`) | MERGE-3 | human |
| Stichtag-Inventar der Altbestände unter `/config/www` (sha256, eingecheckt) | LIVE-8, LIVE-10 | – |
| CI-Checks für ID-1 und KOORD-3 (Regex; Existenzabfrage auf `jonas-srv-lx`) und Trailer durch die Bridge | ID-1, KOORD-3 | – |

---

# Offen – Entscheidung des Betreibers

Diese Punkte haben die Runden nicht geklärt. Bis zur Entscheidung gilt die jeweils genannte Übergangsregel bzw. die strengere Regel.

- **O-1 Cache-Mechanismus.** Zur Wahl stehen (1) neue Dateinamen für die ganze Kette, wie heute bei `*.intake-2.js`, und (2) erzeugte Inhalts-Hashes `?v=<sha8>` über die Importkette mit festem Basisdateinamen als Manifest-Target.
  - Für (2) spricht laut Code-Rolle: Lock, LIVE-1 und CACHE-2 passen ohne Zusatzstruktur zusammen.
  - Gegen (2) spricht: Die harte Formulierung „URL liefert nie anderen Inhalt“ ist nur für die Wurzel-URL erfüllt.
  - Übergang: Variante (1) mit Target-Änderung im Manifest.
- **O-2 Sprache in Commits und Code-Kommentaren.** infra/AGENTS.md verlangt englische Commits, HA-HAGE englische Code-Kommentare. Vorschlag: Commit-Betreff und Commit-Body Deutsch, Präfix `feat:`/`fix:` bleibt. Übergang: die Repo-Regel.
- **O-3 Plane-ID im Commit-Betreff.** dlcc-editor verlangt sie, infra verbietet sie. Vorschlag: im Betreff optional, das infra-Verbot aufheben. Branch, PR-Titel und Trailer `Plane:` sind unabhängig davon Pflicht.
- **O-4 Granularität und Ort der Schreibsperre.** Betrieb schlägt eine Sperre je Host unter `/share/backups/.deploy-lock` vor, Governance hat eine Sperre je Datei erwogen. Dieses Dokument legt die Sperre je Host fest. Zu bestätigen ist außerdem, ob Codex Zugang zu Weg A/B und zu Plane bekommt oder grundsätzlich nur Vorschläge liefert.
- **O-5 Schreibriegel und Drift-Job.** Sollen LIVE-11 und LIVE-12 eingeführt werden, und wer übernimmt die human-Tasks?
- **O-6 Snapshots.** Aufbewahrung (Vorschlag: mindestens 10 je Standort und mindestens 30 Tage) und Platzbedarf auf `/share` sind zu bestätigen. Belastbare Zahlen zur Größe gibt es noch nicht.
- **O-7 Break-Glass.** Die Liste B1–B4 und die Zähler (je Projekt mehr als 2, gesamt mehr als 4 im Monat) sind zu bestätigen. Gilt der Zähler aus dlcc-editor damit auch für die HA-Projekte?
- **O-8 Offene Deploys.** HA-HAGE#6 ist am 30.11.2026 in Hage eingespielt (HA-433). Offen ist, wer den root-pflichtigen Deploy von dlcc-paperless #390 übernimmt.
- **O-9 Stichtag für Altbestand.** Ab welchem Stand gilt das Inventar unter `/config/www` als bekannt, sodass LIVE-8 und LIVE-12 nur Neues melden?
- **O-10 Positionsnamen** („Decke“ statt „Dimmer Decke“). Gilt der Live- oder der `main`-Stand? Vorschlag: Live bleibt, mit `TBD-Rainer`.
- **O-11 Rolle von ChatGPT.** Darf ChatGPT als Reviewer oder Planer eingesetzt werden, und wer überträgt seine Vorschläge nachweisbar in einen Task?
- **O-12 Kanonische Quelle und Verteilung.** Bleibt infra die Quelle, und soll die dlc-companion-Registry (AGENTS.md) ersetzt oder eingebunden werden?
- **O-13 Trailer `KI:` für Menschen.** Sollen Commits des Betreibers `KI: keine` tragen, oder prüft die CI nur KI-Commits (Fassung in KOORD-3)?

---

# Anhang A – Faktenbasis (Vorfälle 30.11.2026)

1. Codex hat am 24./25.11. vierzehn gemeinsame Module ohne Commit und ohne PR live auf Hamm geändert. Gerettet hat sie nur der Snapshot `live-config-codex-stand-20261130.tgz`.
2. Live war schon vor Codex weiter als `main`. Eine Zusammenführung mit „Live vor Codex“ als Basis verlor Funktionen, was erst als ReferenceError auffiel.
3. Die LIC/WSR-Schutzzeile in `squareCommand` (ce5578f) fehlte live.
4. Live-Fassungen gemeinsamer Module importierten Hamm-eigene Module. Lösung ist die Erweiterungsstelle `zuhause-standort-erweiterungen.js`.
5. Die Heizmodus-Auswahl (HA-389) wurde erst still als Hamm-only gebaut. Der Betreiber entschied Gleichstand (HA-HAGE#6 gemergt und am 30.11. eingespielt, HA-433).
6. Eine unter gleichem Namen geänderte, schon ausgelieferte Datei blieb wegen `max-age=2678400` im Cache. Behoben wurde das durch neue Namen für die ganze Importkette.
7. Verschiedene `?v=`-Kennungen erzeugen doppelte Modulinstanzen, und der Registry-Sicherheitstest wird rot.
8. Generierte Dateien (HA-HAMM `ui-lovelace.yaml`/`lovelace.yaml`, HA-HAGE `90_backend.yaml`/`configuration.example.yaml`) dürfen nicht von Hand geändert werden.
9. Die MCP-Shell hatte mehrfach Zeitüberschreitungen und blockiert sudo-Heredocs. Der dokumentierte Weg ist infra-Actions → `jonas-srv-lx`.
10. Der Betreiber verlangt ausnahmslos deutsche Ausgaben.
11. Eine Plane-ID (HA-380) war erfunden.
12. Testerwartungen mussten bewusst angepasst werden (130 → 134). Es gibt vorbestehend rote Tests.
13. Ein Merge ist kein Deploy. HA-HAGE hat keinen Branch-Schutz. dlcc-paperless #390 ist gemergt, aber nicht deployt (root nötig).
14. Die Doku ist zweigleisig (Repo und Plane über `push-docs-orm.py`), Nachweise stehen am Task.
15. Die Agentenregeln liegen verstreut, und ChatGPT hat keinen Lesemechanismus.

---

# Kurzfassung (zum Einfügen in CLAUDE.md und AGENTS.md)

```markdown
## KI-Arbeitsregeln DLCC (GOV-KI-001) – verbindlich ab 30.11.2026
Vollständig lesen: `docs/governance/KI-REGELN.md` (Teil A überall, Teil B in HA-Repos). Bei Widerspruch gilt die strengere Regel.
1. Live nur aus `origin/main`, byte-gleich. Kein Schreiben auf Hosts ohne gemergten Commit; Break-Glass nur B1–B4 mit schriftlicher Betreiberfreigabe.
2. Vor jedem Deploy: Preflight → Sperre (`mkdir /share/backups/.deploy-lock`) → Snapshot ohne secrets/.storage → Driftvergleich. Drift nie überschreiben, erst rückführen.
3. Merge ≠ Deploy: je Standort `DEPLOYT` (sha256, ha_check_config, Reload, Nachweis) oder `DEPLOY OFFEN: Grund → Adressat`. Keine Live-Deploys in Bridge-Läufen.
4. Zusammenführen: Basis = Abzweigung je Modul (nie ein Zeitpunkt), Rohstand als erster Commit, Vollständigkeit in beide Richtungen.
5. Schutzprüfungen aus main (LIC/WSR in `squareCommand`) entfallen nie; live nachweisen.
6. Gemeinsame Module nur in HA-COMMON; Standortspezifisches nur in der Erweiterungsstelle; Standortunterschiede nur mit Betreiberentscheidung.
7. Geänderte Frontend-Module: neue URL für die ganze Importkette, eine Spezifizierer-Form je Modul.
8. Generierte Dateien nie von Hand; Generator laufen lassen, Quelle + Ergebnis gemeinsam.
9. Tests nie löschen/skippen/abschwächen; Rotmenge darf nicht wachsen.
10. Keine erfundenen IDs/SHAs/Dateinamen; ohne bestätigten Task kein Commit nach main.
11. Alles an den Betreiber auf Deutsch, auch Zwischenmeldungen.
12. Doku unter `docs/` + Plane-Kommentar mit Befehl und Ausgabe; Plane-Pages nur via `push-docs-orm.py`.
13. Commits `KI: <Name>`, Plane-Kommentare `[<KI>]`; Übergabe-Kommentar am Sitzungsende; KI merged nur mit Auftrag, Branch-Schutz und grünen Checks.
14. ChatGPT/KIs ohne Zugang und Unteragenten: nur Vorschläge, nie live, nie main.
```
