# Systemkontext und Architekturleitlinien

**Status:** Vorläufiger Systemkontext; noch keine freigegebene Systemarchitektur.
Funktionale Anforderungen und Annahmen stehen in
[docs/requirements/](../requirements/).

## Systemgrenze

Das System of Interest ist das Raspberry-Pi-basierte Job-Update-System (RPi-JUS).
Der Raspberry Pi ist die vorgesehene Betriebsplattform. Die folgende Übersicht benennt
aus der Aufgabenstellung abgeleitete Verantwortlichkeiten und Schnittstellen; sie legt
noch keine Softwaremodule, konkreten Produkte oder Technologien fest.

| Beteiligter | Austausch mit dem RPi-JUS |
|---|---|
| Fiktive NutzerIn | Suchprofil, manuell ausgelöster Suchlauf, Empfang von Stellenhinweisen, positive Rückmeldung zu Stellen-IDs |
| BA-Stellenfeed über API | Stellenangebote für den automatisierten Suchlauf |
| LLM-Dienst über API | Bewertung der Passung zwischen Stellenangebot und Nutzerprofil |
| E-Mail-Dienst | Versand der Benachrichtigungen und Eingang von Feedback-Antworten |
| LED und Button | Statusausgabe beziehungsweise manuelle Auslösung am Raspberry Pi |
| Temperaturerfassung und Lüfter | Temperaturabhängige Kühlung als projektspezifischer Schwerpunkt; konkrete Ausführung offen |

Die interne Speicherung des Profils und positiver Stellenreferenzen ist eine aus den
Systemanforderungen folgende Verantwortlichkeit. Speichertechnik, Datenmodell,
Sicherheitsmaßnahmen und Schnittstellen sind noch nicht festgelegt.

## Vorläufiges Vorgehen

Der Team-Projektkontext hält ein hybrides Vorgehen fest: Das V-Modell dient als
plangetriebener Rahmen; für unsichere Eigenschaften wie LLM-Matching und Lernfähigkeit
sind Studie beziehungsweise Prototyping vorgesehen. Die Lüfter- und Temperaturthemen
sollen plangetrieben behandelt und durch Messungen belegt werden. Als vorläufige
Nachweise nennt der Team-Projektkontext einen HiL-Lasttest und ein Temperaturprotokoll
im Pilotbetrieb. Messaufbau, Grenzwerte und Abnahmekriterien sind noch festzulegen.
Dies ist eine vorläufige Teamentscheidung, keine verbindliche Vorgabe des Aufgabenblatts.

Die Auswahl passt zu den im Skript behandelten Verfahrens- und Phasenmodellen
(*AETS_Skript.pdf*, S. 21–28) sowie zu Unsicherheiten und Frontloading
(S. 142–150). Vor konkreten Architekturentscheidungen sind Annahmen und Risiken zu
prüfen.

## Architekturarbeit und Nachweisführung

- Stakeholder-Bedarf, Anwendungsfälle und Systemanforderungen bilden die Eingaben für
  die Architekturdefinition.
- Architekturentscheidungen werden mit Anlass, betrachteten Alternativen,
  Bewertungskriterien, Ergebnis und Auswirkungen dokumentiert.
- Die Zuweisung von Anforderungen zu Struktur- und Verhaltenselementen wird
  nachvollziehbar gehalten. Das Skript behandelt SysML-Sichten und Partitionierung auf
  S. 74–81.
- System- und Integrationstests werden aus Architektur und Teststrategie abgeleitet;
  Anforderungen und Testfälle bleiben rückverfolgbar. Siehe *AETS_Skript.pdf*,
  S. 96–109.
- Im Team-Projektkontext sind ein BDD, Aktivitätsdiagramme sowie Zustandsmaschinen für
  LED und Lüfter als mögliche Arbeitsprodukte genannt. Sie sind noch zu erstellen und
  ihre Eignung ist zu bestätigen.

## Noch offene Architekturentscheidungen

- Raspberry-Pi-Modell, Betriebssystem, Versorgung und Netzwerkbedingungen;
- Schnittstellen, Authentisierung und Fehlerbehandlung für BA-API, LLM und E-Mail;
- Speicherung und Schutz der personenbezogenen Profil- und E-Mail-Daten;
- Trennung von Suchplanung, Feed-Abfrage, Matching, Benachrichtigung und Feedback;
- Wahl und Bewertung von LLM-Anbieter, Modell und Matching-Verfahren;
- Temperaturmessung, Lüfteransteuerung, Schwellwerte, Hysterese und Ausfallverhalten;
- Betriebs- und Qualitätsziele, anhand derer „zuverlässig“ verifiziert werden kann.

Diese Entscheidungen dürfen nicht aus dem aktuellen Repository-Gerüst abgeleitet
werden. Sie sind nach Klärung der Anforderungen und Stakeholder-Bedürfnisse zu treffen.

## Quellen

- *AETS_Modularbeit-Vorgaben.pdf*, S. 2–3: Systemumfang, Raspberry-Pi-Betrieb,
  LED und Button.
- Team-Projektkontext, „Getroffene Entscheidungen“ und „Wichtigste offene Punkte“:
  vorläufiges Teamvorgehen und Lüfterschwerpunkt. Die lokale Arbeitsnotiz ist nicht
  Bestandteil dieses PRs und keine Primärquelle.
- *AETS_Skript.pdf*, S. 21–28, 74–81, 96–109 und 142–150: Verfahrensmodelle,
  Architektur/Partitionierung, Teststrategie/Traceability und Unsicherheiten.
  Seitenübersicht: [aets-skript-index.md](../reference/aets-skript-index.md).
