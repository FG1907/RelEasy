# Funktionalität – Notizen aus den Befragungen

> Sammlung der Ideen und Anforderungen für **RelEasy**, getrennt nach befragter Person.
> Gehört zu Schritt 5 in [steps.md](steps.md) (Pflichtenheft / Funktionalität abklären).

---

## Übersicht Befragungen

| # | Person | Datum      |
|---|--------|------------|
| 1 | Tayyab | 03.12.2026 |
| 2 | André  | 10.12.2026 |

---

## 1. Tayyab

**Datum der Befragung:** 03.12.2026

### Ausgangslage / Problem

- Der Stand für "Ready for Deployment" ist meistens unsicher: Man weiss nie genau, was bereits erledigt ist und was noch offen ist.
- Für die verschiedenen Instanzen (z. B. **Prod** und **VProd**) gibt es unterschiedliche Secrets, Values und URLs.
- Der Releaseverantwortliche muss jedes Teammitglied einzeln fragen, ob noch ein Secret kommt, eine URL angepasst werden muss usw.

### Ideen

| #   | Idee                                   | Beschreibung                                                                                                                                                                                                 | Priorität (Muss / Könnte) |
|-----|----------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|---------------------------|
| T1  | Bestätigungs-Check pro Entwickler      | Jeder Entwickler bestätigt mit einem Check offiziell, dass er vom Releaseverantwortlichen gefragt wurde und alles besprochen ist. Schützt den Releaseverantwortlichen, damit bei Problemen nicht alles auf ihn zurückfällt. |                           |
| T2  | Metadaten zum Check                    | Der Check wird mit Metadaten gespeichert, z. B. "Entwickler X bestätigte am TT.MM.JJJJ um HH:MM Uhr, dass er alles besprochen und geliefert hat."                                                            |                           |
| T3  | Nachvollziehbarkeit / Release-Historie | Frühere Releases sollen einsehbar sein (Backtracking): Wie ist der Release abgelaufen? Dient zur Analyse, falls etwas nicht wie geplant lief, und zur Orientierung an früheren Ergebnissen.                  |                           |
| T4  | Feld für Secrets, URLs und Values      | Ein Feld, in dem der jeweilige Entwickler hinterlegt, welche URL, welches Secret oder welcher Value noch angepasst werden muss (pro Instanz, z. B. Prod / VProd).                                             |                           |
| T5  | Stempel "Ready to Deploy"              | Die Entwickler stimmen per Stempel zu, dass der Stand bereit für das Deployment ist.                                                                                                                         |                           |
| T6  | Test vor dem Stempel                   | Der Stempel "Ready to Deploy" kann erst gesetzt werden, nachdem ein Tester / eine Testerin den Stand getestet hat.                                                                                          |                           |

### Offene Fragen
- Aktuell keine

---

## 2. André

**Datum der Befragung:** 10.12.2026

### Ausgangslage / Problem

-

### Ideen

| #   | Idee | Beschreibung | Priorität (Muss / Könnte) |
|-----|------|--------------|---------------------------|
| A1  |      |              |                           |

### Offene Fragen

-

---

<!--
Vorlage für weitere Personen:

## N. Name

**Datum der Befragung:**
**Rolle:**

### Ausgangslage / Problem

-

### Ideen

| #   | Idee | Beschreibung | Priorität (Muss / Könnte) |
|-----|------|--------------|---------------------------|
| X1  |      |              |                           |

### Offene Fragen

-
-->
