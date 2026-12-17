# RPi-JUS – Raspberry-Pi-basiertes Job-Update-System

Dieses Repository begleitet die Modularbeit **Analyse, Entwurf und Test von Systemen
(AETS)** im Wintersemester 2026/27. Entwickelt und dokumentiert wird ein Raspberry-
Pi-basiertes Job-Update-System (RPi-JUS) für eine fiktive private NutzerIn.

Im Mittelpunkt steht das methodisch begründete Vorgehen: Für jede Methode wird
festgehalten, warum sie gewählt wurde, welches Ergebnis sie liefert und wie dieses den
nächsten Arbeitsschritt unterstützt. Anforderungen, Architektur, Umsetzung und
Verifikation/Validierung sollen durchgängig rückverfolgbar sein. Der Umfang der
technischen Funktionen ist weniger wichtig als ein nachvollziehbarer roter Faden.

## Systemumfang

Laut Aufgabenstellung soll das System:

- ein persönliches Suchprofil mit E-Mail-Adresse, angestrebtem Rollentitel, Arbeitsort
  und Suchradius verwalten,
- den Stellenfeed der Bundesagentur für Arbeit in konfigurierbaren Intervallen über eine
  API auf neue, potenziell passende Stellen prüfen,
- Stellenangebote vor der Benachrichtigung mithilfe eines LLM bewerten und nach Passung
  sortieren,
- positive Rückmeldungen zu Stellen-IDs aus Antwort-E-Mails dauerhaft erfassen und bei
  späteren Bewertungen berücksichtigen,
- auf einem Raspberry Pi betrieben werden, den Status über eine LED anzeigen und einen
  manuellen Suchlauf per Button ermöglichen.

Der projektspezifische Schwerpunkt ist eine temperaturabhängige Lüfterkühlung für den
Dauerbetrieb. Details zu Hardware, Schnittstellen und messbaren Qualitätszielen sind
noch zu klären; sie sind als offene Punkte in der Anforderungs- und Architektur-
dokumentation gekennzeichnet.

Die ersten Entwürfe stehen in [docs/requirements/](docs/requirements/) und
[docs/architecture/](docs/architecture/). Projektbezogene Eckdaten und offene
Entscheidungen aus der Teamarbeit müssen vor einer Freigabe abgestimmt und dokumentiert
werden. Die Original-PDFs der Kursunterlagen bleiben lokal und werden nicht versioniert;
ihre Seitenübersichten stehen unter [docs/reference/](docs/reference/).

## Abgabe der Modularbeit

Laut `AETS_Modularbeit-Vorgaben.pdf` (S. 2) umfasst die Gruppenabgabe eine
wissenschaftliche Arbeit als PDF
(Deutsch oder Englisch, IEEE-Conference-Proceedings-Format, höchstens zehn Seiten und
10 MB), den erzeugten Softwarecode als ZIP-Datei und ein Foto des im Raum E 101
hinterlegten Systems. Abgabefrist ist der **1. Februar 2027, 23:59 Uhr**. Gute
wissenschaftliche Praxis nach den DFG-Vorgaben ist einzuhalten. Maßgeblich sind die
vollständigen Anforderungen im lokalen Aufgabenblatt.

## Einrichtung & Onboarding

Neu erstellt? Die einmalige Einrichtung steht in [EINRICHTUNG.md](EINRICHTUNG.md) –
nach dem Klonen und Öffnen in VS Code übernimmt dein KI-Agent (z. B. GitHub Copilot)
den System-Check, merkt `EINRICHTUNG.md` zum Löschen vor und weist dich im Anschluss
darauf hin, mit **`/onboarding`** (oder *„Starte das Onboarding“*) die geführte
5-Stationen-Tour (`.agents/skills/onboarding/SKILL.md`) durch das Repository zu starten.
Fehlt `EINRICHTUNG.md` im Repository, ist die Einrichtung bereits abgeschlossen.

## Anweisungen für KI-Agenten

Alle Regeln, Konventionen und die zentrale Konfiguration für die vier genutzten
KI-Harnesses (Claude Code, GitHub Copilot, OpenAI Codex, Google Antigravity) stehen
in [AGENTS.md](AGENTS.md).

Anweisungen, Regeln (`.agents/rules/`) und Skills (`.agents/skills/`) werden
ausschließlich dort gepflegt – siehe Abschnitt „KI-Konfiguration“ in [AGENTS.md](AGENTS.md)
sowie die Übersicht zum Zusammenspiel der Harnesses unter
[docs/architecture/ki-harnesses.md](docs/architecture/ki-harnesses.md).

## Projektstruktur

| Ordner / Datei                     | Inhalt |
|------------------------------------|--------|
| `docs/requirements/`               | Anwendungsfälle und abgeleitete Systemanforderungen |
| `docs/architecture/`               | Systemkontext und Architekturentscheidungen |
| `docs/reference/`                  | Kursunterlagen, Quellenregeln und Projektkontext |
| `docs/ma_documents/`               | Übergreifende Arbeitsunterlagen zur Modularbeit |
| `.modularbeit/`                    | Teamfreigegebene finale Abgabedateien |
| `src/modularbeit_error_404/`       | Python-Paketgerüst für die Modularbeit |
| `tests/`                           | Automatisierte Tests (pytest) |

## Konfiguration

| Datei / Ordner     | Zweck                                                              |
|--------------------|--------------------------------------------------------------------|
| `pyproject.toml`   | Projekt-Konfiguration: Abhängigkeiten, Ruff- und pytest-Einstellungen |
| `uv.lock`          | Exakte Paketversionen – wird von uv gepflegt, nicht von Hand bearbeiten |
| `.python-version`  | Python-Version des Projekts (3.12)                                 |
| `.agents/`         | Zentrale Regeln (`rules/`) und Skills (`skills/`) für alle KI-Agenten |
| `.claude/`         | Claude Code: Symlinks auf `.agents/rules` und `.agents/skills` sowie lokale Einstellungen |
| `.github/`         | GitHub: CI, Issue- und PR-Vorlagen, Symlink `copilot-instructions.md` |
| `.vscode/`         | VS-Code-Einstellungen und empfohlene Erweiterungen                 |
| `.gitignore`       | Was Git ignoriert (`.venv`, Caches, `.env` …)                      |
| `.gitattributes`   | Zeilenenden: LF, Windows-Skripte CRLF                              |

## Git-Workflow

`main` wird nie direkt geändert – jede Änderung läuft über einen Branch und einen
Pull Request.

1. **Arbeiten:** Alle Änderungen einer Session sammeln – nicht für jede Kleinigkeit
   einen eigenen Branch oder PR. Agenten committen, pushen und öffnen PRs erst, wenn
   man es ihnen sagt (siehe `AGENTS.md`).
2. **Branch anlegen:** spätestens vor dem ersten Commit mit
   `git switch -c <kurzer-name>` (z. B. `docs-unterordner`). Noch nicht committete
   Änderungen nimmt der neue Branch mit.
3. **Abschließen:** committen, pushen, PR öffnen und auf GitHub mergen.
4. **Aufräumen:** GitHub löscht den Branch nach dem Merge automatisch
   („Automatically delete head branches“). Lokal bleibt er bestehen:

   ```bash
   git switch main
   git pull
   git branch -d <kurzer-name>
   ```

   `-d` löscht nur Branches, die bereits gemergt sind – es geht also nichts verloren.

Damit `git pull` auch die Verweise auf gelöschte GitHub-Branches (`origin/…`)
entfernt, einmalig einstellen:

```bash
git config --global fetch.prune true
```

## CI

Bei Code-Änderungen prüft GitHub automatisch Linting und Tests.
Details und Anleitung zum Anpassen: [.github/workflows/README.md](.github/workflows/README.md)
