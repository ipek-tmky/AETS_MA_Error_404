# Systemanforderungen (Arbeitsentwurf)

**Status:** Entwurf, nicht freigegebene Baseline. Die Anforderungen sind aus dem
Aufgabenblatt abgeleitet und müssen anhand abgestimmter Annahmen präzisiert werden.

**System of Interest:** Raspberry-Pi-basiertes Job-Update-System (RPi-JUS).

Die Anforderungen erhalten eindeutige IDs. Nach der Abstimmung werden sie auf
Anwendungsfälle, Architektur-Elemente, Umsetzung und Verifikations-/Validierungs-
nachweise zurückgeführt. Eine bestandene Verifikation allein belegt nicht, dass die
Lösung den Bedarf der NutzerIn erfüllt; dafür ist zusätzlich die Validierung zu planen.

## Abgeleitete Systemanforderungen

| ID | Anforderung | Quelle | Anwendungsfall | Prüfstatus |
|---|---|---|---|---|
| RPIJUS-SR-01 | Das System muss der NutzerIn ermöglichen, ein individuelles Suchprofil mit mindestens E-Mail-Adresse, angestrebtem Rollentitel sowie Arbeitsort einschließlich Suchradius anzulegen und zu pflegen. | Aufgabenblatt, S. 2 | UC-01 | Prüfverfahren und Akzeptanzkriterien zu präzisieren |
| RPIJUS-SR-02 | Das System muss den Stellenfeed der Bundesagentur für Arbeit über einen API-Aufruf in konfigurierbaren Intervallen auf neue, potenziell relevante Stellenangebote prüfen. | Aufgabenblatt, S. 2 | UC-02 | Intervallgrenzen, Relevanz und „neu“ zu präzisieren |
| RPIJUS-SR-03 | Das System muss Stellenangebote vor dem Versand einer Benachrichtigung über einen API-Aufruf mit einem LLM anhand des Nutzerprofils bewerten und nach Passung sortieren. | Aufgabenblatt, S. 2 | UC-03 | Bewertungsmaßstab, Sortierausgabe und Fehlerverhalten zu präzisieren |
| RPIJUS-SR-04 | Das System muss positive Stellenreferenzen, die die NutzerIn per Antwort-E-Mail anhand von Stellen-IDs übermittelt, dauerhaft erfassen und bei nachfolgenden LLM-Bewertungen berücksichtigen. | Aufgabenblatt, S. 2 | UC-04 | Zuordnung, Speicherung und messbarer Lernerfolg zu präzisieren |
| RPIJUS-SR-05 | Das System muss zuverlässig auf einem Raspberry Pi betrieben werden können. | Aufgabenblatt, S. 2 | UC-02–UC-06 | „Zuverlässig“ durch messbare Betriebs- und Fehlerkriterien zu konkretisieren |
| RPIJUS-SR-06 | Das System muss seinen Status über eine LED anzeigen. | Aufgabenblatt, S. 2 | UC-06 | Anzuzeigende Zustände und Zuordnung zur LED zu präzisieren |
| RPIJUS-SR-07 | Das System muss einen manuellen Suchlauf über einen Button auslösen können. | Aufgabenblatt, S. 2 | UC-05 | Bestätigung, Abbruch und Verhalten bei laufendem Suchlauf zu präzisieren |

## Projektspezifische Zusatzanforderung

| ID | Anforderung | Quelle | Anwendungsfall | Prüfstatus |
|---|---|---|---|---|
| RPIJUS-TR-01 | Das System soll im Dauerbetrieb durch einen temperaturabhängig angesteuerten Lüfter gekühlt werden. | Team-Projektkontext, Abschnitt „Eckdaten“ | UC-07 | Projektspezifischer Entwurf; Grenzwerte, Sensorik und Nachweis offen |

RPIJUS-TR-01 ergänzt den allgemeinen Auftrag aufgrund des zugewiesenen
Projektschwerpunkts. Er ist nicht als Wortlaut des allgemeinen Aufgabenblatts zu
verstehen.

## Abgabeanforderungen der Modularbeit

| ID | Abgabeanforderung | Quelle |
|---|---|---|
| MODA-DEL-01 | Die wissenschaftliche Arbeit ist auf Deutsch oder Englisch zu verfassen, gemäß den DFG-Vorgaben zur guten wissenschaftlichen Praxis und im IEEE-Conference-Proceedings-Format. Sie ist als einzelnes PDF mit höchstens zehn Seiten und 10 MB einzureichen. | Aufgabenblatt, S. 2 |
| MODA-DEL-02 | Der im Rahmen der Systementwicklung erzeugte Softwarecode ist als einzelnes ZIP-Archiv einzureichen. | Aufgabenblatt, S. 2 |
| MODA-DEL-03 | Die Abgabe enthält ein Foto als Nachweis, dass das fertige System fristgerecht in Raum E 101 hinterlegt wurde. | Aufgabenblatt, S. 2 |
| MODA-DEL-04 | Die Gruppenabgabe ist bis zum 1. Februar 2027, 23:59 Uhr, per E-Mail einzureichen; alle Gruppenmitglieder sind in CC zu setzen. | Aufgabenblatt, S. 2 |

Diese Abgabeanforderungen sind keine funktionalen Anforderungen an das RPi-JUS.

## Offene Verfeinerung und Verifikation/Validierung

Vor einer Freigabe der Anforderungsbaseline sind mindestens folgende Themen zu
entscheiden und im Annahmenprotokoll beziehungsweise in den Anforderungen festzuhalten:

- Schnittstellenverträge, Authentisierung, Fehlerbehandlung und Verfügbarkeit von
  BA-API, LLM-Dienst und E-Mail-Dienst;
- Kriterien für Stellenrelevanz, Ranking und die Bewertung des Lernerfolgs;
- Datenschutz, Aufbewahrung und Zugriff auf Profil-, E-Mail- und Feedbackdaten;
- messbare Definition von Zuverlässigkeit und Betriebsdauer;
- LED-Zustandsmodell, Button-Verhalten und Verhalten bei parallelen Suchläufen;
- Raspberry-Pi-Modell, Betriebssystem und konkrete Hardware-Schnittstellen;
- Temperaturgrenzen, Hysterese, Sensorik und Fehlerverhalten des Lüfters;
- je Anforderung ein geeignetes Verifikationsverfahren sowie eine passende
  Validierung mit der NutzerIn oder einem begründeten Ersatzszenario.

## Quellen

- *AETS_Modularbeit-Vorgaben.pdf*, S. 2–3: Funktionsumfang und formelle Abgabevorgaben.
- Team-Projektkontext, „Eckdaten“ und „Wichtigste offene Punkte“: projektspezifische
  Lüfteranforderung und noch ungeklärte technische Entscheidungen. Die lokale
  Arbeitsnotiz ist nicht Bestandteil dieses PRs und keine Primärquelle.
- *AETS_Skript.pdf*, S. 9–12: Systemlebenszyklus, Verifikation, Validierung und
  Testinformation. Seitenübersicht: [aets-skript-index.md](../reference/aets-skript-index.md).
