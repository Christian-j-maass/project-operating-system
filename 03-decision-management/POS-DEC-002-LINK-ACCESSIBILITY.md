# POS-DEC-002: Nutzbare und überprüfte Links

| Feld | Festlegung |
| --- | --- |
| ID | POS-DEC-002 |
| Datum / Status | 28.12.2026 / ACCEPTED |
| Entscheider | Product Owner |
| Kontext / Problem | Wiederkehrende nicht aufrufbare Links beeinträchtigen die Nutzung von Arbeitsergebnissen. Technisch lesbare Datei oder vorhandene Seite ist kein Nachweis des Zugriffs im Browser der empfangenden Person. |
| Betrachtete Optionen | Ungeprüfte Direktlinks ausgeben; grundsätzlich auf Links verzichten; bei wesentlichen Links Zielprüfung und Zugriffskontext getrennt beurteilen, nutzbare Alternative anbieten und Grenzen melden. |
| Entscheidung | Die dritte Option gilt als allgemeine Arbeitsregel für bestehende und künftige Projekte sowie projektübergreifende Antworten. Bei konkreter Fehlermeldung Ursache ergebnisoffen prüfen und korrigieren, nicht pauschal der Plattform oder dem Nutzer zuschreiben. |
| Autorisierung | Ausdrücklicher Nutzerauftrag vom 28.12.2026 zur kritischen Prüfung und generellen Verbesserung der Vorgehensweise. |
| Begründung | Der Zweck eines Links ist, dass der Empfänger das bezeichnete konkrete Ergebnis erreichen und nutzen kann. Eine API-/Connector-Abfrage, Trefferliste oder HTTP-Erfolg allein genügt nicht zum Nachweis des tatsächlichen Nutzerzugriffs. |
| Auswirkungen | Ergänzung des gemeinsamen Kerns, Definition of Done und vorbereiteten ChatGPT-Anweisungen. Bei privaten Ergebnissen authentifizierten Originalpfad kennzeichnen und, wenn sinnvoll sowie zulässig, direkt zugängliche private Ansicht/Dateikopie oder klare Zugangsanleitung anbieten; keine Zugriffsrechte ändern oder Daten öffentlich machen. |
| Betroffene Artefakte | [AGENTS.md](../AGENTS.md), [Definition of Done](../04-quality/READY-DONE-CHECKLISTS.md), [ChatGPT-Kopiertext](../07-project-adoption/CHATGPT-INSTRUCTIONS.txt). |
| Reversibilität | Versionierte Ergänzung; bestehende Anforderungen, Berechtigungen und historische Entscheidungen bleiben bestehen. |
| Prüf-/Erfolgskriterium | Für relevante Links konkret passendes Ziel/Version soweit technisch möglich abrufen; öffentliche bzw. angemeldete/zugriffsbeschränkte Nutzung unterscheiden; bei nicht verifizierbarer Zielerreichung keine Zugriffsbestätigung behaupten. Mindestens eine erreichbare Alternative, soweit möglich, und transparente Restgrenze anbieten. |
| Anwendung/Nachweisgrenze | Der Standard gilt als Arbeitsauftrag; kontoweite, plattformübergreifende und projektbezogene automatische Umsetzung ist separat nachzuweisen. Keine pauschale Änderung fremder Projekte, Skills, Zugangsdaten oder Freigaben. |
| Ersetzt / ersetzt durch | Ergänzt POS-DEC-001; keine bisherige Entscheidung ersetzt. |

Primärquellenbeispiel zur Fehlersuche: [GitHub REST API – Troubleshooting](https://docs.github.com/en/rest/using-the-rest-api/troubleshooting-the-rest-api). GitHub beschreibt dort 404 anstelle 403 bei fehlender Authentifizierung für private Ressourcen. Diese Tatsache beweist nicht automatisch die Ursache jedes 404 in einem Nutzerbrowser.

## Ergänzung vom 28.12.2026: Kopierfähigkeit

Der Product Owner hat ausdrücklich ergänzt, dass Nutzer-Weblinks auch als vollständige kopierfähige URLs bereitgestellt werden sollen, nicht ausschließlich als beschriftete Hyperlinks. Bei mehreren Links jede URL einzeln und beschriftet ausgeben, etwa als Text-/Codeblock oder Kopierfunktion. Erfolgsmerkmal: Die URL lässt sich ohne Auswahl eines Hyperlink-Menüs kopieren und in einen anderen Browser einfügen. Die tatsächliche Nutzung auf dem Nutzergerät bleibt gesondert zu prüfen. Keine vertraulichen Zugangstoken offenlegen.
