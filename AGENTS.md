# Hinweise für KI-Agenten (Codex und andere)

<!-- GOV-KI-001:begin -->
> **KI-Arbeitsregeln GOV-KI-001 – verbindlich ab 30.11.2026, für Claude Code, Codex, ChatGPT und alle anderen KIs.**
> Vor jeder Arbeit vollständig lesen: [`docs/governance/KI-REGELN.md`](docs/governance/KI-REGELN.md) – hier gilt **Teil A**. Bei Widerspruch zu diesem Dokument gilt die strengere Regel. Kanonische Quelle: `jonas59075/infra`.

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
<!-- GOV-KI-001:end -->
