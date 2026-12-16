# Anwendungsfälle (Entwurf)

**Status:** Arbeitsentwurf aus der Aufgabenstellung; noch keine abgestimmte Baseline.

Die Anwendungsfälle beschreiben die von außen sichtbaren Ziele des Raspberry-Pi-
basierten Job-Update-Systems (RPi-JUS). Sie bilden die Grundlage für Systemanforderungen
und spätere Testfälle. Der Hauptakteur ist die fiktive private NutzerIn. Externe Dienste
und die ergänzende Lüfteraufgabe sind gesondert kenntlich gemacht.

## Akteure und Systeme außerhalb der Systemgrenze

| Akteur / externes System | Rolle |
|---|---|
| Fiktive NutzerIn | Pflegt das Suchprofil, empfängt Stellenhinweise, sendet Feedback und kann einen Suchlauf manuell starten. |
| Bundesagentur-für-Arbeit-Stellenfeed (API) | Liefert Stellenangebote; API-Vertrag und Zugang sind noch zu klären. |
| LLM-Dienst (API) | Bewertet die Passung zwischen Stellenangebot und Nutzerprofil. Anbieter und Bewertungsverfahren sind noch offen. |
| E-Mail-Dienst | Übermittelt Benachrichtigungen und nimmt Feedback-Antworten entgegen; technische Schnittstelle ist noch offen. |
| Raspberry-Pi-Hardware | Ausführungsplattform mit LED und Button; konkrete Modelle und Schnittstellen sind noch offen. |
| Lüfter und Temperaturerfassung | Ergänzung aus dem projektspezifischen Schwerpunkt; Sensorik und Ansteuerung sind noch offen. |

## Anwendungsfälle

| ID | Anwendungsfall | Auslöser und Ergebnis | Abgeleitete Anforderungen |
|---|---|---|---|
| UC-01 | Suchprofil verwalten | NutzerIn legt ein Profil mit E-Mail-Adresse, Rollentitel, Arbeitsort und Suchradius an oder pflegt es. | RPIJUS-SR-01 |
| UC-02 | Neue Stellen automatisiert ermitteln | Ein konfigurierter Zeitintervall löst eine Abfrage des BA-Stellenfeeds aus; neue, potenziell passende Stellen werden ermittelt. | RPIJUS-SR-02 |
| UC-03 | Stellen bewerten und benachrichtigen | Das System gleicht Stellen mit dem Profil ab, sortiert sie nach Passung und versendet eine Benachrichtigung. | RPIJUS-SR-03 |
| UC-04 | Positives Stellenfeedback erfassen | NutzerIn antwortet auf eine E-Mail mit Stellen-IDs; das System speichert diese Referenzen und berücksichtigt sie bei späteren Bewertungen. | RPIJUS-SR-04 |
| UC-05 | Suchlauf manuell auslösen | NutzerIn betätigt den Button; das System startet einen Suchlauf. | RPIJUS-SR-07 |
| UC-06 | Systemstatus erkennen | NutzerIn erkennt den Systemstatus an der LED. | RPIJUS-SR-06 |
| UC-07 | System temperaturabhängig kühlen | Im Rahmen des Team-Schwerpunkts wird der Dauerbetrieb durch einen temperaturabhängig angesteuerten Lüfter unterstützt. | RPIJUS-TR-01 |

UC-07 stammt aus dem Team-Projektkontext und nicht aus der allgemeinen Funktionsliste
des Aufgabenblatts. Er wird daher als projektspezifische Ergänzung geführt.

## Noch zu klären

- Was gilt als „neue“ beziehungsweise „potenziell passende“ Stelle, und wie werden
  bereits bekannte Stellen erkannt?
- Wie werden Intervalle, Suchradius und Profiländerungen konfiguriert?
- Wie sieht die Interaktion für Fehler, fehlende API-Erreichbarkeit und ungültige
  E-Mail-Antworten aus?
- Nach welchen Kriterien bewertet und sortiert das LLM die Stellen?
- Welche LED-Zustände und welche Rückmeldung beim manuellen Suchlauf sind erforderlich?
- Welche Temperaturgrenzen, Hysterese und Fehlerzustände gelten für den Lüfter?

Diese Punkte sind keine stillschweigend getroffenen Annahmen. Sie müssen mit der
fiktiven NutzerIn abgestimmt, dokumentiert und in prüfbare Anforderungen überführt
werden.

## Quellen

- *AETS_Modularbeit-Vorgaben.pdf*, S. 2–3: Auftrag, Grundfunktionen und Abgaberahmen.
- Team-Projektkontext, Abschnitte „Eckdaten“, „Getroffene Entscheidungen“ und
  „Wichtigste offene Punkte“: projektspezifischer Schwerpunkt und Teamkontext. Die
  lokale Arbeitsnotiz ist nicht Bestandteil dieses PRs und keine Primärquelle.
