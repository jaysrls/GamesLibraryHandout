# Testbericht games-service

**Datum:** 8. Dezember 2026  
**Verfasser:** Testteam, Rolle Testverantwortung  
**Commit:** 8f7b191

## Umfang

Geprüft wurden die drei GET-Fälle der Controller-Schicht: Liste, Titelsuche und unbekannte ID. Zusätzlich liefen alle vorhandenen Modultests. Nicht geprüft wurden Frontend, Gateway und echter Netzwerkbetrieb; die Service-/Datenbanklogik wird in diesem Slice durch einen Mock ersetzt.

## Ergebnis je Testfall

| ID | Testfall | Erwartet | Ergebnis |
|---|---|---|---|
| GC-01 | `GET /api/games` | 200, zwei Einträge, erster Titel `Portal` | bestanden |
| GC-02 | `GET /api/games/search?title=portal` | 200, ein Treffer, Titel `Portal` | bestanden |
| GC-03 | `GET /api/games/99` | 404 und passende Fehlermeldung | bestanden |
| Modul | Alle vorhandenen Tests | keine Fehler/Fehlschläge | 17/17 bestanden |

## Offene Defekte

| ID | Beschreibung | Schweregrad | Komponente |
|---|---|---|---|
| — | Keine bekannten offenen Defekte. Vor dem Verify-Lauf stellte der Basistest keine H2-Konfiguration ein und traf daher auf PostgreSQL; `BackendApplicationTests` wurde mit `@ActiveProfiles("h2")` korrigiert. Danach waren alle Tests grün. | — | Testumgebung |

## Kennzahlen

- **Testabdeckung:** JaCoCo Instruction Coverage gesamt **39 %** (186 von 466 Instructions abgedeckt); `GameController`: **26 %** (11/41 Instructions).
- **Durchlaufquote:** 17 durchgeführt / 17 geplant = **100 %**.
- **Erfolgsquote:** 17 bestanden / 17 durchgeführt = **100 %**.
- **Fehlerdichte:** 0 bekannte Defekte / 441 Quellzeilen im Verzeichnis `src/main/java` × 1000 = **0 je 1000 Zeilen**.

## Empfehlung

**Freigeben.** Der vollständige Maven-Verify-Lauf ist grün: 17 Tests wurden durchgeführt und alle 17 bestanden; die Durchlauf- und Erfolgsquote liegen bei je 100 %. Es sind keine bekannten offenen Defekte mehr vorhanden. Die JaCoCo-Abdeckung ist für diesen gezielten Controller-Slice jedoch nur 39 % gesamt bzw. 26 % für `GameController`, daher bleibt ergänzende Integrationstest-Abdeckung für nicht getestete Methoden sinnvoll, verhindert aber keine Freigabe des getesteten GET-Kernbereichs.
